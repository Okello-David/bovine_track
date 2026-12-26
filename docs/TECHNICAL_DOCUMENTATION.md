# BovineTrack Technical Documentation

## Overview

BovineTrack is a real-time livestock intelligence platform built with Flutter for Android. It provides continuous GPS tracking of cattle, geofence safety enforcement with boundary violation alerts, and map-based operational visibility for farm administrators and field workers.

The platform follows a client-server architecture where:
- **Admins** manage clients, create boundaries, and monitor the fleet via the server dashboard
- **Client trackers** carry GPS devices that transmit telemetry to Firebase Realtime Database
- **Flutter app** consumes Firebase data for both admin and client-side monitoring

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                  Flutter App                        │
│  ┌─────────┐ ┌─────────┐ ┌─────────────────┐    │
│  │ Screens │ │Services │ │  Data Layer     │    │
│  │         │ │         │ │  - LocalDb     │    │
│  │         │ │- GeoFence│ │  - Repository  │    │
│  │         │ │- Sync   │ │                │    │
│  │         │ │- Adapt  │ │                │    │
│  └─────────┘ └─────────┘ └─────────────────┘    │
└─────────────────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────┐
│           Firebase Realtime Database               │
│  - users, adminClients, clientAssignments           │
│  - boundaries, locations, locationsLatest         │
│  - clientStatus, alerts, deviceTokens                │
└─────────────────────────────────────────────────────┘
```

## Technology Stack

| Layer | Technology |
|-------|------------|
| Framework | Flutter 3.x |
| Language | Dart |
| Backend | Firebase (Auth, RTDB, Messaging) |
| Local Storage | SQLite (sqflite) |
| Location | Geolocator, sensors_plus |
| Maps | google_maps_flutter |
| Networking | connectivity_plus, http |
| State | Stream-based reactive updates |

## Core Data Models

### LocationPointModel (`lib/models/location_point_model.dart`)

Represents a single GPS telemetry point stored locally.

```dart
class LocationPointModel {
  final int? id;
  final String deviceId;
  final double lat;
  final double lng;
  final double speed;
  final DateTime recordedAt;
  final bool synced;
}
```

Fields map from SQLite `locations` table. The `synced` flag tracks whether the point has been uploaded to Firebase.

### GeofenceModel (`lib/models/geofence_model.dart`)

Defines a polygon boundary with safe/restricted classification.

```dart
class GeofenceModel {
  final int? id;
  final String name;
  final List<GeoPoint> vertices;  // polygon vertices
  final bool isRestricted;        // restricted vs safe zone
  final DateTime createdAt;
}
```

Vertices stored as semicolon-delimited lat,lng pairs. Point-in-polygon detection uses ray-casting algorithm.

### AlertModel (`lib/models/alert_model.dart`)

Represents boundary violation or system alerts.

```dart
class AlertModel {
  final int? id;
  final String deviceId;
  final String type;        // RESTRICTED_ENTRY, SAFE_ZONE_EXIT
  final String message;
  final double lat;
  final double lng;
  final DateTime createdAt;
  final bool synced;
  final String? remoteKey;
  final bool resolved;
}
```

## Services

### GeofenceService (`lib/services/geofence_service.dart`)

Pure Dart implementation of point-in-polygon detection using ray-casting (odd-even rule):

```dart
static bool isInside(GeoPoint point, GeofenceModel fence) {
  var inside = false;
  for (var i = 0, j = vertices.length - 1; i < vertices.length; j = i++) {
    if (((yi > point.lng) != (yj > point.lng)) &&
        (point.lat < (xj - xi) * (point.lng - yi) / (yj - yi) + xi)) {
      inside = !inside;
    }
  }
  return inside;
}
```

The algorithm:
1. Cast a ray from the test point horizontally
2. Count intersections with polygon edges
3. Odd count = inside, even count = outside

### AdaptiveLocationService (`lib/services/adaptive_location_service.dart`)

Implements activity-aware GPS sampling that adjusts update frequency based on detected movement:

```
┌──────────────────┐
│ Accelerometer    │──────┐
│ Monitoring     │      │
└──────────────────┘      ▼
                   ┌──────────────────┐
                   │ Activity State   │
                   │ (still/moving)   │
                   └──────────────────┘
                          │
          ┌───────────────┴───────────────┐
          ▼                             ▼
    ┌──────────────────┐     ┌──────────────────┐
    │ Still: 2min       │     │ Moving: 8sec    │
    │ Low accuracy     │     │ High accuracy   │
    │ 50m filter      │     │ 10m filter     │
    └──────────────────┘     └──────────────────┘
