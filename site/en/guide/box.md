---
title: AsteriskBOX
description: AsteriskBOX (sing-box) guide — outbound groups and subscriptions, selectors, VPN endpoints, DNS management, routing management, sniffing, override scripts, protocol plugins, and tools.
---

# AsteriskBOX

AsteriskBOX uses **sing-box**. Manage outbounds, selectors, endpoints, DNS, and routing separately, or adjust the configuration with JSON and override scripts.

## How the configuration fits together

| Module | sing-box section | Where to manage it |
| --- | --- | --- |
| Groups and outbounds (servers) | `outbounds` | **Groups** tab, **Settings → Outbound management** |
| Selectors (Selector / URLTest) | selector / urltest in `outbounds` | **Settings → Selector management**; switch on the **Proxies** tab |
| Endpoints (WireGuard, Tailscale, …) | `endpoints` | **Settings → Endpoint management** |
| DNS servers and rules | `dns` | **Settings → DNS management** |
| Routing rules | `route` | **Settings → Routing management** |
| Override script (optional) | Final changes to the generated result | **Settings → Advanced settings → Override script** |

- Every outbound group comes with a managed selector whose members follow the group automatically; custom selectors can freely combine outbounds from several groups.
- Routing and DNS rules can reference outbounds, selectors, or endpoints.

## Home {#home}

Home shows service status and uptime, the current outbound and its latency, today’s traffic, and live speeds.

- Tap the service status at the top of the Home card to start or stop the service. To move the switch, select **Navigation bar** under **Settings → Personalization → Main switch location**.
- Set **Proxy mode** to **Rule** for rule-based routing, **Global** to use the global selector, or **Direct**.
- Tap **Traffic**, **Connections**, **Resource**, or **Network** for details. In **Connections**, view connections by app, search by protocol, or filter for proxied or direct traffic. Open a connection to see its **Detected protocol**.
- With the built-in core, filter queries under **Connections → DNS** or select a proxy group under **Network → Measurement target** to see its **Entry IP** and **Exit IP**.
- With the built-in core and a Tailscale endpoint configured, start the service and open **Connections → Tailscale** to check device status, test latency, or change the **Exit node**.
- Tap the floating window button at the top of **Connections** to monitor connections outside the app. Grant overlay permission on first use. Expand an active connection and tap **Close this connection** to disconnect it.

## Groups and outbounds

### Adding a group {#adding-a-group}

Tap **Add group** on the **Groups** page and choose how to add it.

- Choose **Enter manually** to enter a subscription URL. Leave it blank to create a **Local group**.
- Choose **File** to import sing-box JSON, Mihomo YAML, or a file of server links.
- Choose **QR code** to scan and sync a subscription.

| Field | Notes |
| --- | --- |
| **Name** | If left empty, named automatically after the first sync |
| **Update interval (hours, optional)** | Automatic update period |
| **Update through the running proxy** | Download the subscription through the proxy |
| **User-Agent** | sing-box, Clash Meta, v2rayNG, or custom |
| **Custom request headers (JSON)** | Set the HTTP headers your subscription provider requires. The app sends a device ID (`x-hwid`) by default |
| **Mihomo Age secret key** | Decrypts subscriptions encrypted with Age |
| **Strict import** | If any entry in the subscription is invalid, keep the existing servers instead of updating |
| **Alias regex filter** | Skip outbounds with matching names when the subscription updates |
| **Pre-proxy** / **Exit proxy** | Add a hop before or after the selected outbound, or both |

Tap **Update all group subscriptions** to sync all subscriptions. Group cards show traffic usage and expiry.

When importing a Mihomo YAML subscription, the app filters servers according to the rules in `proxy-providers`, then applies renaming rules and supported overrides.

Open **Share** on a group card to share the subscription URL via **Subscription QR code** or **Copy subscription link**. You can also copy outbound links in bulk or choose **Export links to file**. Both skip outbounds without standard share links and are unavailable while syncing.

### Outbounds {#outbounds}

In a group, choose **Import outbound** to add servers from a QR code, file, or the clipboard. To enter the settings yourself, choose **Add outbound**.

