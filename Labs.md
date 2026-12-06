# Labs & Tools

The **Labs** and **Modules** tabs collect built-in privileged tools that run directly through kirizuku's ADB server—no separate helper apps required.

## App & system control

- **App Ops:** browse and edit per-app Android App Ops permissions (allow, deny, ignore, default) across installed apps.
- **Firewall (Android 11+ / chain 3):** block network access per app using Android's built-in connectivity firewall chain, with optional mobile-data-only rules.
- **Autostart:** deny or allow background autostart (`BOOT_COMPLETED` / run-in-background ops) per app.
- **Force Dark:** hold per-app force-dark overrides automatically when listed apps are in the foreground.
- **Sound lock (Android 15+):** locks the ringer mode (e.g. vibrate or silent) while the device is locked or unlocked via an event-driven broadcast receiver, restoring the previous mode when disabled.
- **Rotation override (Android 16+):** set per-app orientation compatibility overrides via `am compat`.
- **Accessibility keep-alive:** pins selected accessibility services and automatically re-enables them via a `ContentObserver` if the OS disables them.

## Modules

- **ADB Modules:** install, enable/disable, run actions, and open WebUIs for ADB modules (compatible with the Shevery / Nightzuku module format). Includes a built-in module catalog and update checker. See [docs/adb-modules.md](https://github.com/kasimeka/kirizuku/blob/main/docs/adb-modules.md) for the module format.

## Utilities

- **Shell:** built-in interactive/one-shot ADB shell with command history, saved snippets, and output copy/save.
- **Files:** browse protected directories (such as `Android/data` and `Android/obb`) through the privileged server, plus export/import app data archives (`kirizuku-*-data-*.zip`, also accepting legacy `shizuku-next-*` archives).
- **Installer:** install APKs and split APK bundles directly through `pm install` with options (downgrade, replace, grant permissions, installer package).
- **Wi-Fi passwords:** view, export (optionally password-protected), and manage saved Wi-Fi networks.
- **Activities & Intents:** inspect exported and unexported activities per app and launch activities or broadcast intents directly.
- **Display & Power:** adjust resolution, DPI, refresh rate, and trigger reboot/power actions.
- **Device Info & Log:** view battery health/stats, CPU, thermal zones, SELinux/seccomp status, local IP, live logcat viewer, and a one-tap **Diagnostics** block on the home screen.
- **Quick Tiles:** add Quick Settings tiles for kirizuku and Labs toggles (Developer options, USB debugging, Wireless debugging, Firewall, Force Dark, Sound lock, etc.).