```

Key parameters:
- Movement threshold: 1.5 m/s² deviation from gravity
- Required samples: 3 consecutive detections before state transition
- Still interval: 2 minutes, low accuracy
- Moving interval: 8 seconds, high accuracy

### SyncService (`lib/services/sync_service.dart`)

Handles bidirectional sync between local SQLite and Firebase:

1. **Online check**: Uses connectivity_plus to verify network availability
2. **Firebase primary**: Attempts Firebase RTDB push first
3. **HTTP fallback**: POSTs to configurable endpoint if Firebase unavailable
4. **Offline queue**: Stores unsynced records in SQLite for later upload

```dart
Future<bool> syncLocation(LocationPointModel point) async {
  final firebaseOk = await _postFirebase(path: 'devices/...', payload: ...);
  if (firebaseOk) return true;
  return _post(payload);  // HTTP fallback
}
```

### TrackingRepository (`lib/data/tracking_repository.dart`)

Orchestrates local data operations and geofence evaluation:

```
saveLocation(point)
      │
      ▼
┌─────────────────┐
│ Insert to SQLite │
└─────────────────┘
      │
      ▼
┌─────────────────┐
│ Evaluate Fence │
└─────────────────┘
      │
      ├──────────────────┐
      ▼                   ▼
┌──────────┐     ┌──────────────┐
│ Restricted│     │ Safe Zone    │
│ Entry?    │     │ Exit?        │
└──────────┘     └──────────────┘
      │                   │
      ��                   ▼
┌──────────────────────────────┐
│ addAlert(AlertModel)            │
│ - RESTRICTED_ENTRY            │
│ - SAFE_ZONE_EXIT             │
└──────────────────────────────┘
```

## Data Layer

### LocalDb (`lib/data/local_db.dart`)

SQLite database with three tables:

```sql
CREATE TABLE geofences (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT NOT NULL,
  vertices TEXT NOT NULL,
  is_restricted INTEGER NOT NULL,
  created_at INTEGER NOT NULL
);

CREATE TABLE locations (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  device_id TEXT NOT NULL,
  lat REAL NOT NULL,
  lng REAL NOT NULL,
  speed REAL NOT NULL,
  recorded_at INTEGER NOT NULL,
  synced INTEGER NOT NULL
);

