---
title: AsteriskNG
description: AsteriskNG (Xray) guide — servers and subscriptions, strategy groups and proxy chains, routing rules, DNS, multiplexing, and Fragment.
---

# AsteriskNG

AsteriskNG uses **Xray**. Manage servers on the **Proxy** page, set rules under **Routing**, and configure [per-app proxy](./common#per-app-proxy) under **Apps**.

## Subscription groups {#subscription-groups}

Create or edit groups under **Settings → General → Group management**. Enter a subscription URL to sync servers periodically, or leave it blank for a manual group.

| Field | Notes |
| --- | --- |
| **Group name** | If left empty, named automatically after the first sync |
| **Auto update interval (hours)** | At least 0.25 hours |
| **User-Agent** | v2rayNG, Clash Meta, or custom; some providers return different formats depending on it |
| **Custom request headers (JSON)** | Set the HTTP headers your subscription provider requires. The app sends a device ID (`x-hwid`) by default |
| **Mihomo Age secret key** | Decrypts subscriptions encrypted with Age |
| **Update via proxy** | Use the local proxy if the subscription URL is unreachable directly |
| **Alias regex filter** | Skip servers with matching names when the subscription updates |
| **Pre-proxy** / **Exit proxy** | Add a hop before or after the selected server, or both. Restart the service to apply changes |

When importing a Mihomo YAML subscription, the app filters servers according to the rules in `proxy-providers`, then applies renaming rules and supported overrides.

Open **Share subscription group** on a group card to share the subscription URL via **Subscription QR code** or **Copy subscription link**. To share server links in bulk, copy them or choose **Export links to file**.

Tap **Update subscriptions** in the **Proxy** page’s overflow menu to refresh all subscriptions. Turn on **Enable "All" group** to see servers from all groups together.

## Server list {#server-list}

Select a server on the **Proxy** page and tap **Start proxy**. Tap the protocol label or latency on a server card to run a **Real connection test** for that server.

The page's overflow menu offers:

- **Handshake latency test**: measures handshake latency to the server without going through the full proxy path.
- **Real connection test** sends a request through the server to check whether the proxy works.
- **Layout** (single / double / multiple columns) and **Sort** (default / latency / name). With the default sort order, long-press and drag a server card to move it.
- **Search servers**, **Copy all server URLs**.
- **Delete duplicate proxy servers**, **Delete invalid proxy servers**, **Delete all proxy servers**.
- After editing a server, tap **Restart service** to apply changes. The service restarts automatically when a subscription update affects the active server or a resource update succeeds.

Use the buttons / menu on a server card to edit, share, or delete it. Sharing options are **Share URL**, **QR code**, and **Full JSON**.

## Home screen widget {#launcher-widget}

Add the AsteriskNG widget to your home screen. Tap it to start or stop the proxy. If an action fails, tap the exclamation mark to see the error.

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
| Strategy group / Chain proxy | Select a server automatically or route traffic through multiple servers in sequence |

If a share link requests that TLS verification be skipped, AsteriskNG pins the certificate fingerprint during import or subscription updates. It uses the fingerprint in the link or retrieves one from the server if omitted. If the fingerprint is invalid or unavailable, AsteriskNG skips that server.

If validation fails, choose **Return to edit**. The configuration may not work if you choose **Continue saving**.

For Hysteria2, choose `gecko` under **Obfuscation** to set the packet size range. After entering **Hop ports**, set **Port hop interval** to a fixed duration such as `10s` or a random range such as `5s-24s`.

For VLESS and VMess, set **User ID** to a UUID with or without hyphens, or a string of up to 30 bytes. To specify a route, append a colon and four hexadecimal digits to the ID, for example `:1a2b`.

VLESS servers can use XDRIVE transport. XDRIVE requires VLESS Encryption and always uses [multiplexing](#transport). Share links omit XDRIVE storage settings and secrets, so enter them manually after import.

- For S3, enter the full bucket URL in **Storage endpoint**.
- For MySQL, PostgreSQL, or Redis, set **Storage service** to `db` and enter the database address in **Storage endpoint**.

### Strategy groups {#strategy-groups}

A strategy group picks an outbound automatically from a set of servers:

- **Strategy group type**: **Least ping**, **Least Load**, **Random**, **Round robin**, **Failover (node order)**.
- **Subscription group**: where the servers come from — one group or **All groups**.
- **Remarks regex filter**: filter servers by name with a regular expression, e.g. `Hong Kong|HK`.

**Failover (node order)** uses the first available server in the list. If all checks fail, it retries the first server.

::: details Core implementation
Strategy groups use Xray balancers to select outbounds. For details on how probing and failover are configured, see [Xray configuration · How servers become outbounds](./core-xray#outbounds).
:::

### Proxy chains

Add at least two **Proxy chain members** in the order traffic should follow, for example *relay server → exit server*.

::: details Core implementation
Each member becomes an outbound, and each later hop's `streamSettings.sockopt.dialerProxy` points to the previous hop, so the later hop's connection is made through the previous one.
:::

## Routing rules {#routing-rules}

When adding a rule on the **Routing** page, you can combine the following conditions.

| Condition | Examples |
| --- | --- |
| **Domain rules** | `domain:example.com`, `geosite:cn` |
| **IP rules** | `1.1.1.1`, `10.0.0.0/8`, `geoip:cn` |
| **Port** | `443`, `1000-2000` |
| **Network type** | Choose **Any network**, **TCP**, **UDP**, or **TCP + UDP** |
| **Protocol type** | e.g. `http`, `tls`, `bittorrent` (requires sniffing) |
| **Process rules** | Match the app process that opened the connection |

When editing a rule, use the menu next to **Outbound proxy tag** to choose **Proxy**, **Direct**, **Block**, a server, or a strategy group. If you know the tag, you can enter it directly, for example `direct`.

- Set the **Default outbound proxy tag** in the top-right menu for connections that match no rule.
- **Domain policy** at the top of the list selects the **Domain strategy**.
- Rules are matched top to bottom in list order. Drag to reorder, and toggle individual rules on or off.

Use **Import from clipboard** / **Export to clipboard** to move rules in bulk; when importing, choose to merge or replace.

`geosite:` and `geoip:` rules require [resource files](./common#resources). For syntax, see [Xray configuration · Writing routing rules](./core-xray#routing-rules).

## General {#core-settings}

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

In the **Direct DNS** and **Proxy DNS** lists, long-press and drag a server address to reorder the list.

::: details Region validation
Configure both direct and proxy DNS. For example, add `geosite:cn` to **Direct DNS domains** and enable a direct routing rule that matches `geoip:cn`. If the direct DNS answer falls outside that region, the app queries proxy DNS.
:::

### Connection probing {#connection-probing}

Use **Settings → General → Connection probing** to set the URL and concurrency for manual **Real connection test** runs. Automatic strategy group probes use the same URL. In **Connection observatory**, set the probe interval for **Least ping** and the interval, HTTP method, sample count, and timeout for **Least Load**.

::: details Probe intervals
If the running configuration uses **Least Load**, all groups that need probes share its settings. Otherwise, when **Failover (node order)** has multiple servers, groups are probed every 10 seconds. When only **Least ping** needs probes, it uses its own configured interval.
:::

### Sniffing, multiplexing, and Fragment {#transport}

Find **Multiplexing** and **Fragment** under **Settings → General → Transport settings**.

- **Sniffing** detects destination domains in traffic such as HTTP and TLS. Enable **routeOnly** to use the results solely for routing.
- **Multiplexing** applies to VLESS and VMess. Turn on **Enable multiplexing** to adjust the following options.
  - **TCP concurrency** limits the number of streams per connection to 1–32767. Set it to 0 to disable TCP multiplexing.
  - Set **XUDP concurrency** to 0 to share the TCP connection pool or to 1–32767 for a separate UDP pool.
  - For **QUIC handling**, choose **Multiplex**, **Native**, or **Reject**.
- **Fragment** splits packets at the start of a TCP connection. Set **Fragment mode**, **Fragment length**, and **Fragment interval**.

::: details Core implementation
- **FakeDNS** maps to Xray's `fakeDns` pool: DNS queries get a virtual IP from the pool, which the core maps back to the domain when connecting, so routing can match by domain.
- **Sniffing** maps to the inbound's `sniffing`; with `routeOnly` set to `true`, sniffed results are used for routing only and do not replace the destination.
- **Multiplexing** uses `settings.multiplex` on VLESS and VMess outbounds. **TCP concurrency**, **XUDP concurrency**, and **QUIC handling** map to `maxInnerConns`, `xudpMaxInnerConns`, and `xudpProxyUDP443` respectively.
- XDRIVE raises concurrency limits below 128 to 128 and rejects UDP traffic to port 443 when **Native** is selected.
- **Fragment** splits packets via `streamSettings.finalmask.tcp` on the `fragment` outbound.
:::

### Logs

**Log level** controls how verbose the core log is. With **Record access logs** on, see where each connection went under **Settings → Logs → Access logs**.

## Advanced settings

- Enable **IPv6** and select **IPv6 preferred** to prioritize IPv6 addresses.
- **Broadcast control**: lets other apps control the service via broadcasts; see [Automation & control](./automation#broadcast).
