# Welcome
This version of Shizuku includes a more robust "start on boot" procedure which waits for a Wi-Fi connection before starting the Shizuku service. Additionally, it can enable ADB over TCP (i.e., the `adb tcpip 5555` command), which allows Shizuku to be restarted without a Wi-Fi connection. It also enables automation apps such as Tasker, MacroDroid, and Automate to start Shizuku.

# Setup Guide
In order to ensure that Shizuku properly runs on boot, please follow the steps below:

0. If you are coming from the original Shizuku, uninstall it. (You cannot update the original version with this fork. However, you can update to any future versions that are released.) Also, un-pair the original Shizuku from Wireless Debugging. NOTE: If you experience issues after following the remaining steps, you may need to press "Revoke USB debugging authorizations" in Developer Options to forcefully remove the original Shizuku from the list of authorized devices.
1. Install the Shizuku fork.
2. Follow the steps to pair and start Shizuku via Wireless Debugging from [this guide](https://shizuku.rikka.app/guide/setup/#start-via-wireless-debugging)
3. Disable battery optimizations for Shizuku (set Shizuku to Unrestricted battery usage in settings).
4. Grant Shizuku the WRITE_SECURE_SETTINGS permission (required to toggle Wireless Debugging on boot). If needed, follow [this guide](https://shizuku.rikka.app/guide/setup/#start-by-connecting-to-a-computer) to set up ADB on your computer. Then run this command: `adb shell pm grant moe.shizuku.privileged.api android.permission.WRITE_SECURE_SETTINGS`

# Using Automation Apps to Start/Stop Shizuku
If your automation app (Tasker, MacroDroid, Automate, etc.) supports sending ADB Wi-Fi commands and Shizuku has started once since the last reboot, you can stop/restart Shizuku automatically without a Wi-Fi connection. Simply have your automation app send the following shell commands over ADB Wi-Fi:

## Start Shizuku

`$(dirname $(pm path --user 0 moe.shizuku.privileged.api 2>&1 </dev/null | sed "s|.*:||"))/lib/*/libshizuku.so`

(Or copy the command from the "Start by connecting to a computer" section of Shizuku)

## Stop Shizuku

pid = `pidof shizuku_server` (set the output of this command to a variable)

`kill pid` (replace pid with the variable you used in the previous step)

# Troubleshooting
Below is a list of common problems and potential solutions. If your problem isn't listed or the solutions do not work for you, please submit a GitHub issue or email shizukuforkdev@fire.fundersclub.com

## I can't install the Shizuku fork on my device
If you are trying to update the original Shizuku to this fork, you *must* uninstall the original version first. The apps are signed with different developer keys. Once you have installed this fork, you can perform any future updates without uninstalling.

## Shizuku isn't starting on boot for me
Shizuku can only start on boot if you are on Android 11+. It will also only start once you are connected to a Wi-Fi network, as this is required for the startup process. Additionally, please make sure you've disabled battery optimizations for Shizuku and try re-granting the WRITE_SECURE_SETTINGS permission. See the setup guide above for details.

## Shizuku keeps stopping randomly
Please follow the tips listed in [this guide](https://shizuku.rikka.app/guide/setup/#start-via-wireless-debugging-start-by-connecting-to-a-computer-shizuku-randomly-stops).

## An app that uses Shizuku is sending an error "Can't bind Shizuku User Service"
Go to the "Authorized applications" menu in Shizuku and toggle the app off/on. Additionally, you can try going to Settings > Apps > [Your App] > Permissions > Additional Permissions and revoke/re-grant the Shizuku permission from there. If that doesn't work, this bug may also exist in the original Shizuku. Re-install the original Shizuku and see if the behavior persists before submitting an issue.