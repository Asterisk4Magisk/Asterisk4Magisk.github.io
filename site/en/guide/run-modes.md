---
title: Run modes & root
description: How VPN Service, TPROXY, TUN, eBPF, TUN2SOCKS, and BPF2SOCKS differ, plus root-only settings and the enhancement module.
---

# Run modes & root

Choose a mode under **Settings → Advanced settings → Run mode**, then configure it under **Proxy settings (mode name)**.

## At a glance

| Mode | Root | AsteriskNG | AsteriskMETA | AsteriskBOX | How traffic is captured |
| --- | :-: | :-: | :-: | :-: | --- |
| VPN Service | No | ✓ | ✓ | ✓ | Android `VpnService` |
| TPROXY | Yes | ✓ | ✓ | ✓ | iptables + policy routing transparent proxy |
| TUN | Yes | — | ✓ (Mihomo edition only) | ✓ | The core's own TUN inbound with auto-route / auto-redirect |
| eBPF | Yes | — | — | ✓ | sing-box eBPF inbound |
| TUN2SOCKS | Yes | ✓ | ✓ | ✓ | `hev-socks5-tunnel` creates a TUN and feeds the core's SOCKS5 inbound |
| BPF2SOCKS | Yes | ✓ | ✓ | ✓ | `bpf2socks` hijacks traffic and feeds the core's SOCKS5 inbound |

::: tip Which one?
- On devices without root, use **VPN Service**.
- On rooted devices, start with **TPROXY** if you also use another VPN app.
- **eBPF / BPF2SOCKS** require kernel support for eBPF, typically available on **GKI 5.10 or later**.
:::

## VPN Service (no root) {#vpn-service-no-root}

Grant VPN permission when prompted on first start. Common options are under **Proxy settings (VPN Service)**.

- **Append HTTP proxy** (Android 10 and later) sets an HTTP proxy for apps that use the system proxy settings.
- **Use Hev TUN**: handle the TUN device with `hev-socks5-tunnel`.
- **Bypass private addresses**: lets Android handle traffic to private addresses, such as devices on your local network, outside the VPN. Off by default.
- **Allow apps to bypass VPN** lets apps connect directly over a network they choose, such as Wi-Fi or mobile data. Off by default.
- **TUN settings**: MTU, VPN DNS, and IPv4 / IPv6 ranges.

To let the core handle DNS requests, turn on **Enable DNS hijacking** under **General → DNS settings** in AsteriskNG and AsteriskMETA, or **General → DNS management** in AsteriskBOX.

In any mode, use **Local proxy settings** to set the port, username, and password. **Dynamic local proxy port** picks a free port on each start. To allow LAN connections, enable **Listen on all network interfaces** and set a username and password.

::: warning System limitation
Android allows one active VPN at a time. Turn off “Always-on VPN” for any other VPN app first.
:::

## ROOT modes

Grant access in your root manager the first time you switch to a ROOT mode.

::: details How ROOT modes work
The app gets root through libsu. The `asteriskd` daemon runs the core and updates iptables rules or BPF maps when local IPv4 or IPv6 addresses or tethering interfaces change. It removes the current mode's rules when the service stops.
:::

### Shared root settings {#shared-root-settings}

| Setting | What it does |
| --- | --- |
| **Start on boot** | Requires a root solution that supports `service.d` scripts. See [Start on boot](./common#start-on-boot) |
| **Service control** | Starts or stops automatically by Wi-Fi, lock screen, or schedule; see [Automation & control](./automation#service-control) |
| **Enable sleep support** | On Android 13 and later, the core reduces background activity during light Doze and pauses when idle during deep Doze. It resumes when traffic arrives or the device wakes up. Experimental and off by default |
| **Enable ICMP interception** | Answers `ping` requests from all apps and selected tethering interfaces locally. Replies cannot tell you whether the destination is reachable or how long the round trip takes. Off by default |
| **Enable eBPF matcher** | TPROXY and TUN2SOCKS only. Speeds up matching for large per-app lists and supports address filtering |
| **Bypass direct addresses** | With the eBPF matcher or BPF2SOCKS, the default bypass list covers Chinese IP addresses. Change it in **Resource management**. TUN and eBPF modes use IP CIDR rule sets and ignore domain rules |
| **Bypass private addresses** | AsteriskBOX eBPF mode only. Private addresses skip the core |
| **Disable system IPv6** | Shown when IPv6 is disabled in the app; prevents IPv6 leaks through WebRTC and similar |
| **Application list enhancement** | TPROXY, TUN2SOCKS, and BPF2SOCKS only; see [Enhancement module](#enhance) below |
| **Tethering sharing** | Lets traffic from Wi-Fi / USB / Bluetooth / Ethernet tethering clients enter the proxy |
| **Ignored interfaces** | Skip the specified interfaces. Use a trailing `+` to match a prefix, e.g. `wlan+`. Each entry allows up to 15 UTF-8 bytes including `+` |
| **Private addresses** | Private addresses skip the core by default; add ranges here that should be proxied |

In TPROXY, TUN2SOCKS, and BPF2SOCKS modes, turn on **IPv6** to reach IPv6 addresses through an IPv6-capable server even on an IPv4-only network.

In TUN and eBPF modes, enter exact interface names such as `ap0` or `rndis0` under **Tethering sharing**. Wildcards, **Ignored interfaces**, and **Private addresses** are unavailable in these modes.

::: info FakeDNS and per-app proxy
With FakeDNS / FakeIP on, ROOT modes default to **All-app mode** only. To use a whitelist or blacklist, enable [Application list enhancement](#enhance) in TPROXY, TUN2SOCKS, or BPF2SOCKS mode.
:::

### Notes on each ROOT mode

- In **TPROXY**, set the **Transparent proxy port**.
- In **TUN**, select IP CIDR rule sets under **Bypass direct addresses**. AsteriskMETA also lets you choose the **TUN stack**.
- In **eBPF** (AsteriskBOX), choose the **Data plane** and **DNS mode**. `hijack` captures port 53 traffic and `respect_policy` follows the per-app list.
- **TUN2SOCKS**: set the **Internal SOCKS5 port**, TUN MTU, and address ranges.
- **BPF2SOCKS**: set the **BPF2SOCKS bridge port** and **Internal SOCKS5 port**.

Use different port numbers for the **Internal SOCKS5 port** and **Local proxy port**.

### Only one ROOT service at a time {#root-exclusive}

If you see *The ROOT proxy service is being used by X*, stop the service in the named app before starting the proxy in this one.

## Enhancement module (AsteriskEnhance) {#enhance}

[AsteriskEnhance](https://github.com/Asterisk4Magisk/AsteriskEnhance) is an optional module that routes system DNS requests according to the per-app list.

- Requires root and **Zygisk Next**. Supports TPROXY, TUN2SOCKS, and BPF2SOCKS. Using the module with BPF2SOCKS requires Android 11 or later.
- Before using **Application list enhancement**, set **Private DNS** to **Off** in Android system settings; otherwise the proxy service cannot start properly.
- Turn on **Application list enhancement** under **Settings → Proxy settings (current mode)** and follow the prompts; the app flashes the module for you (Magisk, KernelSU, and APatch are supported).
- **Reboot the device** after installing or updating the module.
- If automatic flashing fails, export the app's APK, rename `.apk` to `.zip`, and flash it manually in your root manager.
