### What is kirizuku?

**kirizuku** is an ADB-only fork of [Shizuku-Next](https://github.com/rushiranpise/Shizuku-Next) for Android 11+, focused on stealth, robust startup methods, and power efficiency. It keeps the `moe.shizuku.privileged.api` package name and the Shizuku wire protocol, so existing Shizuku apps work without modification.

### How does it work?

kirizuku starts a privileged server process (`shizuku_server`) over ADB (`uid 2000`, `shell`). Once running, the server hands its binder to authorized apps so they can call privileged Android system APIs directly instead of each app implementing its own ADB client.

### Why kirizuku?

- **Loopback start without Wi-Fi or USB debugging:** starts on-device over ADB while keeping USB debugging off the entire time, survives Wi-Fi disconnects, and reconnects offline when needed.
- **Event-driven stealth & hiding:** temporarily disables the actual system feature (Developer options, USB debugging, wireless debugging, accessibility services, VPN, etc.) while a listed app is active via `IActivityController` (no idle polling), holds them across overlays like biometric prompts, and only restores keys it actually turned off.
- **Server-enforced temporary grants & online server upgrades:** monotonic/boot-bound timed grants (`Allow for 5m`, `Allow until…`) enforced inside `shizuku_server` (`13.6+kiri-1.1`), plus automatic online server replacement on APK upgrades.
- **Power efficiency:** event-driven server watchdog (`IBinder.linkToDeath` instead of 5-second polling), Doze-respecting `ELAPSED_REALTIME` alarms, and event-driven background services.
- **`kish` & `kirizuku-api`:** includes `kish` (a more ergonomic `rish` implementation with real exit codes and sudo-style `kish CMD`) and a Kotlin rewrite of the Shizuku API.

For the full breakdown of changes from upstream, see [Differences from Shizuku-Next](https://github.com/kasimeka/kirizuku/blob/main/docs/differences-from-shizuku-next.md).
