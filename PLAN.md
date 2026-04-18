# AutoStats — Build Plan

Android app that reads OBD2 data from an ELM327 Bluetooth Classic clone and displays live car stats, logs trips, reads DTCs, and exports data.

## Stack

- **Language/UI:** Kotlin + Jetpack Compose
- **Min SDK:** 26 (Android 8) — modern BT APIs, ~97% device coverage
- **Target SDK:** 34
- **Architecture:** MVVM + Repository, Hilt DI, Coroutines + Flow
- **Storage:** Room (trip data), DataStore (prefs)
- **Navigation:** Navigation Compose
- **Charts:** Vico (Compose-native)

## Package structure

```
com.autostats/
├── bluetooth/    # BT permissions, device scan, RFCOMM socket
├── obd/          # ELM327 AT commands, PID codec, DTC decoder
├── data/         # Room DB, entities, DAOs
├── repository/   # Connection, Trip repos
├── service/      # Foreground service for trip logging
├── ui/
│   ├── connection/  # Adapter picker
│   ├── dashboard/   # Live gauges
│   ├── trips/       # List + detail + charts
│   ├── dtc/         # Read/clear codes
│   ├── settings/    # Units, polling rate, PID selection
│   └── theme/       # Dark-first theme for in-car use
└── MainActivity.kt
```

## Phases

Each phase is sized for one Sonnet session. Complete a phase end-to-end (including a manual smoke test) before starting the next.

### Phase 1 — Project skeleton

- New Android Studio project, Kotlin, Compose, min SDK 26, target 34.
- Gradle deps: Hilt, Room + KSP, Navigation Compose, DataStore Preferences, Accompanist Permissions, Vico charts, Kotlinx Coroutines, Kotlinx Serialization.
- Base Compose theme (dark default — dashboards live in dim cabins).
- Package structure scaffolded per above.
- Navigation graph with empty destinations: Connection, Dashboard, Trips, DTC, Settings.
- Bottom nav bar.
- App compiles and launches to an empty Dashboard screen.

### Phase 2 — Bluetooth layer

- Runtime permission flow covering API 26→34:
  - API 31+: `BLUETOOTH_CONNECT`, `BLUETOOTH_SCAN` (with `neverForLocation`)
  - API ≤30: `BLUETOOTH`, `BLUETOOTH_ADMIN`, `ACCESS_FINE_LOCATION`
- List paired Bluetooth devices (ELM327 is always pre-paired via system settings).
- Abstract transport:
  ```kotlin
  interface ObdTransport {
      suspend fun connect()
      suspend fun write(bytes: ByteArray)
      fun incoming(): Flow<Byte>
      suspend fun disconnect()
  }
  ```
- `BluetoothObdTransport` using `BluetoothSocket.createRfcommSocketToServiceRecord` with SPP UUID `00001101-0000-1000-8000-00805F9B34FB`.
- `FakeObdTransport` that scripts canned responses — used by unit tests and UI previews.
- `ConnectionRepository` exposes `StateFlow<ConnectionState>`: `Disconnected | Connecting | Probing | Connected | Error(reason)`.
- Reconnect with exponential backoff (1s → 30s cap).
- Connection screen shows paired devices, lets user pick one, displays state.

### Phase 3 — OBD protocol

- Command queue: ELM327 is half-duplex, commands must serialize. Use a single coroutine actor.
- Read loop: buffer bytes until `>` prompt (0x3E), strip `\r\n`, return the frame.
- Init sequence on connect: `ATZ` (reset) → `ATE0` (echo off) → `ATL0` (linefeeds off) → `ATS0` (spaces off) → `ATH0` (headers off) → `ATSP0` (auto protocol).
- PID registry with decoder lambdas. v1 PIDs:
  - `0x04` Engine load — `A * 100 / 255` %
  - `0x05` Coolant temp — `A - 40` °C
  - `0x0C` RPM — `((A*256) + B) / 4`
  - `0x0D` Vehicle speed — `A` km/h
  - `0x0F` Intake air temp — `A - 40` °C
  - `0x10` MAF — `((A*256) + B) / 100` g/s
  - `0x11` Throttle position — `A * 100 / 255` %
  - `0x2F` Fuel level — `A * 100 / 255` %
  - `0x42` Control module voltage — `((A*256) + B) / 1000` V
  - `0x51` Fuel type
- Mode 01 PID 00/20/40 bitmap probe — but **do not trust it blindly**, many clones lie. Probe each PID once and cache which actually respond with valid data per-adapter.
- Mode 03 DTC decoder: parse 2-byte codes into P0xxx / P2xxx / B0xxx / C0xxx / U0xxx format.
- Error handling: `NO DATA`, `?`, `UNABLE TO CONNECT`, `STOPPED`, `SEARCHING...`, `CAN ERROR`, `BUS INIT: ...ERROR`. Each becomes a typed result, not an exception.
- Request timeout: 2s per command; skip-and-continue rather than fail the whole poll cycle.
- `RecorderObdTransport` wrapper: logs every raw inbound/outbound byte with timestamps to a file. **Run this once in the real car to capture a 10–15 min session.** Commit the recording to the repo (or app assets) for replay-based dev.
- `ReplayObdTransport`: feeds recorded bytes back in real time. This is the primary dev driver after Phase 3.

### Phase 4 — Live dashboard

- Custom `Gauge` composable using `Canvas` — arc, needle, label, unit. Parameterized for any range.
- `DashboardViewModel` round-robin poller:
  - Fast tier (~5 Hz): RPM, speed
  - Slow tier (~1 Hz): coolant, load, throttle, voltage, fuel level
  - Actual cadence adapts to adapter response time.
