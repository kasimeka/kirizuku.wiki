# Welcome

This version of Shizuku includes some extra features over the original version, such as:
* A more robust "start on boot" procedure which waits for a Wi-Fi connection before starting the Shizuku service
* Support for enabling ADB over TCP on boot (i.e., the `adb tcpip` command) - after it successfully connects once with Wi-Fi, you can stop/restart Shizuku without a Wi-Fi connection!
* A watchdog service that automatically restarts Shizuku if it stops unexpectedly
* Start/stop intents for automation apps (e.g., Tasker, MacroDroid, Automate) to toggle Shizuku on-demand

# Setup Guide

In order to ensure that Shizuku properly runs on boot, please follow the steps below:

0. If you are coming from the original Shizuku, uninstall it. (You cannot update the original version with this fork. However, you can update to any future versions that are released.) Also, un-pair the original Shizuku from Wireless Debugging.

> [!TIP]
> If you experience issues after following the remaining steps, you may need to press "Revoke USB debugging authorizations" in Developer Options to forcefully remove the original Shizuku from the list of authorized devices.

1. Install the Shizuku fork.

2. Follow the steps to pair and start Shizuku via Wireless Debugging from [this guide](https://shizuku.rikka.app/guide/setup/#start-via-wireless-debugging).

3. In Shizuku's settings menu, enable the start on boot option. Disable battery optimization if prompted.

# Using Automation Apps to Start/Stop Shizuku

If your automation app (e.g. Tasker, MacroDroid, Automate) supports sending Intents and **Shizuku has started once since the last reboot**, you can stop/restart Shizuku automatically without a Wi-Fi connection. Simply have your automation app send the following Intents:

## Start Shizuku

Action: `moe.shizuku.privileged.api.START`

Package: `moe.shizuku.privileged.api`

Class: `moe.shizuku.manager.receiver.ManualStartReceiver`

Target: `Broadcast Receiver`

## Stop Shizuku

Action: `moe.shizuku.privileged.api.STOP`

Package: `moe.shizuku.privileged.api`

Class: `moe.shizuku.manager.receiver.ManualStopReceiver`

Target: `Broadcast Receiver`

> [!IMPORTANT]
> If you are using watchdog, DO NOT use a command to turn off USB debugging or kill the server with `kill pid`. The watchdog will restart the service, as it will think that it crashed.

# Troubleshooting

Below is a list of common problems and potential solutions. If your problem isn't listed or the solutions do not work for you, please submit a GitHub issue or email shizukuforkdev@fire.fundersclub.com

## I can't install the Shizuku fork on my device

* If you are trying to update the original Shizuku to this fork, you **must** uninstall the original version first. The apps are signed with different developer keys.

> [!TIP]
> Once you have installed this fork, you can perform any future updates without uninstalling.

## Shizuku isn't starting on boot for me

> [!NOTE]
> If needed, follow [this guide](https://shizuku.rikka.app/guide/setup/#start-by-connecting-to-a-computer) to set up ADB on your computer so you can run the commands in this section.

* Ensure you are on version r1161 or later and "Start on boot" is enabled. Especially relevant if you came from a pre-r1155 version, as start on boot is disabled by default now.
* Disable battery optimizations for Shizuku
* Try re-granting the WRITE_SECURE_SETTINGS permission (required to toggle Wireless Debugging on boot)
  * `adb shell pm grant moe.shizuku.privileged.api android.permission.WRITE_SECURE_SETTINGS`
* Grant the following permissions to ensure Shizuku can run in the background:
  * `adb shell cmd appops set moe.shizuku.privileged.api RUN_IN_BACKGROUND allow`
  * `adb shell cmd appops set moe.shizuku.privileged.api RUN_ANY_IN_BACKGROUND allow`
* Make sure Shizuku hasn't been suspended or disabled by Android:
  * `adb shell pm enable moe.shizuku.privileged.api`
  * `adb shell pm unsuspend moe.shizuku.privileged.api`

> [!NOTE]
> Shizuku can only start on boot if you are on Android 11+. It will also only start once you are connected to a Wi-Fi network, as this is required for the startup process.

## Shizuku keeps stopping randomly

* If you are using a Samsung device, try dialing `*#0808#` in the phone app and selecting MTP + ADB from the menu.
* If you are using a non-Samsung device, go to Settings > Developer Options > Default USB configuration and set to "Charging only"
* Follow the tips listed in [this guide](https://shizuku.rikka.app/guide/setup/#start-via-wireless-debugging-start-by-connecting-to-a-computer-shizuku-randomly-stops).

## An app that uses Shizuku is sending an error "Can't bind Shizuku User Service"

* Go to the "Authorized applications" menu in Shizuku and toggle the app off/on.
* Go to Settings > Apps > [Your App] > Permissions > Additional Permissions and revoke/re-grant the Shizuku permission from there

> [!NOTE]
> If either solution doesn't work, this bug may also exist in the original Shizuku. Re-install the original Shizuku and see if the behavior persists before submitting an issue.