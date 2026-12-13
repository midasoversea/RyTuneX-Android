# Dashboard performance pass (Balanced)

This change set keeps the existing Dashboard features and screens.

## Changes

- Default telemetry interval: 1,200 ms -> 3,000 ms. This reduces the default full-device inspection frequency from about 50 to 20 inspections per minute (60% fewer calls), before considering the existing 4-second battery-shell throttle.
- Added a 5,000 ms telemetry option. Existing faster interval choices remain available.
- Removed the duplicate initial `inspectFullDevice()` call from the Dashboard calibration coroutine. The telemetry coroutine remains the single owner of the initial hardware inspection.
- Changed tab composition from eager composition of every screen at app startup to first-visit composition. A screen remains composed after first visit, preserving its in-memory UI state during subsequent tab switches.

## Preserved

- All existing tabs and Dashboard sections.
- Existing telemetry enable/disable setting.
- Existing interval choices (0.8 s, 1.2 s, 2.0 s, 3.0 s).
- Existing Shizuku and hardware inspection logic.

## Validation

- The changes are committed on a separate branch; the main branch is unchanged.
- Gradle build and target-device benchmark remain to be run by GitHub Actions and on the Redmi Note 8 Pro.
