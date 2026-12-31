---
title: AsteriskMETA
description: AsteriskMETA (Mihomo / Meow) guide — profiles and subscriptions, proxy groups, providers, rule overrides, override scripts, raw profiles, automatic switching, and monitoring.
---

# AsteriskMETA

AsteriskMETA uses **Mihomo** (Clash Meta) or **Meow**. Import a Clash / Mihomo YAML subscription to use its policy groups, rules, and providers. Customize the profile with rule overrides or JavaScript.

## Core editions {#core-editions}

| | Mihomo edition | Meow edition |
| --- | --- | --- |
| APK file name | Without `-meow` | With `-meow` |
| Run modes | VPN Service, TPROXY, TUN, TUN2SOCKS, BPF2SOCKS | Same, but **no TUN (ROOT)** |

Install one edition over the other to switch without losing your data. Switching from TUN (ROOT) to the Meow edition resets the mode to VPN Service and turns off start on boot.

## Home {#home}

Home shows uptime, the active profile, the current proxy, and its latency. If your provider reports usage, **Subscription** shows traffic and expiry.

- Tap the service status at the top of the Home card to start or stop the service. To move the switch, select **Navigation bar** under **Settings → Personalization → Main switch location**.
- Set **Proxy mode** to **Rule** for profile-based routing, **Global** for the proxy selected in the `GLOBAL` group, or **Direct**.
- Tap **Traffic**, **Connections**, **Resource**, or **Network** for details. In **Connections**, view connections by app, matched rules, and proxy chains. Open **Connections → Rules** for routing rules and available match counts.
- With the built-in core, filter queries under **Connections → DNS** or select a policy group under **Network → Measurement target** to see its **Entry IP** and **Exit IP**.
- If you use the built-in Mihomo core and define a Tailscale proxy under `proxies`, start the service and open **Connections → Tailscale** to check device status, test latency, or change the **Exit node**.
- Tap the floating window button at the top of **Connections** to monitor connections outside the app. Grant overlay permission on first use. Expand an active connection and tap **Close this connection** to disconnect it.

::: info Privacy of the network status page
When you open or refresh the network status page, the app sends one address lookup to each probe service. The requests contain no subscription, profile, device identifier, or account data, and results are kept in memory only.
:::

## Profiles

### Adding a profile {#adding-a-profile}

Tap **Add profile** on the **Profiles** page. Choose **URL** for a remote subscription, **File** for a local Mihomo YAML file, or **QR code** to scan a `clash://` or `clashmeta://` link.

The following options are available for **URL** profiles.

| Field | Notes |
| --- | --- |
| **Name** | If left empty, named automatically after the first sync |
| **Update interval (hours)** | Automatic update period |
| **Update via proxy** | Download the subscription through the current proxy |
| **User-Agent** | Some providers use this to determine the subscription format |
| **Custom request headers (JSON)** | Set the HTTP headers your subscription provider requires. The app sends a device ID (`x-hwid`) by default |
| **Age secret key** | Decrypts Age-encrypted subscriptions |

If the download, decryption, or validation fails, choose **Retry**, **Save anyway**, or return to the editor.

AsteriskMETA loads **Proxy Providers** and **Rule Providers** during import. If some resources fail to load, tap **Retry** or choose **Import anyway** and tap the message on the profile card to retry later.

### Managing profiles

Use the profile menu to sync, edit, or delete a profile. Tap **Preview** to see the final YAML. Choose **Update all subscriptions** in the page menu to sync all remote profiles.

- **Edit profile file** lets you edit a synced URL profile in the YAML editor. The next subscription update replaces your edits.
- **Sync providers**: updates the profile's remote `proxy-providers`.
- **Provider usage**: when a profile has providers, expand it to see each provider's usage and expiry (requires the proxy to be running).

When the active profile or resource files change, VPN Service reloads the configuration and ROOT modes restart the service.

### Rule overrides, override scripts, and raw profiles

- **Rule override**: adjust the profile's rules in a graphical editor; see [Rule overrides](#rule-override) below.
- **Override script**: transforms the profile with JavaScript before the service starts.
- **Disable all overrides** (**Raw profile**) uses the YAML settings and skips rule overrides and scripts. Review **Profile check** for missing settings.

For which fields the app manages, the script API with examples, and what a raw profile must contain, see [Mihomo configuration](./core-mihomo).

## Rule overrides {#rule-override}

On the profile editing page, tap **Rule override** and turn on **Enable rule override**.

| Section | Purpose |
| --- | --- |
| **Prepended rules** | Matched before every rule of the profile |
| **Rules before the fallback** | Inserted right before the first `MATCH` |
| **Fallback policy** | Changes the policy of the first `MATCH`; leave empty to keep the profile's. If the profile has no `MATCH`, a policy here adds one at the end |
| **Profile rule edits** | Search the subscription's own rules in **Profile rules** and **Modify** or **Block** them one by one, or **Restore** them |

- New rules can be edited as a **Form** or as **Raw text**; **Import rules** takes one rule per line and ignores blank lines and lines starting with `#`.
- In **Prepended rules** and **Rules before the fallback**, long-press and drag a rule to change the matching order within its section.
- With bundled Mihomo or Meow, use rules such as `PROCESS-NAME` to route traffic based on which app opened the connection.
- Tap **Preview** to check for missing policies or rule providers and rules that cannot match because they follow the fallback.
- Rule overrides run before the override script.

## Override scripts {#override-scripts}

Tap the add button in **Settings → Advanced settings → Override script**. Choose **New** to write a script, or import one from a local `.js` file or a URL.