- Layout: 2 large gauges (RPM, speed) on top, 4 smaller tiles below. Responsive for portrait + landscape.
- Connection banner at top: state + adapter name + reconnect button.
- Setting to toggle which PIDs appear.

### Phase 5 — Trip logging

- Room schema:
  ```kotlin
  @Entity Trip(id, startedAt, endedAt, distanceMeters, fuelMilliliters, avgKph, maxKph, maxRpm)
  @Entity TripSample(tripId, tsMs, pid, valueFloat)  // indexed on (tripId, tsMs)
  ```
- Foreground service `TripLoggerService`:
  - Type: `connectedDevice` (API 34+).
  - Persistent notification with live RPM/speed.
  - Writes samples in batches (every 1s) to avoid I/O per sample.
- Auto-start trip when RPM > 0 for ≥10s (configurable). Auto-end after RPM = 0 for ≥2 min.
- Manual start/stop button always available.
- Distance: integrate speed over time (trapezoidal).
- Fuel volume: integrate MAF. Formula:
  ```
  fuel_ml_per_s = MAF_g_per_s / (14.7 × 0.745)   // gasoline AFR × density g/ml
  ```
  For diesel, swap constants (14.5 × 0.832). Expose as setting.
- MPG / L/100km derived from distance + fuel; display both based on unit preference.
- Trip list screen: cards with date, distance, duration, avg speed, MPG.
- Trip detail: summary header + Vico line charts for speed, RPM, MPG-over-time.

### Phase 6 — DTC reader

- Mode 03 (stored codes), Mode 07 (pending codes), Mode 0A (permanent codes — skip if unsupported).
- Bundled JSON asset: generic OBD-II codes (P0xxx, P2xxx, P3xxx generic range, B0xxx, C0xxx, U0xxx). Manufacturer-specific (P1, P34xx+, B1/B2/B3, C1/C2/C3, U1/U2/U3) show as "Manufacturer-specific — consult service manual".
- List view: code + short description; tap for long description.
- **Clear codes flow:**
  - Red "Clear codes" button at bottom of DTC screen.
  - First tap: dialog — "Clearing will reset readiness monitors. Your vehicle may fail an emissions test for 50–100 miles of normal driving until monitors re-run. This does not fix the underlying problem."
  - Requires typing "CLEAR" to confirm, or long-press 3s. Never one-tap.
  - Sends Mode 04.
  - Re-read DTCs to confirm.

### Phase 7 — Export

- Use Storage Access Framework: `ACTION_CREATE_DOCUMENT` — no storage permission needed.
- Per-trip CSV: header row + all samples pivoted into columns (timestamp, rpm, speed_kph, coolant_c, ...).
- Per-trip JSON: trip metadata + samples array.
- Share sheet integration (`ACTION_SEND` with content URI).
- Bulk export all trips as a ZIP (optional, Phase 8 if time-constrained).

### Phase 8 — Polish

- Settings screen:
  - Units: metric / imperial.
  - Fuel type: gasoline / diesel (changes MPG formula).
  - Poll rates per tier.
  - PIDs to display.
  - Auto-trip threshold.
  - Auto-reconnect last adapter on launch: on/off.
- Mid-trip disconnect recovery: if transport drops during an active trip, retry silently; on reconnect, resume the same trip (don't split it).
- Adaptive splash screen + app icon.
- Empty states for trips, DTCs, connection screen.
- Crash reporting: off by default; user-opt-in toggle. Suggest Sentry or skip entirely for v1.

## AndroidManifest essentials

```xml
<!-- API 31+ -->
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
<uses-permission android:name="android.permission.BLUETOOTH_SCAN"
    android:usesPermissionFlags="neverForLocation" />

<!-- API ≤30 -->
<uses-permission android:name="android.permission.BLUETOOTH" android:maxSdkVersion="30" />
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN" android:maxSdkVersion="30" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" android:maxSdkVersion="30" />

<!-- Trip logging service -->
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_CONNECTED_DEVICE" />
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

<uses-feature android:name="android.hardware.bluetooth" android:required="true" />
```

## Gotchas

1. **Clone quirks.** Cheap ELM327 clones drop bytes, misreport supported PIDs, and sometimes stall. Always defensive parse; probe-and-cache per-adapter; treat every unknown response as recoverable.
2. **ATSP0 is slow on first request.** Auto protocol detection can take 3–5s. Surface a "probing" state, not a timeout.
3. **RFCOMM is a byte stream, not lines.** Buffer until the `>` prompt (0x3E). Never `readLine()`.
4. **Screen-off kills sockets** without a foreground service. Never poll from an Activity-owned scope.
5. **Clearing DTCs is destructive.** Two-step confirmation with explicit warning. No shortcuts.
6. **MAF-less vehicles.** Fall back to MAP + IAT + RPM speed-density calc, or disable MPG with a clear explanation.
7. **Iteration cost.** Real-car testing is slow. Invest in the recorder/replay transport in Phase 3 — it pays back every phase after.

## Testing strategy

- **Unit tests** for PID decoders (pure math) and DTC decoder (byte → code string).
- **Instrumented tests** for Room DAOs.
- **Replay-based integration tests** for the OBD command queue using recorded car data.
- **Real-car smoke tests** at the end of Phase 2 (connect), Phase 3 (read PIDs), Phase 5 (log a trip), Phase 6 (read DTCs). Log findings back into this plan if quirks emerge.

## Open questions to resolve during build

- Which vehicle? (Year/make/model affects which PIDs exist and which protocol the ELM327 negotiates.)
- Diesel or gasoline? (Fuel economy math differs.)
- Does the vehicle have MAF or only MAP? (Determines fuel-flow approach.)

These can be answered after Phase 2 connects successfully and the probe cycle runs.