CREATE TABLE alerts (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  device_id TEXT NOT NULL,
  type TEXT NOT NULL,
  message TEXT NOT NULL,
  lat REAL NOT NULL,
  lng REAL NOT NULL,
  created_at INTEGER NOT NULL,
  synced INTEGER NOT NULL
);
```

Timestamps stored as Unix milliseconds. Boolean fields stored as integers (0/1).

## Firebase Realtime Database Structure

```
/
├── users/
│   └── {uid/
│       ├── email
│       ├── role          ("admin" | "client")
│       └── createdAt
│
├── adminClients/
│   └── {adminUid/
│       └── {clientUid/
│           ├── label
│           └── active
│
├── clientAssignments/
│   └── {clientUid/
│       └── {assignmentId/
│           └── boundaryId
│
├── boundaries/
│   └── {adminUid/
│       └── {boundaryId/
│           ├── name
│           ├── vertices    (lat,lng;lat,lng)
│           ├── isRestricted
│           └── createdAt
│
├── locations/
│   └── {adminUid/
│       └── {clientUid/
│           └── {locationId/
│               ├── lat
│               ├── lng
│               ├── speed
│               ├── accuracy
│               ├── battery
│               ├── network
│               ├── timestamp
│               └── clientTimestamp
│
├── locationsLatest/
│   └── {adminUid/
│       └── {clientUid/
│           └── {...location data}
│
├── clientStatus/
│   └── {adminUid/
│       └── {clientUid/
│           ├── online
│           ├── sessionStartedAt
│           └── lastSeen
│
├── alerts/
│   └── {adminUid/
│       └── {alertId/
│           ├── deviceId
│           ├── type
│           ├── message
│           ├── lat
│           ├── lng
│           ├── createdAt
│           └── resolved
│
└── deviceTokens/
    └── {uid/
        └── {token}
```

Index recommended:
```json
{
  "rules": {
    "locations": {
      ".indexOn": ["timestamp"]
    }
  }
}
```

## Implemented Features

### 1. Geofencing + Reboot Recovery

- **Polygon boundaries**: Create/edit geofences with vertex-based polygons
- **Safe/Restricted zones**: Safe zones define grazing areas; restricted zones define prohibited areas
- **Crossing detection**: Real-time evaluation when location updates arrive
- **Reboot recovery**: Boundary definitions stored locally in SQLite persist across device restarts

### 2. Background Livestock Tracking

- **Android-compliant**: Uses Geolocator with background location permissions
- **Foreground service**: App maintains tracking when not in foreground (subject to OS policies)
- **Adaptive cadence**: 8-second intervals when moving, 2-minute intervals when still
- **Battery optimization**: Reduces GPS accuracy when device is stationary

### 3. Fast Alert Notifications

- **Immediate alerts**: Boundary violations trigger local and Firebase alerts simultaneously
- **Local notifications**: LocalNotificationService displays immediate in-app alerts
- **Firebase Messaging**: Push notifications for cross-device alerts
- **Alert types**:
  - `RESTRICTED_ENTRY`: Client entered restricted zone
  - `SAFE_ZONE_EXIT`: Client left safe grazing area

### 4. Live Map for Many Cattle

- **Admin map**: Renders all tracked clients with real-time updates
- **Online status**: Derived from telemetry timestamp vs 2-minute threshold
- **Markers**: Active clients (green), offline clients (red), maintenance needed
- **Stream updates**: Firebase watchers provide sub-second map refresh

### 5. GPS Filtering Pipeline

- **Kalman smoothing**: Native Android module provides filtered coordinates
- **Adaptive accuracy**: Switches between high/low accuracy based on movement
- **Distance filtering**: 10m filter when moving, 50m filter when still

## Screens

| Screen | Purpose |
|--------|---------|
| `LoginScreen` | Firebase Auth authentication with remember me |
| `ServerDashboardScreen` | Admin overview: stats, alerts, quick actions |
| `ClientTrackingScreen` | Client's own location and status view |
| `MapTrackingScreen` | Interactive map with all client markers |
| `DeviceListScreen` | List of tracked devices per admin |
| `GeofenceBuilderScreen` | Polygon drawing for boundaries |
| `FencesScreen` | List/manage existing geofences |
| `BoundaryAssignmentsScreen` | Assign boundaries to clients |
| `AlertsScreen` | Full alert log with resolution |
| `FarmsScreen` | Multi-farm organization |
| `AppSettingsScreen` | User preferences and app config |
| `HardwareDiagnosticScreen` | Device hardware status |
| `NetworkMonitorScreen` | Connectivity health |

## Navigation Flow

```
SplashScreen
    │
    ▼
AuthGateScreen
    │
    ├──────────────────┐
    ▼                  ▼
Admin Role          Client Role
    │                  │
    ▼                  ▼
ServerDashboard ──► ClientTracking
         │                  │
         ▼                  ▼
  Multiple admin      Single client
  screens             screen
```

## Build Configuration

**pubspec.yaml key dependencies**:
- `firebase_core`, `firebase_auth`, `firebase_database`, `firebase_messaging`
- `geolocator`, `sensors_plus`, `google_maps_flutter`
- `sqflite`, `path_provider`, `connectivity_plus`
- `shared_preferences`

**Android permissions required**:
- `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`
- `ACCESS_BACKGROUND_LOCATION`
- `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_LOCATION`
- `POST_NOTIFICATIONS`
- `INTERNET`, `ACCESS_NETWORK_STATE`

## Data Flow Example

1. **Client device** obtains GPS fix via AdaptiveLocationService
2. Location saved to SQLite via TrackingRepository
3. SyncService uploads to Firebase RTDB
4. **Admin app** receives Firebase update via stream subscription
5. GeofenceService evaluates point against stored boundaries
6. If violation: AlertModel created and pushed to Firebase alerts
7. Admin receives push notification via Firebase Messaging

## Error Handling

- Firebase unavailable: Queue locally, sync when online
- Location unavailable: Retry with degraded accuracy
- Auth token expired: Redirect to login
- Database error: Log and continue with in-memory fallback

## Security Considerations

- Firebase Auth enforces email/password authentication
- RBAC role-based access (admin vs client)
- Database rules should restrict unauthorized reads/writes
- No sensitive data stored in SharedPreferences
- Device tokens stored without encryption (production should encrypt)