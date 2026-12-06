Before reporting a bug, make sure you are on the latest release from [GitHub Releases](https://github.com/kasimeka/kirizuku/releases/latest). If your issue isn't covered below, check or open an issue on [kasimeka/kirizuku/issues](https://github.com/kasimeka/kirizuku/issues) and include the Diagnostics block from the home screen.

## I can't install kirizuku on my device

- If official Shizuku, thedjchi's fork, or Shizuku-Next is installed, you **must** uninstall it first—kirizuku is signed with a different key. Export your settings first if you want to import them into kirizuku.

## I can't enter the pairing code

- On MIUI / HyperOS (Xiaomi & POCO), switch the notification style (`Settings > Notifications > Notification shade`) to **Android**.
- Try enabling **Legacy pairing** in kirizuku's Settings.

## I can't start kirizuku manually

- Whitelist kirizuku in any firewall, ad-blocker, or VPN app (local loopback traffic to `127.0.0.1` must be allowed).
- Toggle **Wireless debugging** off and back on if discovery hangs.
- Un-pair and re-pair kirizuku under **Developer options > Wireless debugging**, or tap **Revoke USB debugging authorizations** and pair again.

## Loopback doesn't bring Shizuku back after Wi-Fi disconnects

When Wi-Fi goes, Android stops ADB and Shizuku with it, and Loopback starts it again by connecting to ADB on the phone itself (`127.0.0.1`). With no Wi-Fi, the phone is on mobile data or no network at all, and a firewall that blocks kirizuku there blocks that connection too: the restart stalls or never finishes, even though nothing leaves the phone.

- Allow kirizuku network access on **every** network type, mobile data included, in any firewall, ad-blocker or VPN app (NetGuard, ShizuWall, RethinkDNS and similar).
- **MIUI / HyperOS (Xiaomi & POCO):** the system has its own per-app data restriction. Open kirizuku's app info (`Settings > Apps > Manage apps > kirizuku`), go to **Restrict data usage** (or the Security app's **Data usage > Network access** on older MIUI), and allow both **Wi-Fi** and **Mobile data**.
- Keep **TCP mode** on: Loopback needs it, and turns it on by itself.

## Shizuku isn't starting on boot

- Ensure **Start on boot** is enabled in Settings (try toggling it off and back on).
  - On Xiaomi/OPPO/vivo/OnePlus devices, also enable the ROM's per-app **Autostart** permission for kirizuku.
- Disable battery optimizations for kirizuku.
- Whitelist kirizuku in firewall, ad-blocker, and VPN apps.
- Re-grant `WRITE_SECURE_SETTINGS` if needed (used to toggle debugging settings on boot):
  ```sh
  adb shell pm grant moe.shizuku.privileged.api android.permission.WRITE_SECURE_SETTINGS
  ```
- Allow background execution if the ROM restricts it:
  ```sh
  adb shell cmd appops set moe.shizuku.privileged.api RUN_IN_BACKGROUND allow
  adb shell cmd appops set moe.shizuku.privileged.api RUN_ANY_IN_BACKGROUND allow
  ```

## The status card says "The permission of ADB is limited"

- **MIUI / HyperOS (Xiaomi & POCO):** enable **USB debugging (Security settings)** in Developer options (separate from regular USB debugging).
- **ColorOS (OPPO & OnePlus):** disable **Permission monitoring** in Developer options.
- **Flyme (Meizu):** disable **Flyme payment protection** in Developer options.

## Shizuku keeps stopping randomly

- **Samsung:** dial `*#0808#` and select **MTP + ADB**, then tap **OK**.
- **Other devices:** set `Developer options > Default USB configuration` to **Charging only** / **No data transfer**.
- Enable **Disable adb authorization timeout** in Developer options.
- Disable battery optimizations for kirizuku.
- **EMUI (Huawei):** enable **Allow ADB debugging in 'Charge only' mode** in Developer options.
- **MIUI / HyperOS:** disable automatic security scans that turn off Developer options.
- **Sony:** dismiss/avoid the USB mode dialog when plugging in a cable.

> [!NOTE]
> Connecting a wired Android Auto session or switching USB modes restarts `adbd` and will stop the server. Enable **Watchdog** so kirizuku restarts automatically afterward.

## An app isn't working with kirizuku

- Open the **Apps** tab in kirizuku and toggle the app off and back on.
- Check whether the issue is in the client app itself before filing a kirizuku bug report.
