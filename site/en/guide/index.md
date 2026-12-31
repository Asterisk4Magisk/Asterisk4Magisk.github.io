---
title: Overview
description: The Asterisk App Family user guide — installing, configuring, and troubleshooting AsteriskNG, AsteriskMETA, and AsteriskBOX.
---

# Overview

The Asterisk App Family includes three open-source Android proxy clients. They differ mainly in the proxy core and how you configure it.

| App | Version | Proxy core | Configuration |
| --- | --- | --- | --- |
| [AsteriskNG](./ng) | 1.5.9 | Xray | Servers (share links / subscription groups) |
| [AsteriskMETA](./meta) | 1.3.9 | Mihomo or Meow | Profiles (Clash / Mihomo YAML) |
| [AsteriskBOX](./box) | 1.2.9 | sing-box | Outbound groups + selectors + routing |

## Which app should I use?

All three apps support subscriptions. Choose based on your subscription format and how you manage connections.

- **AsteriskNG** offers a v2rayNG-style server list for editing and sharing individual servers, building strategy groups, and chaining proxies.
- **AsteriskMETA** uses the policy groups and routing rules in a Clash or Mihomo subscription directly.
- **AsteriskBOX** lets you customize DNS, routing, and outbounds and configure VPN endpoints such as WireGuard, OpenVPN, OpenConnect, and Tailscale.

You can install all three apps together. Only one can run in a [ROOT mode](./run-modes#root-exclusive) at a time.

## How to read this guide

1. Follow [Getting started](./getting-started) to install an app, import a subscription, and connect.
2. See [Run modes & root](./run-modes) to choose a mode for your device.
3. See [Common features](./common) for per-app proxy, resource management, backups, and more.
4. Configure [AsteriskNG](./ng), [AsteriskMETA](./meta), or [AsteriskBOX](./box).
5. See [Automation & control](./automation) to schedule the proxy or control it with Tasker or adb.
6. Customize the core configuration for [Xray](./core-xray), [Mihomo](./core-mihomo), or [sing-box](./core-singbox).
7. For help with errors, see [FAQ & troubleshooting](./faq).

## Getting help

- Source code and releases: [GitHub · Asterisk4Magisk](https://github.com/Asterisk4Magisk)
- Discussion and announcements: [Telegram channel](https://t.me/Asterisk4Magisk)
- When reporting a problem, include the app version, run mode, Android version, and the logs exported from **Settings → Logs**.