Choose **Update** in a script’s menu to refresh it from its URL, or use the update button at the top to refresh all URL scripts. Choose **Replace** to load a local file.

Tap **Debug** and select a **Temporary test profile** to see the **Final YAML**, **Console** output, and a **Summary** of changes. Tap **Copy report** to copy the results.

Scripts must define a synchronous `main(config)` function. See [Mihomo configuration · Override scripts](./core-mihomo#script) for the API and examples.

## Proxies {#proxies}

On the **Proxies** page, tap a proxy in a manual selection group to switch to it. Long-press a nested policy group to jump to it.

- Tap **Test group** to measure latency for all proxies in the group. Change the test URL under **Settings → General → Connection test**.
- Use **Proxy display options** to adjust the layout, sorting, and whether to **Interrupt connections** when switching proxies. In the top-tab layout, tap **Show all proxy groups** to jump to another group.
- Open **Providers** in the top-right corner to view and refresh **Proxy Providers** or **Rule Providers**, and to preview rule sets.

::: details Core implementation
Policy groups come from the profile's `proxy-groups`. Common types: `select` (manual, switchable on this page), `url-test` (automatically picks the lowest latency), `fallback` (picks the first available in order), and `load-balance`. Automatic groups are probed by the core using the group's `url` and `interval`, and the core decides the current proxy itself, so they cannot be switched manually here.

With **Unified delay** (`unified-delay`) on, the core measures a second request on the established connection to exclude handshake time, which makes latencies across protocols more comparable.
:::

### Locate a group by app {#app-proxy-groups}

Go to **Settings → Proxy settings (current mode) → App proxy groups**. Turn on **Locate group by app**, grant **Usage access** when prompted, and link an app to a proxy group. If you use a **Raw profile**, start the service first to load the groups.

When you tap the notification, the selection panel jumps to the group linked to the app you just used. Your proxy selection stays the same. Links apply only to the current profile and Android user.

## Settings

### General

| Setting | Notes |
| --- | --- |
| **Resource management** | See [Common features · Resource management](./common#resources) |
| **DNS settings** | Turn on **Override DNS** to use the app's DNS settings. With it off, the app prefers the profile's DNS settings if they are enabled |
| **Sniffer** | Detects HTTP / TLS / QUIC target domains; set per-protocol ports, whether to override the destination, and domains / addresses to force or skip. With **Override sniffer** off, the profile's own `sniffer` block is kept |
| **Proxy app list** | See [Common features · Per-app proxy](./common#per-app-proxy) |
| **Connection test** | **Test URL** for manual tests, test timeout, test concurrency, **Unified delay** |
| **Automatic switching** | Switch to a working proxy when a check fails. See [Automatic switching](#auto-switch) |
| **Log level** | Verbosity of the core log |

Long-press and drag entries in the **Nameserver** and **Fake IP filter** lists to change their order.

In **DNS settings**, turn on **Enable DNS hijacking** and **Override DNS**, then set **Enhanced mode** to `fake-ip`. **Persist FakeIP mappings** is on by default, so each domain keeps its virtual IP address when the service restarts.

**Other** contains:

- **Geodata**: **Geodata mode** uses geodata files for GeoIP rules; `memconservative` in **Geodata loader** uses less memory but loads more slowly.
- **Process matching** contains **Find process mode**, which controls how rules look up the app behind a connection. The default is `strict`. Choose **Follow profile** to use the profile's setting.
- **External control** (ROOT modes only) lets you configure the controller port, secret, listening interfaces, and access permissions, or **Override external UI**. With **Fixed controller port** on, the service cannot start if the port is in use.

::: details Core implementation: DNS enhanced mode
Mihomo's `dns.enhanced-mode` has two values:

- `fake-ip`: domains resolve to virtual addresses from the **Fake IP range**, and the core maps them back to domains when connecting. Rules can match by domain, and resolution does not wait for the real answer. Domains in the **Fake IP filter** get real addresses — useful for LAN devices, NTP, game matchmaking, and other cases that need a real IP.
- `redir-host`: returns real answers; more compatible, but domain-based routing relies on sniffing.

With **Override DNS** off and an enabled `dns` block in the profile, the profile wins; see [Mihomo configuration · DNS merge rules](./core-mihomo#dns).
:::

### Advanced settings

**Broadcast control**, IPv6 and **IPv6 preferred**, **Override script**.

## Automatic switching {#auto-switch}

Enable this feature under **Settings → General → Automatic switching**. The core checks the current proxy in each monitored group and switches when it becomes unavailable.

| Setting | Notes |
| --- | --- |
| **Monitored policy groups** | Pick at least one **manual select group**; only directly selected proxies are monitored. Re-select after switching profiles |
| **Preferred regions** / **Custom preferred proxy name keywords** | Prefer proxies from these regions; regions are recognized from flags, region names, and abbreviations in proxy names |
| **Consecutive failures to trigger** | Default 1, range 1–10 |
| **Check interval** | Default 30 s, range 10–3600 s |
| **Expected delay** | Default 300 ms; switches to the first working proxy below this value. Set 0 to test all proxies and pick the fastest |
| **Switch back** | Switch back after the original proxy passes 3 consecutive checks |

Checks use the URL, timeout, and concurrency from **Connection test**. See **Switching history** for group status and recent switches.

::: warning
- Automatic switching requires the built-in core.
- With a raw profile, the core follows the `asterisk-auto-switch` field in the YAML; the in-app settings are saved but not applied. See [Mihomo configuration · asterisk-auto-switch](./core-mihomo#auto-switch-field) for the field format.
:::
