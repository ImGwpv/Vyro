# Vyro API Reference

**Vyro 1.5.0** · package `dev.vyro.gps` · Android 8.0+ (API 26) · by Interne

This document describes the public behaviour and integration surface of Vyro. Vyro is closed source; there is no public Android SDK, exported IPC interface, or source repository.

---

## 1. Integration model

Vyro integrates with Android through the platform mock-location mechanism. There is no backend server and no account system.

```
User / Vyro UI
      │
      ▼
Motion engine (Teleport / Drive / Direct / Fly / Roam / Joystick / Route)
      │  20 Hz position samples
      ▼
Android LocationManager test providers (gps, network, fused)
      │
      ▼
Apps on the device reading location
```

Vyro creates test providers for:

| Provider | Constant | Notes |
|---|---|---|
| GPS | `LocationManager.GPS_PROVIDER` | Primary provider |
| Network | `LocationManager.NETWORK_PROVIDER` | Populated from the same sample |
| Fused | `LocationManager.FUSED_PROVIDER` | Populated from the same sample |

All three receive the same latitude, longitude, altitude, speed, bearing and accuracy values on each update.

---

## 2. Prerequisites and authorization

Before Vyro can publish mock fixes:

1. **Developer options** must be enabled.
2. Vyro must be selected in **Developer options → Select mock location app**.
3. Vyro must hold `ACCESS_FINE_LOCATION` or `ACCESS_COARSE_LOCATION`.

Relevant manifest permissions:

