---
title: AsteriskNG
description: AsteriskNG (Xray) guide — servers and subscriptions, strategy groups and proxy chains, routing rules, DNS, Mux, and Fragment.
---

# AsteriskNG

AsteriskNG is a client built on the **Xray** core and centered on a server list: every server can be edited and shared individually, then combined through subscription groups, strategy groups, proxy chains, and routing rules.

The bottom navigation has four tabs: **Proxy**, **Routing**, **Apps** (per-app proxy, see [Common features](./common#per-app-proxy)), and **Settings**.

## Subscription groups {#subscription-groups}

Subscriptions are managed in **Settings → General → Group management**. A group can be:

- a **subscription group**: has a subscription URL, and the app fetches servers from it periodically;
- a **manual proxy server group**: no URL, used to hold servers you add yourself.

| Field | Notes |
| --- | --- |
| **Group name** | If left empty, named automatically after the first sync |
| **Subscription URL** | May be empty for manual groups. A warning is shown for plain-HTTP URLs |
| **Auto update interval (hours)** | At least 0.25 hours |
| **User-Agent** | v2rayNG, Clash Meta, or custom; some providers return different formats depending on it |
| **Custom request headers (JSON)** | Set the HTTP headers your subscription provider requires. The app sends a device ID (`x-hwid`) by default |
| **Mihomo Age secret key** | Decrypts subscriptions encrypted with Age |
| **Update via proxy** | Requests the subscription URL through the local proxy — useful when the URL itself is blocked |
| **Alias regex filter** | Skip servers with matching names when the subscription updates |
| **Pre-proxy** / **Exit proxy** | Set an optional hop before or after the group's servers |

With both set, traffic through a regular server in the group goes through the pre-proxy, the selected server, and then the exit proxy. If the service is running, restart it to apply changes to the group's proxy settings.

When importing a Mihomo YAML subscription, the app filters servers according to the rules in `proxy-providers`, then applies renaming rules and supported overrides.

The **Share subscription group** menu on a group card can show a **Subscription QR code**, **Copy subscription link**, copy server links, or **Export links to file**. The subscription link and QR code contain only the subscription URL. After a batch copy or export, the app shows how many links it generated and how many servers it skipped.

Tap **Update subscriptions** in the overflow menu of the **Proxy** page to update all subscription groups. With multiple groups, enable **Enable "All" group** in settings to show a combined group at the top of the server list.

## Server list

The **Proxy** page lists the servers of the current group. Tap a server to select it, then tap **Start proxy**; tap again while running to **Stop proxy**.

The page's overflow menu offers:

- **Handshake latency test**: measures handshake latency to the server without going through the full proxy path.
- **Real connection test**: sends a real request through the server — a better indicator of whether it actually works.
- **Layout** (single / double / multiple columns) and **Sort** (default / latency / name).
- **Search servers**, **Copy all server URLs**.
- **Delete duplicate proxy servers**, **Delete invalid proxy servers**, **Delete all proxy servers**.
- **Restart service**: apply manual server edits to the running service right away. When a subscription update changes the server in use (including any server a selected chain or strategy group resolves to), or a resource update succeeds, the running service restarts automatically to apply it.

Use the buttons / menu on a server card to edit, share, or delete it. Sharing options are **Share URL**, **QR code**, and **Full JSON**.

## Home screen widget {#launcher-widget}

Add the AsteriskNG widget from your Android home screen’s widget picker. Tap it to start or stop the proxy. On startup, it uses the server and run mode selected in the app. If an operation fails, tap the exclamation mark on the widget to see the error.

## Adding servers {#adding-servers}

Tap the add button and choose **Scan QR code**, **Import from clipboard**, **Import from file**, or **Manual input** for one of these types:

| Type | Notes |
| --- | --- |
| VLESS / VMess / Trojan / Shadowsocks | Common proxy protocols with RAW, XHTTP, WebSocket, gRPC, HTTPUpgrade, mKCP transports and TLS / REALITY |
| Socks / HTTP | Upstream SOCKS5 / HTTP proxies |
| Hysteria2 | Bandwidth settings, port hopping, and Salamander or Gecko obfuscation |
| WireGuard | Enter keys, local addresses, MTU, and other settings, or import a `wg://` or `wireguard://` link or a configuration file with a single `[Peer]` section |
| MASQUE | IP proxying over HTTP, with optional WARP settings |
| Custom | Paste Xray JSON (a full config or outbounds only); optionally **Override inbound and DNS settings** to use AsteriskNG's inbound and DNS instead. See [Xray configuration · Custom servers](./core-xray#custom) for the rewrite rules |
| Strategy group | See below |
| Chain proxy | See below |

The editor validates each field. If some items fail full validation, you can **Return to edit** or **Continue saving** (the configuration may not work).

For Hysteria2, choose `gecko` under **Obfuscation** to set the packet size range. After filling in **Hop ports**, set **Port hop interval** to `10s` to switch ports every 10 seconds, or `5s-24s` to pick a random interval between 5 and 24 seconds for each hop.

VLESS servers can use XDRIVE transport. XDRIVE requires VLESS Encryption, and the app enables Mux.Cool automatically. Share links omit XDRIVE storage settings and secrets, so enter them manually after import.

### Strategy groups {#strategy-groups}

A strategy group picks an outbound automatically from a set of servers:

- **Strategy group type**: **Least ping**, **Least Load**, **Random**, **Round robin**, **Failover (node order)**.
- **Subscription group**: where the servers come from — one group or **All groups**.
- **Remarks regex filter**: filter servers by name with a regular expression, e.g. `Hong Kong|HK`.

With **Failover (node order)**, the group prefers servers earlier in the list. When a health check marks a server unavailable, the group moves to the next available server in order. If every server fails its check, the group tries the first server again.

::: details Core implementation
Strategy groups use Xray balancers to select outbounds. For details on how probing and failover are configured, see [Xray configuration · How servers become outbounds](./core-xray#outbounds).
:::

### Proxy chains

A proxy chain sends traffic through several servers in order (**Proxy chain members**, at least two), for example *relay server → exit server*. The list shows the number of hops.

::: details Core implementation
Each member becomes an outbound, and each later hop's `streamSettings.sockopt.dialerProxy` points to the previous hop, so the later hop's connection is made through the previous one.
:::

## Routing rules {#routing-rules}

The **Routing** page manages Xray routing rules, deciding whether each connection goes to **Proxy**, **Direct**, or **Block**.

The **Domain rules** field starts empty when you create a rule. Each rule can combine these conditions:

| Condition | Examples |
| --- | --- |
| **Domain rules** | `domain:example.com`, `geosite:cn` |
| **IP rules** | `1.1.1.1`, `10.0.0.0/8`, `geoip:cn` |
| **Port** | `443`, `1000-2000` |
| **Network type** | Choose **Any network**, **TCP**, **UDP**, or **TCP + UDP** |
| **Protocol type** | e.g. `http`, `tls`, `bittorrent` (requires sniffing) |
| **Process rules** | Match the app process that opened the connection |

When editing a rule, use the menu next to **Outbound proxy tag** to choose **Proxy**, **Direct**, **Block**, a server, or a strategy group. If you know the tag, you can enter it directly, for example `direct`.

- The menu in the top-right of the title bar sets the **Default outbound proxy tag** (used when no rule matches); the current value is shown under the title.
- **Domain policy** at the top of the list selects the **Domain strategy**.
- Rules are matched top to bottom in list order. Drag to reorder, and toggle individual rules on or off.

Use **Import from clipboard** / **Export to clipboard** to move rules in bulk; when importing, choose to merge or replace.

::: tip geosite / geoip
`geosite:` and `geoip:` rules rely on resource files. Switch between Loyalsoldier, V2Fly, Chocolate4U, RunetFreedom, and other sources in **Settings → General → Resource management**.
:::

To see how rules are written into the Xray config and which domain forms are supported, read [Xray configuration · Writing routing rules](./core-xray#routing-rules).

## Core settings

### DNS settings {#dns-settings}

| Setting | Notes |
| --- | --- |
| **Enable DNS hijacking** | Let the core handle DNS requests |
| **FakeDNS** and **FakeDNS pool** | Assigns virtual IPs to domains for faster connections and domain-based routing |
| **Direct DNS** and **Direct DNS domains** | Which domains are resolved by the direct DNS |
| **Use direct DNS to resolve proxy servers** | Resolve the proxy servers' own domains with direct DNS |
| **Proxy DNS** | DNS servers queried through the proxy |
| **DNS parallel queries** | Query multiple DNS servers at once |
| **DNS serve stale** | Return expired cached answers while refreshing them in the background |
| **Validate region** | Check the region of direct DNS answers against the direct routing rules. Use proxy DNS if the answer falls outside the expected region |
| **DNS hosts** | Static entries, format: `domain:address1,address2` |
| **Resolve proxy server domains** | Write proxy server IPs into DNS hosts |

::: details Region validation
Configure both direct and proxy DNS. For example, add `geosite:cn` to **Direct DNS domains** and enable a direct routing rule that matches `geoip:cn`. If the direct DNS answer falls outside that region, the app queries proxy DNS.
:::

### Connection probing {#connection-probing}

Use **Core settings → Connection probing** to set the URL and concurrency for manual **Real connection test** runs. Automatic strategy group probes use the same URL. In **Connection observatory**, set the probe interval for **Least ping** and the interval, HTTP method, sample count, and timeout for **Least Load**.

::: details Probe intervals
If the running configuration uses **Least Load**, all groups that need probes share its settings. Otherwise, when **Failover (node order)** has multiple servers, groups are probed every 10 seconds. When only **Least ping** needs probes, it uses its own configured interval.
:::

### Sniffing, Mux, and Fragment

Find **Mux** and **Fragment** under **Core settings → Transport settings**.

- **Sniffing**: detects HTTP / TLS target domains to assist routing; with **routeOnly** on, sniffed domains are used for routing only and do not rewrite the destination.
- **Mux**: connection multiplexing. Can lower latency but may cause stalls — use with care. Set **TCP concurrency**, **XUDP concurrency**, and **QUIC handling** (multiplex / native / reject) separately.
- **Fragment**: splits early TCP traffic; enable only when needed. Set **Fragment mode**, **Fragment length**, and **Fragment interval**.

::: details Core implementation
- **FakeDNS** maps to Xray's `fakeDns` pool: DNS queries get a virtual IP from the pool, which the core maps back to the domain when connecting, so routing can match by domain.
- **Sniffing** maps to the inbound's `sniffing`; with `routeOnly` set to `true`, sniffed results are used for routing only and do not replace the destination.
- **Mux** is written to the server outbound's `mux` field: `concurrency`, `xudpConcurrency`, `xudpProxyUDP443`.
- **Fragment** adds a `freedom` outbound tagged `fragment`, and servers dial through it via `sockopt.dialerProxy`.
:::

### Logs

**Log level** controls how verbose the core log is. With **Record access logs** on, see where each connection went under **Settings → Logs → Access logs**.

## Advanced settings

- **IPv6**: enable IPv6 support; **IPv6 preferred** makes connections prefer IPv6 addresses.
- **Broadcast control**: lets other apps control the service via broadcasts; see [Automation & control](./automation#broadcast).
