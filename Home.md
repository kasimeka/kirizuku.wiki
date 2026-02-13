# Welcome!
This Wiki contains the following sections:
* [About](#about) - What is Shizuku, how it works, why it's needed
* [Setup](#setup) - How to start the Shizuku service, how to grant the Shizuku permission to apps
* [Features](#features) - Descriptions, notes, tips, and warnings for each feature in the app
* [Troubleshooting](#troubleshooting) - List of common issues and potential solutions

# About

### What is Shizuku?
Shizuku is an Android app that makes it easier for other apps to provide users with powerful features that require ADB/root privileges.

### How does Shizuku work on a technical level?
Shizuku will guide you to start a privileged service with either ADB (for non-rooted devices) or root. Once this service is running, it will send its "binder" (i.e., an interface for other apps to communicate with the privileged service) to apps which have requested the Shizuku permission.

Apps which have been granted the Shizuku permission can use the binder to call system APIs through the privileged service. The privileged service will return the results back to the app.

### Why would I need Shizuku?
If an app on your device supports Shizuku, and a feature you would like to use requires Shizuku, then you will need to install this app.

### Why should I install this fork over the original version?
* **More reliable** - Watchdog, TCP mode, and the improved start on boot ensure near 100% uptime. The privileged service in the original app often stops without warning, which is frustrating for users who need Shizuku running all the time.
* **More flexible** - This fork allows automation apps to start/stop Shizuku on-demand, and TCP mode lets you restart Shizuku without Wi-Fi (it only requires Wi-Fi for the first start after a reboot).
* **More secure** - Shizuku can auto-disable USB debugging when stopped, reducing the risk of attacks when you aren't using Shizuku.
* **Stealth mode*** - Shizuku can hide itself from certain apps (e.g., banking apps) that don't work when Shizuku is installed.
* **Compatible with more devices** - This fork works on devices with MediaTek chips running Android 15+, as well as Android/Google TVs and VR headsets.
* **Constantly updated** - Updates are released consistently, new features are always being added, and community feedback is valued! In contrast, the original app hasn't seen significant development since 2023.

**Currently in beta*

# Setup

> [!IMPORTANT]
You must uninstall the original Shizuku before installing the fork. If you are starting Shizuku via Wireless Debugging, you should also un-pair the original Shizuku from Wireless Debugging.

### Starting Shizuku
Simply follow the steps to start Shizuku from [this guide](https://shizuku.rikka.app/guide/setup/#start-shizuku). On non-rooted devices, either a Wi-Fi connection (Android 11+ only) or a computer is required to start the service.

> [!NOTE]
If you are starting Shizuku via Wireless Debugging, you only need to perform the pairing once.

> [!CAUTION]
On non-rooted devices, USB debugging must stay enabled to keep the privileged service alive. This setting makes your device more vulnerable to attacks. If your device is connected to an unfamiliar USB port or your device is stolen, someone could install malware or access your private data.
<br><br>
There is an option in Shizuku to auto-disable USB debugging when stopping the privileged service. If you do not need USB debugging for any other reason, you should enable this option to reduce the risk of attacks. 

### Granting the Shizuku permission to other apps
Once the service is running, you can manage which apps can use Shizuku from the Authorized Applications screen. Apps can also show you a permission pop-up asking for the Shizuku permission.

> [!WARNING]
Like any normal permission, you should only grant the Shizuku permission to apps that you trust. Shizuku is a powerful tool, and malicious apps could use the Shizuku permission to harm your device or access your data.

# Features

## Start on boot
This option will automatically start Shizuku after a reboot. Additionally, the Watchdog service will start if the option is enabled. This option works on all devices (including non-rooted). On unrooted Android 11+ devices, Shizuku will wait for a Wi-Fi connection before proceeding (this is required to enable wireless debugging and start Shizuku).

> [!NOTE]
It may take a few minutes before the startup process begins, even if a Wi-Fi connection is established immediately after a reboot.

## TCP mode
This option switches your device to the TCP/IP debugging mode when starting Shizuku. This is the equivalent of the `adb tcpip` command.

> [!TIP]
With this option enabled, Shizuku only requires Wi-Fi on the first start after a reboot. Any later restarts can be done without Wi-Fi! This is useful when certain apps (e.g., some banking apps) require you to disable USB debugging or developer options before being able to use the app, as you can immediately restart Shizuku afterwards without Wi-Fi.

> [!CAUTION]
TCP mode is more insecure than the normal Wireless Debugging mode that is used to start Shizuku. Anyone can send a prompt to your device asking you to "Allow USB debugging" for the device that's trying to connect. Shizuku will only prompt you to "Allow USB debugging" when you start Shizuku in TCP mode. NEVER accept the prompt if you aren't sure where it came from.

## Watchdog

This option automatically restarts Shizuku if it stops unexpectedly. It can also send a notification when it crashes and suggest [potential fixes](#shizuku-keeps-stopping-randomly).

> [!TIP]
The crash notification can be disabled from the app's notification categories.

## Integration with automation apps

Automation apps (e.g. Tasker, MacroDroid, Automate) can start/stop Shizuku on-demand using intents. The parameters for the start/stop intents are listed in the app.

> [!IMPORTANT]
If you are using the Watchdog feature, you MUST stop Shizuku with an intent. DO NOT use the `kill pid` command or disable USB debugging to stop Shizuku. Otherwise, the watchdog will think that Shizuku crashed and restart the service.

> [!NOTE]
Please check the documentation for your automation app to learn how to send intents.

## [BETA] Stealth mode

Shizuku can hide itself from other apps by changing its package name. When enabled for the first time, it will ask you to choose a folder where the clone APK will be saved. Shizuku will then uninstall itself, and you can install the clone.

The feature also provides a way to temporarily unhide Shizuku by installing a "stub application" with the original package name, so that it appears like Shizuku is installed. This is useful for some Shizuku-enabled apps that check if Shizuku is installed by package name before performing certain actions. When you're done, you can re-hide Shizuku, which uninstalls the stub application.

If you'd like to permanently unhide Shizuku, you'll need to uninstall the clone and re-install the normal version of the fork from GitHub.

> [!IMPORTANT]
You'll need to re-configure Shizuku when enabling stealth mode for the first time. If you control Shizuku with an automation app, make sure to update the intents.
<br><br>
Also, you MUST update Shizuku through the in-app update feature. This applies even if you have Shizuku temporarily unhidden. Updating manually or with apps like Obtanium WILL NOT WORK because the clone signature is different from the original signature.

> [!NOTE]
Some apps may still be able to detect Shizuku even when hidden. Unfortunately, nothing can be done about this. However, this feature should work on most apps.

# Troubleshooting

Below is a list of common problems and potential solutions. Before proceeding, please ensure you are using the latest version of the app. If your problem isn't listed or the solutions do not work for you, review the existing GitHub issues to see if your issue was already reported. Otherwise, please submit a GitHub issue or email thedjchidev@gmail.com

## I can't install the Shizuku fork on my device

* If you currently have the original Shizuku installed, you **must** uninstall it before installing this fork. The apps are signed with different developer keys.

> [!TIP]
Once you have installed this fork, you can perform any future updates without uninstalling.

## Shizuku isn't starting on boot for me

> [!NOTE]
If needed, follow [this guide](https://shizuku.rikka.app/guide/setup/#start-by-connecting-to-a-computer) to set up ADB on your computer so you can run the commands in this section.

* Ensure "Start on boot" is enabled in settings. If it was already enabled, try disabling and re-enabling it
* Disable battery optimizations for Shizuku
    * ZTE Devices: Additionally, go to Settings > Battery > Optimize by Scenes > Sleep Mode and toggle ON and OFF again. Due to an OS bug, it shows as disabled by default but is actually enabled and will prevent Shizuku from starting on boot at night
* Ensure Shizuku is whitelisted in all firewall, ad-block, VPN, or similar apps that can restrict network access
* Try re-granting the WRITE_SECURE_SETTINGS permission (required to toggle USB and Wireless Debugging on boot)
  * `adb shell pm grant moe.shizuku.privileged.api android.permission.WRITE_SECURE_SETTINGS`
* Try grant the following permissions to ensure Shizuku can run in the background:
  * `adb shell cmd appops set moe.shizuku.privileged.api RUN_IN_BACKGROUND allow`
  * `adb shell cmd appops set moe.shizuku.privileged.api RUN_ANY_IN_BACKGROUND allow`

> [!NOTE]
> Shizuku can only start on boot if you are on Android 11+. It will also only start once you are connected to a Wi-Fi network, as this is required for the startup process.

## Shizuku can't be started manually

* Ensure Shizuku is whitelisted in all firewall, ad-block, VPN, or similar apps that can restrict network access
* Try toggling Wireless Debugging off/on if you are stuck on the searching dialog
* Ensure Shizuku is paired with wireless debugging. If it's already paired, try un-pairing and re-pairing it. If that still doesn't work, try tapping "Revoke USB debugging authorizations" in Developer Options and re-pair.

## Shizuku keeps stopping randomly
* If you are using a Samsung device, try dialing `*#0808#` in the phone app and selecting MTP + ADB from the menu, then hit OK (even if it was already selected).
* If you are using a non-Samsung device, go to Settings > Developer Options > Default USB configuration and set to "Charging only" or "No data transfer"
* Follow the other tips listed in [this guide](https://shizuku.rikka.app/guide/setup/#start-via-wireless-debugging-start-by-connecting-to-a-computer-shizuku-randomly-stops).

> [!NOTE]
> If you use Android Auto and connect with a physical cable, Shizuku will crash. Similarly, switching USB modes will also cause Shizuku to crash. There is no known fix for this behavior. Consider using the watchdog to keep Shizuku alive in these cases.

## One of my apps is not working with Shizuku

* Go to the "Authorized applications" menu in Shizuku and toggle the app off/on.

> [!NOTE]
> Before reporting a bug about Shizuku not working with a specific application, please make sure that the bug is due to Shizuku itself, and not a faulty implementation of Shizuku in the other app. I cannot control how other apps implement Shizuku's API.

## I keep seeing a Toast message that says "This service is only supported on TV devices"
* Some apps (e.g., Tasker, MacroDroid) have an option to "keep accessibility services running." Shizuku must be excluded from these lists.
  * Tasker: go to `Preferences > Monitor > Keep Accessibility Running` and make sure Shizuku is unchecked
  * MacroDroid: go to `Settings > Keep Accessibility Services Running` and make sure Shizuku is unchecked