| Permission | Purpose |
|---|---|
| `INTERNET` | Map tiles, place search, road routing |
| `ACCESS_NETWORK_STATE` | Connectivity handling |
| `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION` | Required by Android for mock location apps |
| `ACCESS_MOCK_LOCATION` | Signature marker used by the mock-location picker |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_LOCATION` | Ongoing simulation session |
| `POST_NOTIFICATIONS` | Android 13+ session notification |

If mock location is not authorized, the platform rejects test-provider changes with a `SecurityException`. Vyro surfaces a message directing the user to select Vyro under **Select mock location app**.

---

## 3. Location output contract

### 3.1 Test-provider configuration

Vyro registers each provider with:

| Property | Value |
|---|---|
| Requires network | `false` |
| Requires satellite | `false` |
| Requires cell | `false` |
| Has monetary cost | `false` |
| Supports altitude | `true` |
| Supports speed | `true` |
| Supports bearing | `true` |
| Power requirement | `Criteria.POWER_LOW` |
| Accuracy requirement | `Criteria.ACCURACY_FINE` |

### 3.2 Published `Location` fields

Each update produces a fresh `Location` per active provider:

| Field | Value |
|---|---|
| `provider` | `gps`, `network` or `fused` |
| `latitude` | Simulated latitude in decimal degrees |
| `longitude` | Simulated longitude in decimal degrees |
| `altitude` | Simulated altitude in metres; defaults to `18.0` when ground altitude is zero |
| `accuracy` | `1.5 m` at or below `500 m` altitude; `12.0 m` above `500 m` |
| `verticalAccuracyMeters` | `15.0 m` above `500 m` altitude; `1.0 m` otherwise |
| `speed` | Current simulated speed in m/s |
| `speedAccuracyMetersPerSecond` | `0.3` |
| `bearing` | Current heading in degrees |
| `bearingAccuracyDegrees` | `2.0` |
| `time` | Wall-clock time at publication (`System.currentTimeMillis()`) |
| `elapsedRealtimeNanos` | Monotonic clock at publication |

### 3.3 Mock flags

Because updates come from a test provider, Android marks them as mock locations:

- `Location.isFromMockProvider()` returns `true`
- `Location.isMock()` (Android 12+) returns `true`

This is expected and intentional. Vyro does not attempt to hide the mock flag or bypass app-level mock detection.

### 3.4 Update cadence

- A foreground service owns the simulation loop.
- Position updates are published approximately every **50 ms (20 Hz)** while a mode is active.
- A static teleport holds the last target position until changed or stopped.
- Starting a movement session raises an ongoing notification with a **Stop** action.

---

## 4. Motion modes

### 4.1 Teleport

Moves the simulated position immediately to a chosen coordinate and holds it.

A coordinate is valid when latitude is in `[-90, 90]` and longitude is in `[-180, 180]`.

### 4.2 Drive

Follows road geometry between the selected points.

| Preset | Speed |
|---|---:|
| City | 8.3 m/s |
| Road | 13.9 m/s |
| Highway | 27.8 m/s |

Behaviour:

- Starts from rest and accelerates toward the selected cruise speed.
- Brakes for corners based on turn sharpness.
- On longer routes, performs occasional stop-and-go pauses at simulated red lights.
- Ends by holding the final point.

If routing is unavailable, Vyro falls back to a direct path between the points.

### 4.3 Direct

Straight-line travel at a fixed cruise speed.

| Preset | Speed |
|---|---:|
| Slow | 5 m/s |
| Fast | 28 m/s |
| Rocket | 90 m/s |

### 4.4 Fly

Great-circle flight between two different airports.

| Aircraft | Cruise speed | Cruise altitude |
|---|---:|---:|
| Jet | 230 m/s | 11,000 m |
| Turboprop | 140 m/s | 6,500 m |
| Small plane | 62 m/s | 2,800 m |

Flight phases: takeoff, climb, cruise, descent and landing. Altitude and speed are reflected in the published location samples. The airport table is bundled and works offline.

### 4.5 Roam

Repeatedly selects random destinations inside a ring around the anchor position.

| Parameter | Range | Default |
|---|---|---|
| Radius | 50–2000 m | 250 m |
| Speed | 0.5–6.0 m/s | 1.4 m/s |
| Duration | 1–60 minutes | 10 minutes |

With natural pauses enabled, Vyro adds pauses of roughly 1.5–4.5 seconds after most hops. The ring and remaining time are drawn in the app. When the duration expires, roaming stops at the current point.

### 4.6 Route

A Route is an ordered list of stops starting from the current pin. It can run as:

- **Drive** — routed segments using the Drive motion model.
- **Direct** — straight segments at the selected route speed.

### 4.7 Joystick

The floating joystick steers the target position continuously at walking speeds. Releasing the pad stops movement while keeping the position.

---

## 5. Schedules

A schedule stores a start place, an ordered list of stops, a mode and a trigger time.

| Schedule mode | Behaviour |
|---|---|
| Teleport | Moves to the start at the trigger time, then to each stop at its configured minute offset |
| Drive | Starts a Drive route from the start through the stops at the trigger time |

- Stops execute in order.
- Teleport stop offsets are whole minutes after the trigger.
- Schedules fire while Vyro's mock-location service is running.

---

## 6. Session controls and lifecycle

| Action | Effect |
|---|---|
| **Pause** | Freezes movement and reports zero speed while keeping the simulated position |
| **Resume** | Continues the paused movement |
| **Hold here** | Stops motion and holds the current point (the stop control on the active card, or turning the joystick off while steering) |
| **Use real GPS** | Ends the simulation and drops the pin on the phone's real location (Settings row or the rail's location button) |
| **Reset to real GPS** | Disables and removes the test providers |

Teardown order when a session stops:

1. Stop the ticker and pending route request.
2. Hold the motion state.
3. Disable and remove each registered test provider.
4. Clear active path, area, speed and joystick state.
5. Stop the foreground notification.

The service is not `START_STICKY`: if Android kills the process, the simulation does not silently restart.

---

## 7. Saved data

Vyro stores saved places, routes, schedules, recent searches, the last target and UI preferences locally on the device in app-private storage (`shared_preferences`, file `drift.xml`). UI preferences cover theme mode (Automatic / Dark / Light), accent colour (Mint, Ice, Violet, Ember, Gold), map style (Standard, Night, Satellite, Hybrid), marker style and an optional custom marker image URI chosen through the system photo picker. Nothing is synced to a Vyro account or server. Clearing app data or uninstalling the app removes it.

---

## 8. Network endpoints

Vyro has no first-party backend. The following third-party endpoints may be contacted while using the app:

| Function | Endpoint | When |
|---|---|---|
| Standard style + vector tiles | `https://tiles.openfreemap.org/styles/positron`, `https://tiles.openfreemap.org/planet` | Standard map style (vector tiles, labels) |
| Standard style sprites and glyphs | `https://tiles.openfreemap.org/sprites/ofm_f384/ofm`, `https://tiles.openfreemap.org/fonts/{fontstack}/{range}.pbf` | Standard map style icons and text |
| Shaded relief raster | `https://tiles.openfreemap.org/natural_earth/ne2sr/{z}/{x}/{y}.png` | Standard map style at low zoom |
| Vector map tiles | `https://tiles.openfreemap.org/planet` | Night and Hybrid map styles |
| Satellite imagery | `https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}` | Satellite and Hybrid map styles |
| Place search | `https://nominatim.openstreetmap.org/search` | When searching for a place |
| Road routing | `https://router.project-osrm.org/route/v1/driving/` | Drive routing |

Notes:

- Place search sends the search text to Nominatim and is debounced.
- Road routing sends endpoint coordinates to OSRM.
- Map tiles, styles, sprites and glyphs are requested for the visible map area and the active map style only.
- The app ships the Standard (Positron) and Night style JSON inside the APK; style documents are never fetched from a first-party server.
- The airport table and GPS simulation maths work offline; only map tiles, place search and road geometry need the network.

---

## 9. Error conditions

| Condition | Result |
|---|---|
| Mock location app not selected | Test-provider registration fails; Vyro explains how to select it in Developer options |
| Location permission denied | Mock location cannot start; permission is requested in-app |
| Search request fails | Search returns no results; existing pin is unchanged |
| Routing request fails or times out | Drive falls back to a direct path |
| Airport not found | Flight cannot start |
| Flight departure equals arrival | Flight cannot start |
| Invalid coordinates | Rejected and not applied |
| Service process killed | Mock providers are released by the platform; simulation does not auto-restart |

---

## 10. Public API summary

| Surface | Status |
|---|---|
| Android mock-location providers (`gps`, `network`, `fused`) | Public platform output |
| Vyro UI controls and saved data | Public user surface |
| Exported Android services or broadcast receivers | None |
| Public SDK / library | None |
| HTTP API | None |
| Source code | Closed source |

For questions or bug reports, use the repository's Issues tab.
