# Quickstart
After Android scaffold exists: `./gradlew testDebugUnitTest lintDebug assembleDebug` (Windows: gradlew.bat). Install on physical devices using adb. Enable airplane mode then re-enable Bluetooth; grant Nearby Devices permissions.
1. A creates network and names first group. B joins and exchanges public/private messages.
2. A verifies B and grants monitor. B sets password; test wrong password; turn off A; B creates group; C receives signed event.
3. Reconnect A, revoke B, synchronize C, verify subsequent operations rejected.
4. Test A-B-C via fake transport first; physical test must demonstrate absence of direct A-C path, not infer it from distance alone.
5. Test non-simultaneous contacts, restart, screen off, permissions denied and duplicate delivery.
Record phone models, Android versions, timestamps, sample size, latency, errors and battery. Never record plaintext private messages in diagnostics. No physical test is claimed completed.
