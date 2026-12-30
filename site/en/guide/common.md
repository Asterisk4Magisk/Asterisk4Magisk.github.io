---
title: Common features
description: Features shared by all three apps — per-app proxy, resource management, start on boot, notifications and the Quick Settings tile, appearance, privacy, logs, and backup and restore.
---

# Common features

## Per-app proxy {#per-app-proxy}

- AsteriskNG: the **Apps** tab at the bottom.
- AsteriskMETA / AsteriskBOX: **Settings → General → Proxy app list**.

| Mode | Effect |
| --- | --- |
| **All-app mode** | Every app uses the proxy |
| **Whitelist mode** | Only listed apps use the proxy |
| **Blacklist mode** | Only listed apps bypass the proxy |

The overflow menu offers **Show system apps**, **Invert selection**, and **Clear selection**. Pull down to refresh the list of installed apps.

- **Scan Chinese apps** selects the Chinese apps it detects. Use it in blacklist mode to let those apps connect directly. Scanning is skipped in all-app mode.
- Use **Export to clipboard** and **Import from clipboard** to transfer a list. You can merge the imported list with the current one or replace it.

For the limit with FakeDNS / FakeIP in ROOT modes, see the [FAQ](./faq#fakedns-app-list).

## Resource management {#resources}

Manage the proxy core, GeoIP, GeoSite, and rule sets under **Settings → General → Resource management**.

- Tap **Update resource files** to download files from the selected **Update source**, or enable **Automatic resource updates** and set an interval.
- Tap a file to **Replace** it with a local file, **Restore** the built-in version, or delete a custom file.
- **Add custom resource file**: give it a file name and a download URL.

Resource updates take effect automatically while the service is running.

| App | Update sources |
| --- | --- |
| AsteriskNG | Loyalsoldier, V2Fly, Chocolate4U, RunetFreedom (GitHub), or a custom geodata URL |
| AsteriskMETA | MetaCubeX (GitHub), or a custom URL |
| AsteriskBOX | Default (GitHub), or a custom URL; you can also bulk-add rule sets from the sing-geoip / sing-geosite catalogs |

### Custom core

Tap **Core files** to replace the built-in core with a local executable. VPN Service and ROOT modes share the same core.

::: warning
Some features require the built-in core, including [automatic switching](./meta#auto-switch) in AsteriskMETA. If you run into compatibility issues, restore the built-in core.
:::

In ROOT modes, AsteriskMETA and AsteriskBOX leave configuration checks to the custom core at startup. VPN Service still performs full validation.

## Start on boot {#start-on-boot}

Turn on **Start on boot** under **Settings → Proxy settings (current mode)**. For VPN Service, grant VPN permission first. Some devices also require **auto-start / background activity** permission.

## Notifications and the Quick Settings tile {#notifications-and-the-quick-settings-tile}

In the current mode’s proxy settings, turn on **Show traffic statistics** (AsteriskNG) or **Show statistics** (AsteriskMETA / AsteriskBOX) to see live speeds and total traffic in the notification and status bar. To stop the proxy, expand the traffic notification and tap **Stop proxy** (AsteriskNG) or **Stop service** (AsteriskMETA / AsteriskBOX).

Tap the traffic or VPN service notification to open the proxy selection panel. From there, you can test latency, switch servers, or tap **Open main screen**. In AsteriskMETA, you can also [locate a group by app](./meta#app-proxy-groups).

Add the app’s tile to Android Quick Settings. Tap it to start or stop the proxy. If prompted for VPN permission, grant it and tap again.

- In **AsteriskNG**, long-press the tile to open the proxy selection panel while the proxy is running or the main screen when it’s stopped.
- In **AsteriskMETA / AsteriskBOX**, the default long-press action is **Open app**. To open the selection panel while the proxy is running, choose **Switch proxy** under **Settings → Personalization → Quick settings tile long press**.

## Appearance and language

- Set **Theme** to follow the system, light, or dark. For **Accent color**, choose the system default or a preset.
- **Language** options include Simplified Chinese and English. AsteriskNG also supports Русский and Tiếng Việt.

In AsteriskNG, find theme and language options under **Settings → Appearance**.

In AsteriskMETA and AsteriskBOX, open **Settings → Personalization** to choose a **Navigation bar style** (**Classic** or **Compact**), enable **Auto-hide navigation bar**, or set the **Network activity chart** to **Dots** or **Two lines**.

## Privacy {#privacy}

| Setting | What it does |
| --- | --- |
| **Hide from recent tasks** | The app does not appear in the recent tasks list |
| **Allow screenshots** | Enabled by default. Turn it off to block screenshots and screen recording of the app |
| **Hide launcher icon** | Open the app with a dialer code or by long-pressing the Quick Settings tile |

| App | Dialer code |
| --- | --- |
| AsteriskNG | `*#*#260517#*#*` |
| AsteriskMETA | `*#*#260608#*#*` |
| AsteriskBOX | `*#*#260728#*#*` |

Before hiding the icon, check that the tile or dialer code opens the app. Some devices require **auto-start / background activity** permission for dialer codes.

AsteriskNG also has **Deletion confirmation**, which asks before deleting servers, routes, groups, or resources.

## Logs {#logs}

**Settings → Logs** shows:

- **Core logs**: output from the proxy core; verbosity is set by **Log level**.
- **Access logs** (AsteriskNG): with **Record access logs** on, records where each connection went.
- **Logcat**: the app's own system log — the most useful one for startup problems.

Use **Export logs** to save a file to attach when reporting a problem. Before sharing it, remove subscription URLs, server addresses, and other sensitive data.

## Backup and restore {#backup}

**Settings → Backup and restore**:

- **Back up user data**: exports settings, servers / profiles, subscription groups, routing rules, the per-app list, and so on to a backup file.
- Tap **Restore user data**, select a backup file, and review the details before confirming.

::: warning Restoring overwrites current data
Restoring stops the proxy, disables the ROOT boot script, and resets the run mode to VPN Service. Check the run mode and start-on-boot settings afterward.
:::

Backup files contain subscription URLs and server credentials. Keep them safe and do not share them publicly.
