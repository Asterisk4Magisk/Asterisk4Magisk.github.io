---
title: Getting started
description: Download and install an Asterisk app, import a subscription, and make your first connection.
---

# Getting started

## Requirements

- Android 8.0 or later.
- The default VPN Service mode works without root. ROOT modes require Magisk, KernelSU, APatch, or a similar root solution.

## Download {#download}

Download the official APK for your device’s architecture from the app’s GitHub Releases page.

- [AsteriskNG Releases](https://github.com/Asterisk4Magisk/AsteriskNG/releases/latest)
- [AsteriskMETA Releases](https://github.com/Asterisk4Magisk/AsteriskMETA/releases/latest)
- [AsteriskBOX Releases](https://github.com/Asterisk4Magisk/AsteriskBOX/releases/latest)

| File name contains | For |
| --- | --- |
| `arm64-v8a` | Almost all recent phones and tablets (recommended) |
| `armeabi-v7a` | Older 32-bit ARM devices |
| `x86_64` / `x86` | Emulators and some x86 tablets |
| `universal` | Includes all architectures. Choose this if unsure |

::: info Two core editions of AsteriskMETA
APKs with `-meow` in the file name use **Meow**. All others use **Mihomo**. See [AsteriskMETA · Core editions](./meta#core-editions).
:::

## First connection

These steps use the default VPN Service mode.

::: tip Local network permission on Android 17
On Android 17 and later, grant **local network** permission when you first open the app if you use LAN servers, **Listen on all network interfaces**, or tethering.
:::

### AsteriskNG

1. In **Settings → General → Group management**, tap **Add subscription**, enter the URL, and save. On the **Proxy** page, tap **Update subscriptions** in the overflow menu.
2. Select a server and tap **Start proxy**. The first time Android asks for VPN permission, tap **OK**.

To add a single server, tap the add button on the **Proxy** page and choose **Scan QR code**, **Import from clipboard**, **Import from file**, or **Manual input**.

### AsteriskMETA

1. On the **Profiles** page, tap **Add profile**. Choose **URL** and enter your subscription URL, or import a profile via **File** or **QR code**.
2. Save and select the profile. On **Home**, tap the service status at the top of the card and grant VPN permission when prompted.
3. Switch servers within a policy group on the **Proxies** page.

### AsteriskBOX

1. On the **Groups** page, tap **Add group**. Choose **Enter manually** and enter your subscription URL, or import via **File** or **QR code**.
2. Once the group syncs, go to **Home**, tap the service status at the top of the card, and grant VPN permission when prompted.
3. Switch servers in the selectors on the **Proxies** page.

If your provider offers a one-tap import link, open it to import your subscription.

::: details Subscription import link formats
`url` is the subscription URL. `name` is optional.

- `clash://install-config?url=…`, `clashmeta://install-config?url=…` (all three apps)
- `v2rayng://install-sub?url=…` (AsteriskNG, AsteriskBOX)
- `sing-box://import-remote-profile?url=…` (AsteriskBOX)
:::

## Check that it works

- A key (VPN) icon in the status bar means the VPN Service is up.
- On AsteriskMETA / AsteriskBOX, Home shows uptime, traffic, and **Network status** (local and egress addresses).
- On AsteriskNG, use **Real connection test** on the **Proxy** page to check whether a server works.

If the **Failed to start proxy** dialog appears, check the details and tap **Copy log** to copy the error report. See [FAQ & troubleshooting](./faq#general-troubleshooting-steps).

## Next steps

- [Set up per-app proxy](./common#per-app-proxy)
- [Configure ROOT modes and tethering](./run-modes)
- [Start the proxy on boot](./common#start-on-boot)
