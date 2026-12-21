# Vyro

**Android GPS simulator — by Interne**

> **Closed source.** This repository is the public documentation and release channel for Vyro. Application source, build scripts, signing keys and internal engineering notes are not published here. Only documentation and the signed installable APK under Releases are public.

Vyro is a dark, map-first Android app for simulating a device's location. Pick a point on the map, search for a place, or choose one of your saved spots — then teleport there, follow road routing, travel in a straight line, fly between airports, roam inside a radius, or trigger any of it on a timer. A foreground service feeds the simulated fix to Android's location providers so apps on the device see the selected position, speed, heading and altitude.

![Platform](https://img.shields.io/badge/Android-8.0%2B-3DDC97) ![Version](https://img.shields.io/badge/Vyro-1.5.0-27DCF4) ![Source](https://img.shields.io/badge/source-closed-6E7079)

## Download

**[Latest release →](https://github.com/ImGwpv/Vyro/releases/latest)** — download `Vyro-1.5.0.apk`.

| | |
|---|---|
| Package | `dev.vyro.gps` |
| Version | 1.5.0 (version code 11) |
| Requirements | Android 8.0+ (API 26) |
| Build | Release, R8-obfuscated and resource-shrunk |
| Signing | APK Signature Scheme v2 + v3 |
| Signing certificate SHA-256 | `bc33b64f5e3f994f255fcaf1a7dd1c01630aa7de78cb0c8b13a0c142eb88adbf` |

The release APK is built from the same package as the preview builds, with a 4096-bit RSA release key. Keep the signing certificate fingerprint above when verifying downloads.

> **Upgrading from 1.4.0:** same package `dev.vyro.gps` — install straight over the top; saved places, routes, timers and UI settings are kept.
>
> **Upgrading from 1.3.0:** Vyro 1.4.0+ uses the application ID `dev.vyro.gps` (changed from the 1.3.0 package ID). Android treats it as a new app, so uninstall the old build and install fresh. In **Developer options → Select mock location app**, pick the new **Vyro** entry. Bookmarks are app-private and are not migrated automatically unless restored from a backup.

## Highlights

| | |
|---|---|
| **Teleport** | Drop a pin by tapping the map, searching for a place, entering coordinates, or picking a saved location. |
| **Drive** | Real road geometry with acceleration, cornering, cruising speeds and stop-and-go behaviour with red-light pauses. |
| **Direct** | Straight-line movement at a chosen speed. |
| **Fly** | Great-circle flights between 6,000+ bundled airports with three aircraft classes and realistic takeoff, cruise, descent and landing profiles. |
| **Roam** | Random hops inside a 50–2000 m ring, with optional natural pauses and a set session length. |
| **Route** | Build multi-stop paths and run them as either Drive or Direct. |
| **Schedules** | Fire a Teleport sequence or Drive route at a chosen time, with per-stop minute offsets. |
| **Saved** | Keep favourite places, routes and timers in one place. |
| **Places tab** | Saved places, routes, recent searches and scheduled timers, one tap from the map. |
| **Live controls** | Floating thumb joystick, pause/resume, hold position, stop and return, and reset to real GPS. |
| **Maps** | Four looks: Standard (clean light streets), Night vector map, Satellite imagery, and Hybrid imagery with labels. |
| **Markers** | Navigation arrow, Pin, Blue dot, Car, Walker, Arrow, Emoji pushpin, or your own PNG/JPG image. |
| **Theme** | Automatic / Dark / Light, five accent colours (Mint, Ice, Violet, Ember, Gold), and the map style in one place. |
| **Interface** | Glass floating search pill, glass tab bar, full-screen Settings and sub-pages, spring-driven touch feedback on every control. |

## A look at the interface

Vyro uses a map-first glass interface with a floating search pill at the top, a quick-action rail on the right, and a floating glass tab bar for **Map / Places / Settings**. Map overlays stay dark for legibility on any tiles; Settings, Places and sub-pages follow the selected Dark or Light theme.

- **Launch:** branded opening screen with the Vyro mark, settling into the live map.
- **Map:** style-aware puck for the simulated position, destination pin, dashed preview route, solid active route, and a roam ring while roaming.
- **Place card:** tap the map or pick a search result to get travel modes (Teleport, Drive, Direct, Fly), speed chips, Route / Schedule shortcuts, bookmark toggle and the primary action.
- **Places:** readiness banner, saved routes, recent places, scheduled timers and saved places with one-tap pick.
- **Settings:** identity header with MOCK GPS status, General rows (Marker, Theme & map, Thumb joystick), travel-mode tiles (Roam, Fly, Route, Schedule), map-style preview, and a one-tap **Use real GPS** row.
- **Sub-pages:** Marker and Theme & map open full-screen with a floating back chevron and centered title.
- **Motion:** every button, row, chip, card and tab uses spring press feedback, a sliding selection thumb and light haptics — no Material ripple.

## Modes

### Teleport
Place the pin anywhere on the map and move instantly. This is also the starting point for every other mode.

### Drive
Vyro requests a driving route, previews it, and follows it with speed presets:

| Preset | Speed |
|---|---:|
| City | 8.3 m/s (~30 km/h) |
| Road | 13.9 m/s (~50 km/h) |
| Highway | 27.8 m/s (~100 km/h) |

The simulated vehicle accelerates from rest, slows for corners, and performs stop-and-go pauses at simulated red lights on longer routes.

### Direct
Straight-line movement between two points at Slow (5 m/s), Fast (28 m/s) or Rocket (90 m/s).

### Fly
Choose a departure and arrival airport from the offline airport table and pick an aircraft:

| Aircraft | Cruise speed | Cruise altitude |
|---|---:|---:|
| Jet | 230 m/s (~828 km/h) | 11,000 m |
| Turboprop | 140 m/s (~504 km/h) | 6,500 m |
| Small plane | 62 m/s (~223 km/h) | 2,800 m |

### Roam
Hop to fresh random points inside a ring centred on the current position.

- Radius: 50–2000 m, default 250 m
- Speed: 0.5–6 m/s, default 1.4 m/s
- Duration: 1–60 minutes, default 10 minutes
- Optional natural pauses of roughly 1.5–4.5 seconds between hops

### Joystick
A floating thumb pad steers the simulated position live at walking speeds.

## Requirements

- Android 8.0 (API 26) or newer
- Developer options enabled
- **Vyro** selected under **Developer options → Select mock location app**
- Location permission granted to Vyro

No root is required. The app uses Android's official mock-location provider mechanism.

## Getting started

1. Install the Vyro APK on your device.
2. Open **Settings → About phone** and tap **Build number** seven times to enable Developer options if needed.
3. Open **Developer options → Select mock location app → Vyro**.
4. Launch Vyro and allow location access.
5. Tap the map or search for a destination, pick a travel mode, then choose **Move here**, **Drive here**, **Go direct** or **Fly here**.
6. Open **Places** for saved places, routes, recent locations and timers, or tweak **Marker**, **Theme & map** and **Thumb joystick** in **Settings**.
7. Use **Use real GPS** in Settings or the location button on the rail to stop simulating and hand location back to the device.

## Compatibility notes

- Vyro registers test providers for `gps`, `network` and `fused`.
- Android and apps that inspect mock-location flags (such as `Location.isFromMockProvider()` or `Location.isMock()`) will see that the fix is simulated. This is a platform property of mock providers and is not hidden.
- Some apps deliberately reject mock locations. Vyro does not bypass those checks.
- Google Maps and other map apps may continue to show the real device position or snap to real roads depending on their own location logic; Vyro's own map always displays the simulated target.

## Documentation

- **[API.md](API.md)** — mock-location output contract, motion modes, limits, session behaviour, permissions and network endpoints.

## Version

**Vyro 1.5.0** (version code 11) · package `dev.vyro.gps`

## Author

**by Interne**
