# Installing

Requires **Android 11+**. Download the latest APK from [GitHub Releases](https://github.com/kasimeka/kirizuku/releases/latest).

You may need to allow "Install unknown apps" to install the APK.

> [!IMPORTANT]
> kirizuku is signed with its own key, so it cannot be installed over official Shizuku, thedjchi's fork, or Shizuku-Next. Export your settings, uninstall the old manager, and install kirizuku (kirizuku imports legacy `shizuku-next-settings-*.json` backups directly). Any server started by the old manager stays running until stopped or rebooted.

# Starting

kirizuku is ADB-only and supports three start methods:

| Method | On-Device | Start on Boot | Works Without Wi-Fi | Keeps USB Debugging Off |
| :--- | :---: | :---: | :---: | :---: |
| **Loopback** | ✅ | ✅ | ✅ | ✅ |
| **Wireless debugging** | ✅ | ✅* | ❌ | ✅ |
| **USB / PC** | ❌ | ❌ | ✅ | ❌ |

*\*Requires Wi-Fi to start unless TCP mode was opened earlier in the boot.*

## Loopback (recommended)

**Loopback** starts over ADB without needing Wi-Fi or USB debugging. It requests wireless debugging so Android brings up `adbd` before checking for Wi-Fi, then connects locally while leaving USB debugging off the whole time. Dropping Wi-Fi later does not kill the server.

1. Complete the one-time **Pairing** steps below while on Wi-Fi.
2. Select **Loopback** as your start method and tap **Start**.

## Wireless debugging

Requires a one-time pairing setup over Wi-Fi. Once paired, you can start directly from the app whenever Wi-Fi is connected.

### Pairing

1. Open kirizuku and tap **Pair**. A pairing notification appears.
2. Enable **Developer options** (`Settings > About phone > tap Build number 7 times`).
3. Open **Developer options** and enable **Wireless debugging** (tap **Allow** on the current network).
4. Tap the **Wireless debugging** row (not just the toggle) and select **Pair device with pairing code**.
5. Enter the 6-digit code into the pairing notification.

## USB / PC

1. Enable **Developer options** and **USB debugging**.
2. Connect the device to a computer with [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools) installed and accept the "Allow USB debugging" prompt.
3. Run the command shown in kirizuku's **View command** card.
4. After the first start, the server links its starter at `/data/local/tmp/kirizuku`, so future USB starts only need:
   ```sh
   adb shell /data/local/tmp/kirizuku
   ```

# Granting permissions to apps

Once the server is running, manage app access from the **Apps** tab, or accept permission prompts when Shizuku-compatible apps ask for access.

> [!WARNING]
> Only grant Shizuku access to apps you trust. ADB (`shell`) privileges can read app data, modify system settings, and install or remove packages.
