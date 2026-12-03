---
title: AsteriskMETA
description: AsteriskMETA (Mihomo / Meow) guide — profiles and subscriptions, proxy groups, providers, rule overrides, override scripts, raw profiles, automatic switching, and monitoring.
---

# AsteriskMETA

AsteriskMETA is a client built on the **Mihomo** (Clash Meta) or **Meow** core and centered on profiles: once you import a Clash / Mihomo YAML subscription, its proxy groups, rules, and providers take effect as-is. To adjust things, use the app's settings, rule overrides, or a JavaScript override script instead of editing the subscription itself.

The bottom navigation has four tabs: **Home**, **Proxies**, **Profiles**, and **Settings**.

## Core editions {#core-editions}

| | Mihomo edition | Meow edition |
| --- | --- | --- |
| APK file name | Without `-meow` | With `-meow` |
| Run modes | VPN Service, TPROXY, TUN, TUN2SOCKS, BPF2SOCKS | Same, but **no TUN (ROOT)** |

Both editions share a package name: install one over the other to switch; your data is kept. If you switch to the Meow edition while using TUN (ROOT), the run mode is reset to VPN Service and start on boot is turned off.

## Home {#home}

- Home shows the session uptime, current profile, and current proxy with its latency.
- The service switch is on the navigation bar by default. Under **Settings → Personalization → Main switch location**, choose **Navigation bar** or **Home card**.
- **Proxy mode**: **Rule** (route by the profile's rules), **Global** (everything through the proxy selected in the `GLOBAL` group), **Direct**. This maps to Mihomo's `mode` field and is written by the app when you switch, so the subscription does not change.
- **Subscription**: when the subscription reports usage, shows used, remaining, total, and expiry.
- Four monitor cards — tap one for details:

| Card | Shows |
| --- | --- |
| **Traffic** | Today's total, this session's total, and 7- / 30-day statistics. Traffic history is stored only in the app's private storage |
| **Connections** | Separate counts for proxied and direct connections. View active and disconnected connections by app. Open a connection to see its matched rule, proxy chain, and owning app |
| **Resource** | Separate CPU and memory cards with live values and trends; details include averages, uptime, today's traffic, and active connections |
| **Network** | Local IPv4 / IPv6, default gateway, DNS servers, plus the public egress address and Cloudflare colo location |

- Open **Connections → Rules** to see routing rules and their match counts when available.
- While the bundled core is running, open **Connections → DNS** to view and filter recent queries.
- Tap the floating window button at the top of **Connections** to view connection stats while using other apps. Grant the overlay permission on first use. To disconnect an active connection from the window, expand it and tap **Close this connection**.
- While the bundled core is running, select a policy group under **Network → Measurement target** to see its **Entry IP** and **Exit IP**.

::: info Privacy of the network status page
When you open or refresh the network status page, the app sends one address lookup to each probe service. The requests contain no subscription, profile, device identifier, or account data, and results are kept in memory only.
:::

## Profiles

### Adding a profile {#adding-a-profile}

On the **Profiles** page tap **Add profile**:

- **URL**: add a remote subscription and sync it immediately;
- **File**: import a local Mihomo YAML file;
- **QR code**: scan a `clash://` or `clashmeta://` import QR code.

Options for URL profiles:

| Field | Notes |
| --- | --- |
| **Name** | If left empty, named automatically after the first sync |
| **Update interval (hours)** | Automatic update period |
| **Update via proxy** | Download the subscription through the current proxy |
| **User-Agent** | The User-Agent sent when fetching the subscription; can be customized |
| **Custom request headers (JSON)** | Set the HTTP headers your subscription provider requires. The app sends a device ID (`x-hwid`) by default |
| **Age secret key** | Decrypts Age-encrypted subscriptions |

When saving, the app downloads, decrypts, and verifies the profile in turn. If any stage fails you can **Retry**, **Save anyway** (keep the temporarily unusable profile), or cancel and keep editing.

### Managing profiles

Each profile's menu offers **Sync**, **Preview** (the final YAML that will be used), edit, and delete. **Update all subscriptions** in the page menu updates every remote profile in turn.

- **Edit profile file** lets you edit a synced URL profile in the YAML editor. The next subscription update replaces your edits.
- **Sync providers**: updates the profile's remote `proxy-providers`.
- **Provider usage**: when a profile has providers, expand it to see each provider's usage and expiry (requires the proxy to be running).

While the service is running, a subscription update or a saved change to the current profile, and a successful resource update, are applied to the running service automatically: an in-place reload in VPN Service mode, a service restart in ROOT modes. A sync that produces the same content does not trigger an apply.

### Rule overrides, override scripts, and raw profiles

When editing a profile, you can set up a **Rule override**, pick an **Override script**, or turn on **Disable all overrides**:

- **Rule override**: adjust the profile's rules in a graphical editor; see [Rule overrides](#rule-override) below.
- **Override script**: transforms the profile with JavaScript before the service starts.
- **Disable all overrides** (**Raw profile**) uses the settings from the YAML and skips rule overrides and override scripts. Related settings are read-only and marked **From YAML**. If required settings such as ports are missing, review the **Profile check** result.

For which fields the app manages, the script API with examples, and what a raw profile must contain, see [Mihomo configuration](./core-mihomo).

## Rule overrides {#rule-override}

On the profile editing page, tap **Rule override** and turn on **Enable rule override** to adjust the subscription's rules without writing a script:

| Section | Purpose |
| --- | --- |
| **Prepended rules** | Matched before every rule of the profile |
| **Rules before the fallback** | Inserted right before the first `MATCH` |
| **Fallback policy** | Changes the policy of the first `MATCH`; leave empty to keep the profile's. If the profile has no `MATCH`, a policy here adds one at the end |
| **Profile rule edits** | Search the subscription's own rules in **Profile rules** and **Modify** or **Block** them one by one, or **Restore** them |

- New rules can be edited as a **Form** or as **Raw text**; **Import rules** takes one rule per line and ignores blank lines and lines starting with `#`.
- With bundled Mihomo or Meow, use rules such as `PROCESS-NAME` to route traffic based on which app opened the connection.
- **Preview** shows the overridden rules and final configuration in full screen. It flags missing policies or rule providers and rules placed after the fallback that can never match.
- Rule overrides run before the override script, which can still change these rules; with **Disable all overrides** on they are not applied.
- After a subscription update, edits whose original rule is gone are marked **Rule no longer exists**.

## Override scripts {#override-scripts}

Tap the add button in **Settings → Advanced settings → Override script**. Choose **New** to write a script, or import one from a local `.js` file or a URL.

For a script imported from a URL, choose **Update** in its menu. Use the update button at the top of the page to refresh all URL scripts together. A script’s menu also lets you **Replace** its contents with a local file, and the editor can **Format JavaScript**.

Tap **Debug** and choose a **Temporary test profile** to run a script and see:

- **Final YAML**: the full configuration the core receives, after the rule override, the script, and the app-managed fields;
- **Console**: anything the script prints with `console`;
- **Summary**: how the number of proxies, policy groups, and rules changed.

Use **Copy report** to share the result when troubleshooting. Scripts must define a synchronous `main(config)` function; see [Mihomo configuration · Override scripts](./core-mihomo#script) for the API and examples.

## Proxies {#proxies}

The **Proxies** page shows the profile's policy groups; tap a proxy to switch (only manually selectable groups can be switched).

- **Test group** measures the latency of every proxy in a group. Manual tests use the **Test URL** under **Settings → General → Connection test**.
- **Locate current proxy**, **Search proxies**.
- **Proxy display options**: group layout (**Expandable list** / **Top tabs**), proxy layout (auto / single / double / multiple columns), sort (default / delay / name), and **Interrupt connections** when switching. With top tabs and many groups, tap **Show all proxy groups** to list every group in a sheet and jump to one.
- Open **Providers** in the top-right corner to view and refresh **Proxy Providers** or **Rule Providers**, and to preview rule sets.

::: details Core implementation
Policy groups come from the profile's `proxy-groups`. Common types: `select` (manual, switchable on this page), `url-test` (automatically picks the lowest latency), `fallback` (picks the first available in order), and `load-balance`. Automatic groups are probed by the core using the group's `url` and `interval`, and the core decides the current proxy itself, so they cannot be switched manually here.

With **Unified delay** (`unified-delay`) on, the core measures a second request on the established connection to exclude handshake time, which makes latencies across protocols more comparable.
:::

## Settings

### General

| Setting | Notes |
| --- | --- |
| **Resource management** | See [Common features · Resource management](./common#resources) |
| **DNS settings** | Turn on **Override DNS** to use the app's DNS settings. With it off, the app prefers the profile's DNS settings if they are enabled |
| **Sniffer** | Detects HTTP / TLS / QUIC target domains; set per-protocol ports, whether to override the destination, and domains / addresses to force or skip. With **Override sniffer** off, the profile's own `sniffer` block is kept |
| **Proxy app list** | See [Common features · Per-app proxy](./common#per-app-proxy) |
| **Connection test** | **Test URL** for manual tests, test timeout, test concurrency, **Unified delay** |
| **Automatic switching** | See below |
| **Other** | See below |
| **Log level** | Verbosity of the core log |

**Other** contains:

- **Geodata**: **Geodata mode** uses geodata files for GeoIP rules; `memconservative` in **Geodata loader** uses less memory but loads more slowly.
- **Process matching** contains **Find process mode**, which controls how rules look up the app behind a connection. The default is `strict`. Choose **Follow profile** to use the profile's setting.
- **External control** (ROOT modes only): lets external panels reach the controller. Turn on **Fixed controller port** (a conflict fails the start instead of switching ports), set or **Regenerate secret**, **Listen on all interfaces**, set **Allowed origins (CORS)** and **Allow private network access**, and **Override external UI**. In VPN Service mode the core only serves the app's internal controller, so this section is hidden.

::: details Core implementation: DNS enhanced mode
Mihomo's `dns.enhanced-mode` has two values:

- `fake-ip`: domains resolve to virtual addresses from the **Fake IP range**, and the core maps them back to domains when connecting. Rules can match by domain, and resolution does not wait for the real answer. Domains in the **Fake IP filter** get real addresses — useful for LAN devices, NTP, game matchmaking, and other cases that need a real IP.
- `redir-host`: returns real answers; more compatible, but domain-based routing relies on sniffing.

With **Override DNS** off and an enabled `dns` block in the profile, the profile wins; see [Mihomo configuration · DNS merge rules](./core-mihomo#dns).
:::

### Advanced settings

**Broadcast control**, IPv6 and **IPv6 preferred**, **Override script**.

## Automatic switching {#auto-switch}

**Settings → General → Automatic switching** lets the core periodically check the current proxy of selected policy groups while the service is running, and switch to a working proxy when it fails. The app itself does not need to stay in the background.

| Setting | Notes |
| --- | --- |
| **Enable automatic switching** | Master switch |
| **Monitored policy groups** | Pick at least one **manual select group**; only directly selected proxies are monitored. Re-select after switching profiles |
| **Preferred regions** / **Custom preferred proxy name keywords** | Prefer proxies from these regions; regions are recognized from flags, region names, and abbreviations in proxy names |
| **Consecutive failures to trigger** | Default 1, range 1–10 |
| **Check interval** | Default 30 s, range 10–3600 s |
| **Expected delay** | Default 300 ms; switches to the first working proxy below this value. Set 0 to test all proxies and pick the fastest |
| **Switch back** | Switch back after the original proxy passes 3 consecutive checks |

Checks use the test URL, timeout, and concurrency from **Connection test**. No switch happens while the current proxy is healthy or if you changed the selection manually; if every candidate fails, the original selection is kept. **Switching history** shows the next check time, each group's status, and recent events.

::: warning
- Automatic switching requires the built-in core; uploaded custom cores do not support it.
- With a raw profile, the core follows the `asterisk-auto-switch` field in the YAML; the in-app settings are saved but not applied. See [Mihomo configuration · asterisk-auto-switch](./core-mihomo#auto-switch-field) for the field format.
:::