Built-in protocols include SOCKS, HTTP, NaiveProxy, Shadowsocks, VMess, Trojan, Hysteria, Hysteria 2, VLESS, ShadowTLS, TUIC, AnyTLS, Snell, and SSH. For additional protocols, see [Protocol plugins](#plugins).

For TCP connections, **TLS fragmentation** offers **TCP segmentation**, **Out-of-order TCP segments**, and **TLS record fragmentation**. Out-of-order segments require a direct TCP connection to the server.

Tap the latency on an outbound card to test it, or choose **PING this group** in the list menu. To share an outbound, choose **Copy URL**, **Generate QR code**, or **Copy JSON**.

- Share Hysteria2 Realm outbounds as `hysteria2+realm://` links. You can also import the shorter `hy2+realm://` form. Realm does not support port hopping.

When editing groups or outbounds while the service is running, tap **Apply now**. If a subscription update changes outbounds or a resource file is updated, VPN Service reloads the configuration and ROOT modes restart the service.

## Proxies {#proxies}

The **Proxies** page lists all selectors. Once the service is running, tap a server to switch. Long-press a nested selector to jump to its group. In the top-tab layout, tap **Show all proxy groups** to jump to any selector.

## Settings · General

### Outbound management / Selector management {#outbound-management-selector-management}

- **Outbound management**: import, add, and edit the outbounds of every group in one place.
- **Selector management**: create and edit **Selector** (manual) and **URLTest** (automatic) groups. Long-press and drag a card to change the order of these groups in the **Global selector**.

When adding members, choose **Application group** to add each outbound individually or **Group Selector** to add only the group's selector.

To update membership automatically, enable **Dynamic members**, enter a **Node name regex**, and choose specific groups or **All groups** under **Matching groups**. Members refresh when subscriptions change.

URLTest options:

| Option | Notes |
| --- | --- |
| **Selection method** | **Lowest latency** or **Failover** (first available server in order) |
| **Maximum acceptable delay** | With failover, prefer servers under this limit; empty or 0 means no limit |
| **Test URL** / **Test interval** | Empty uses the defaults (interval 3m) |
| **Tolerance (ms)** | Only switch when the latency difference exceeds this; default 50ms |
| **Idle timeout** | Pause testing when idle; default 30m |

You can also choose whether existing connections are closed when the selected outbound changes.

::: details Core implementation
Selector and URLTest map to sing-box's `selector` and `urltest` outbounds. URLTest sends a request to the **Test URL** every **Test interval** and only switches when a faster server beats the current one by more than the **Tolerance**, to avoid flapping; after the **Idle timeout** without traffic it pauses testing to save battery. **Failover** and **Maximum acceptable delay** are extensions provided by the bundled core.
:::

### Endpoint management {#endpoint-management}

| Endpoint type | Use |
| --- | --- |
| **WireGuard** | Layer-3 WireGuard tunnel |
| **Tailscale** | Join this device to a Tailscale network |
| **OpenVPN Client** | Connect with an OpenVPN client configuration |
| **OpenConnect** | Connect to AnyConnect-compatible VPN servers |
| **MASQUE Client** | IP proxying over HTTP (CONNECT-IP) |

Long-press and drag an endpoint card to move it. You can’t reorder endpoints while searching or importing.

Import sing-box endpoint JSON or WireGuard, OpenVPN, and OpenConnect configuration files. The app rejects unsafe directives and references to external files.

Import WireGuard links (`wg://` or `wireguard://`) under **Endpoint management**. For single-peer configurations that support link sharing, choose **Copy URL** or **Generate QR code** from the endpoint menu. Both the link and the QR code contain your private key.

### DNS management {#dns-management}

- **DNS servers**: UDP / TCP, TLS, HTTPS, HTTP/3, QUIC, local resolver, DHCP, Hosts, mDNS, Resolved, group, and DNS provided by Tailscale / OpenVPN / OpenConnect endpoints.
- **Default DNS server**: handles ordinary DNS queries.
- **Outbound domain resolver**: resolves proxy server and endpoint domains before connecting.
- **DNS rules**: match by domain, query type, response content, and more, with actions **Route**, **Reject**, **Predefined response**, **Evaluate**, and **Respond**.
- **FakeIP** and **Persist FakeIP mappings**; cache options include LRU cache capacity, **Optimistic DNS cache**, **Persist DNS cache**, and more.

To reorder **DNS servers** or **Predefined hosts**, long-press and drag an entry, then tap **Save**.

::: details Core implementation
DNS rules are matched in order, and the first match decides what happens, via the `action` field of sing-box DNS rules: **Route** sends the query to a given server, **Reject** refuses it, and **Predefined response** answers with the records you entered. Queries that match no rule go to the **Default DNS server**.

The proxy servers' own domains are resolved by the **Outbound domain resolver** (`route.default_domain_resolver`), so connecting to a proxy never depends on DNS through that same proxy.
:::

### Routing management {#routing-management}

- **Routing rules** support **Route to outbound**, **Reject connection**, and **Resolve domain**. If no rule routes or rejects a connection, the default outbound handles it.
- When editing a routing or DNS rule, long-press and drag a condition to move it within the same **Logical group**.
- To route a domain by its IP address, add a **Resolve domain** rule before your IP rules. You can specify a DNS server and **Address preference**. Turn on **Route only** to use the result solely for rule matching.
- With the bundled core, routing rules can match traffic by **Android package names** or **Process name**.
- In **Route settings**, choose the **Default network strategy** and **Fallback network types**. VPN Service detects the outbound interface automatically.
- Rule sets come from the `.srs` / `.json` files in **Resource management**.

### Protocol sniffing {#protocol-sniffing}

HTTP, TLS, and QUIC sniffing can identify destination domains. Protocol-based routing also supports DNS, BitTorrent, DTLS, NTP, RDP, SSH, STUN, WireGuard, and Tailscale Disco. **Sniff timeout** defaults to 300 ms.

::: details Core implementation
Recent sing-box versions no longer configure sniffing on inbounds; they use the `sniff` route rule action instead. The app places it at the very top of `route.rules`, and the sniffed domain and protocol are then available to later rules' `domain`, `protocol`, and similar conditions.
:::

### Resource management {#resource-management}

In addition to what's described in [Common features](./common#resources), AsteriskBOX can:

- Search the sing-geoip and sing-geosite catalogs and add rule sets in bulk.
- Add custom `.srs` or `.json` rule sets and `.hosts` files from a URL or a local file.
- Tap a downloaded `.srs` rule set to open **Preview**.
- Edit **JSON rule set** and **Hosts** files with the built-in editors.

Enable **Core-managed rule-set updates** to refresh downloaded remote `.srs` and `.json` rule sets periodically while the proxy runs. Reapply the configuration after changing this setting or the interval during a session.

### Connection test

Set the test URL, timeout, and concurrency. You can start timing after the TCP / TLS handshake.

## Settings · Tools

- **Configuration preview**: view the full sing-box configuration generated by the app, for checking or troubleshooting.
- **Network quality test**: measures upload / download capacity, responsiveness (RPM), and idle latency through the selected outbound using the Apple networkQuality protocol.

## Settings · Advanced

- **Plugins**: manage protocol plugins; see below.
- **Override script**: modify the generated configuration further with JavaScript. Debugging shows the output JSON, console output, and warnings, and can copy a report. See [sing-box configuration](./core-singbox) for the script API, tag names, and examples.
- **Broadcast control**, IPv6 and **IPv6 preferred**.

## Protocol plugins {#plugins}

Check installation status under **Settings → Advanced settings → Plugins**. Tap a missing plugin to open its download page.

| Plugin | Purpose |
| --- | --- |
| Mieru | Supports `mierus://` and `mieru://` links. Choose **Share → Copy full Mieru URL** on an outbound to get a `mieru://` link |
| ShadowQUIC | Supports `sq://` links |
| Juicity | Supports `juicity://` links |
| Sudoku | Supports Mihomo Sudoku v1 and v2 and imports `sudoku://` links |
| VLESS (Xray) (optional) | Adds XHTTP, XDRIVE, mKCP, VLESS Encryption, and route suffixes to VLESS outbounds |
| Hysteria2 (optional) | Replaces the built-in implementation; port hopping is not supported |
| NaiveProxy (optional) | Replaces the built-in implementation; QUIC is not supported |

For Sudoku v2, enter the **Server public key (v2)**. Leave it blank for v1. If **Padding rate (0–1)** is nonzero in v1, use **Copy JSON** to share the outbound.

VLESS uses the built-in core by default. For Xray-specific features, the app automatically switches to the VLESS (Xray) plugin (v26.12.31 or later). To specify a route, append a colon and four hexadecimal digits to the **UUID**, for example `:1a2b`.

To use XDRIVE, configure VLESS Encryption and turn off REALITY and sing-box's **Multiplex** option. Share links omit XDRIVE storage settings and secrets, so enter them manually after import.

- For S3, enter the full bucket URL in **Storage endpoint**.
- For MySQL, PostgreSQL, or Redis, set **Storage service** to `db` and enter the database address in **Storage endpoint**.

To use the Hysteria2 or NaiveProxy plugin, enable it under **Protocol implementations**.

::: warning
- The app recognizes the Sudoku and VLESS (Xray) plugins published by AsteriskBOX, plus supported plugins from husi, SagerNet, Exclave, Matsuri, and klzgrad.
- If a required plugin is missing or outdated, install or update it before starting the service.
:::

::: details Implementation notes
Plugin outbounds are compiled **after** the override script and before the core check into a loopback SOCKS outbound, and the plugin process makes the real connection. The configuration preview, script debugging, and validation therefore all see what actually runs. Supported plugins can handle multiple outbounds in one process. In VPN mode the plugins protect their own sockets so traffic does not loop back; in ROOT mode they dial through a direct mapping inbound.

For XDRIVE, the plugin maps `transport.service`, `transport.endpoint`, and `transport.secrets` to Xray’s `xdriveSettings`. These values take precedence over the corresponding fields in `transport.extra`. Use `transport.extra.s3.prefix` to set the S3 object key prefix.
:::
