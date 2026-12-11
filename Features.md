## Loopback

**Loopback** is kirizuku's start method for running over ADB without Wi-Fi or USB debugging. Unlike upstream's "Without Wi-Fi" method—which turns USB debugging on for every start—Loopback leaves USB debugging off the whole time.

- Requests wireless debugging so Android brings up `adbd` before checking for Wi-Fi, then connects locally.
- Dropping Wi-Fi later does not kill the server.
- If the server needs to restart offline, kirizuku finds `adbd` on its classic TCP port (default `54321`) and reconnects.
- If wireless debugging is stuck on while `adbd` is down, kirizuku cycles the toggle to recover.
- When Wi-Fi is connected, Loopback starts the same way as regular wireless debugging.

## Hiding

**Hiding** temporarily disables the actual system feature (Developer options, USB debugging, wireless debugging, accessibility services, VPN, etc.) while a listed app is active (e.g. banking or payment apps), then restores it once you leave. Because it turns off the real feature rather than spoofing a check, anything relying on that feature is inactive while the app is in the foreground.

- Uses a hybrid synchronous `IActivityController` hook plus an event-driven watch service (`HidingWatchService`)—no idle polling.
- Keeps signals hidden across overlays such as biometric prompts.
- Only restores settings kirizuku actually recorded turning off (`putBack`)—never re-enabling switches that were already off.
- Supports filtering system apps and an optional **Restart on open** toggle when an app needs to re-read hidden settings cleanly.

## Live debugging switches & safety warnings

The home screen's Developer options, USB debugging, and Wireless debugging switches mirror live system settings. Turning off any switch that would stop a running server or close an open ADB TCP port shows a confirmation dialog first explaining what will stop; confirming applies the change.

## Watchdog

Automatically restarts `shizuku_server` if it stops unexpectedly and notifies you with [troubleshooting steps](./Troubleshooting#shizuku-keeps-stopping-randomly).

- **Server-side (`ServerWatchdog`):** uses one-shot `IBinder.linkToDeath` callbacks on system services and a 60-second on-demand main-looper hang probe instead of continuous 5-second polling.
- **Manager-side (`WatchdogService` & `WatchdogAlarmReceiver`):** uses Doze-respecting non-wakeup `ELAPSED_REALTIME` alarms and cancels its recovery loop completely while the server is running.

## `kish`

`kish` replaces `rish` for running privileged ADB shell commands from any terminal app (such as Termux):

- `kish CMD` runs a single command like `sudo` and returns its real exit code (including across pipes).
- `kish` with no arguments opens an interactive shell.
- Ships a small `kish.dex` loader that locates kirizuku automatically.

## Start on boot & ADB without Developer options

- **Start on boot:** automatically starts kirizuku after a reboot (and starts Watchdog if enabled).
- **ADB without Developer options:** hides the Developer options setting while keeping only the active ADB transport running, without unexpectedly re-enabling switches that were off.

## TCP mode

Switches `adbd` to TCP/IP mode (`adb tcpip`) so restarts work without Wi-Fi until the next reboot. If **Loopback** works on your device, you likely do not need TCP mode.

- Turning TCP mode off only prompts for confirmation if wireless debugging or Shizuku is active; confirming sends `usb:` to close the port.

> [!WARNING]
> An open ADB TCP port allows local or network ADB clients to send an authorization prompt. Never accept an unfamiliar "Allow USB debugging" prompt.

## Intents

Automation apps (Tasker, MacroDroid, Automate) can start or stop kirizuku on demand using the intents listed in Settings.

> [!IMPORTANT]
> When Watchdog is enabled, stop kirizuku via the stop button or stop intent rather than killing the PID, so Watchdog knows the stop was intentional.

## Stealth mode

Exports a clone APK with a different package name to hide kirizuku from apps that scan for `moe.shizuku.privileged.api`. Includes a temporary stub app option for Shizuku clients that check the original package name.

> [!IMPORTANT]
> When using a Stealth clone, update through the in-app updater (Settings > Check for updates) so the clone keeps its signing key.

## Settings backup & updates

- **Backup & restore:** exports preferences, hiding/accessibility lists, bookmarks, and autostart rules to `kirizuku-settings-*.json`. Also imports legacy `shizuku-next-settings-*.json` backups.
- **Updates:** Settings > **Check for updates** toggles automatic update checks (tapping the row checks immediately) and always checks the newest release on [GitHub Releases](https://github.com/kasimeka/kirizuku/releases).
