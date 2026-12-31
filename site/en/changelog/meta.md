---
title: AsteriskMETA changelog
description: Notable changes in every stable AsteriskMETA release.
---

# AsteriskMETA changelog

This page summarizes the user-facing changes in every stable AsteriskMETA release. For the full commit lists and APKs, see [AsteriskMETA Releases](https://github.com/Asterisk4Magisk/AsteriskMETA/releases).

Dates are GitHub Releases publication dates (UTC).

## 1.3.9 · 2026-12-31 {#v1-3-9}

- **New**: Long-press and drag entries to reorder lists such as **Nameserver** and **Fake IP filter**. See [General](../guide/meta#general).
- **Fixed**: Dragging a rule in the override editor no longer moves it into another section. See [Rule overrides](../guide/meta#rule-override).
- **Fixed**: The Meow edition now finds shared GeoData files during profile validation.
- **Fixed**: The app now counts direct and proxied connections correctly.
- **Fixed**: Repeated updates to the same resource no longer pick up the result of an earlier update. See [Resource management](../guide/common#resources).
- **Core**: Updated AndroidLibClashLite to v1.19.36-android.4.

## 1.3.7 · 2026-12-30 {#v1-3-7}

- **New**: Link apps to proxy groups. When you tap the notification, the selection panel jumps to the group linked to the app you just used. See [Locate a group by app](../guide/meta#app-proxy-groups).
- **New**: With the built-in Mihomo core, open **Connections → Tailscale** to check device status, test latency, and switch exit nodes. See [Home](../guide/meta#home).
- **New**: In VPN Service mode, turn on **Allow apps to bypass VPN** to let apps explicitly use another network. See [VPN Service](../guide/run-modes#vpn-service-no-root).
- **New**: You can expand or collapse the navigation sidebar on wide screens.
- **Improved**: Profile imports now load **Proxy Providers** and **Rule Providers**. Retries skip previously downloaded resources. See [Adding a profile](../guide/meta#adding-a-profile).
- **Improved**: The Home card now shows service status and live speeds together. Its header is the default service switch unless you’ve already chosen a location. See [Home](../guide/meta#home).
- **Improved**: In ROOT modes, **Enable deep sleep** is now **Enable sleep support**. This experimental option also reduces background activity during light Doze. See [Shared root settings](../guide/run-modes#shared-root-settings).
- **Improved**: Reduced duplicate Logcat messages and redacted sensitive details in diagnostics.
- **Fixed**: The app’s own traffic now goes through the VPN in VPN Service mode.
- **Fixed**: You can switch back to VPN Service after losing root access.
- **Core**: Updated AndroidLibClashLite to v1.19.36-android.3, Mihomo to v1.19.36, and Meow to v0.34.1.

## 1.3.6 · 2026-12-25 {#v1-3-6}

- **New**: Tap the traffic or VPN service notification to test latency and switch servers. You can also set **Quick settings tile long press** to **Switch proxy**. See [Notifications and the Quick Settings tile](../guide/common#notifications-and-the-quick-settings-tile).
- **New**: Long-press a nested policy group to jump to it. See [Proxies](../guide/meta#proxies).
- **New**: Turn off **Persist FakeIP mappings** in **DNS settings** to let the core assign fresh virtual addresses after a restart. See [Settings](../guide/meta#settings).
- **New**: The Meow edition supports DNS over QUIC and HTTP/3, plus WireGuard, MASQUE, and TrustTunnel outbounds. See [About the Meow edition](../guide/core-mihomo#about-the-meow-edition).
- **New**: ROOT modes support ICMP interception to answer `ping` requests locally. On Android 13 and later, the experimental deep sleep option pauses the idle core during deep sleep. See [Shared root settings](../guide/run-modes#shared-root-settings).
- **New**: On IPv4-only networks, TPROXY, TUN2SOCKS, and BPF2SOCKS can now reach IPv6 addresses through the proxy.
- **Improved**: **Scan Chinese apps** produces fewer false positives, skips ChatGPT, and preserves whitelist selections for apps outside the scan. See [Per-app proxy](../guide/common#per-app-proxy).
- **Improved**: Reduced resource use when forwarding UDP traffic and viewing DNS query history.
- **Fixed**: Home refreshes its statistics as soon as the app reconnects to a running core. Rapid server selections now take effect in the order you tapped them. See [Home](../guide/meta#home).
- **Fixed**: Home now shows the default rule target in Rule mode and the direct connection status in Direct mode.
- **Fixed**: App package names appear again in Meow connection details.
- **Fixed**: ROOT modes now recover from network changes that could leave the proxy offline. Traffic notifications return after a reboot or app update.
- **Fixed**: Syncing the ROOT boot script no longer changes the local proxy port unexpectedly. Resource downloads recheck the proxy port before retrying.
- **Fixed**: In ROOT modes, per-app DNS handling resumes after a failed or canceled configuration reload. See [Enhancement module](../guide/run-modes#enhance).
- **Core**: Updated AndroidLibClashLite to v1.19.35-android.10 and Meow to v0.33.3.

## 1.3.5 · 2026-12-14 {#v1-3-5}

- **Improved**: The Meow edition now defaults to the same `memconservative` geodata loader as Mihomo. Updates keep your existing selection. See [Settings](../guide/meta#settings).
- **Improved**: Startup messages explain missing permissions and ROOT service conflicts. Error reports mask sensitive details such as passwords and private keys. See [General troubleshooting steps](../guide/faq#general-troubleshooting-steps).
- **Fixed**: Charts and connection details stay visible until the monitoring page or details panel finishes closing. See [Home](../guide/meta#home).
- **Fixed**: ROOT modes now recognize interface names with special characters and address aliases such as `wlan0:1` when collecting local addresses. See [Shared root settings](../guide/run-modes#shared-root-settings).
- **Core**: Updated Meow to v0.31.2.

## 1.3.4 · 2026-12-13 {#v1-3-4}

- **Improved**: The Mihomo edition defaults to the lower-memory `memconservative` geodata loader. App updates keep your existing selection. See [Settings](../guide/meta#settings).
- **Improved**: Reduced memory use for service logs and grouped ROOT DNS updates when the network changes in quick succession.
- **Fixed**: Corrected missing update times for **Proxy Providers** and **Rule Providers**. See [Proxies](../guide/meta#proxies).
- **Fixed**: Resolved a hang while broadcasting ROOT service status that could prevent some devices from suspending.
- **Core**: Updated Mihomo to v1.19.35 and Meow to v0.31.1.

## 1.3.3 · 2026-12-07 {#v1-3-3}

- **New**: Tap **Stop service** in the traffic notification to stop the proxy. See [Notifications and the Quick Settings tile](../guide/common#notifications-and-the-quick-settings-tile).
- **Fixed**: UDP bridging now preserves source ports for direct traffic, retires stale sessions, and handles large replies correctly.
- **Fixed**: Stopping a ROOT service cleans up the app’s traffic control rules while preserving rules installed by other software.
- **Core**: Updated AndroidLibClashLite to v1.19.34-android.13.

## 1.3.2 · 2026-12-03 {#v1-3-2}

- **New**: Import override scripts from local `.js` files or URLs. Update URL scripts individually or all at once. See [Override scripts](../guide/meta#override-scripts).
- **New**: Move the service switch between the navigation bar and the Home card in **Personalization**. See [Home](../guide/meta#home).
- **New**: Turn on **Bypass private addresses** in VPN Service to let Android handle traffic to private addresses, such as devices on your local network. See [VPN Service](../guide/run-modes#vpn-service-no-root).
- **Improved**: Close individual connections from the floating monitor. See [Home monitoring](../guide/meta#home).
- **Improved**: Optimized UDP bridge forwarding and reduced the overhead of looking up which app owns a connection.
- **Fixed**: The generated Mihomo DNS configuration now uses the configured **Nameserver** list. See [DNS merge rules](../guide/core-mihomo#dns).
- **Core**: Updated AndroidLibClashLite to v1.19.34-android.11.

## 1.3.1 · 2026-11-27 {#v1-3-1}

- **New**: Set **Custom request headers (JSON)** for subscription downloads. An existing HWID is carried over as the `x-hwid` header. See [Adding a profile](../guide/meta#adding-a-profile).
- **Improved**: Scroll horizontally to view long lines when editing request headers.
- **Improved**: Mihomo and Meow handle DNS monitoring records more efficiently.
- **Fixed**: In VPN Service with HevTUN enabled, TUN2SOCKS, and BPF2SOCKS, DNS hijacking rules match the dedicated bridge inbound by name, so DNS queries from other SOCKS inbounds are unaffected. See [DNS merge rules](../guide/core-mihomo#dns).
- **Fixed**: Meow's internal bridge now uses separate credentials.
- **Core**: Updated AndroidLibClashLite to v1.19.34-android.10.

## 1.3.0 · 2026-11-26 {#v1-3-0}

- **New**: In **Connections**, view connections by app and see recent DNS queries. **Rules** shows routing rules and how often they matched.
- **New**: Open a floating monitor to keep an eye on connection stats while using other apps. See [Home monitoring](../guide/meta#home).
- **New**: Home shows the current proxy's latency. In **Network**, you can see a policy group's **Entry IP** and **Exit IP**.
- **New**: Preview rule sets and rule override results in full screen. See [Proxies](../guide/meta#proxies) and [Rule overrides](../guide/meta#rule-override).
- **New**: With bundled Mihomo or Meow, routing rules can match the app process in every run mode supported by that core. See [Rule overrides](../guide/meta#rule-override).
- **Improved**: Updated the app icon and improved layouts for tablets and foldables.
- **Improved**: Appearance options are now under **Settings → Personalization**. Added a **Compact** navigation bar.
- **Improved**: The Quick Settings tile updates when you start or stop the proxy. On Android 10 and later, it also shows the current proxy while the service is running.
- **Improved**: Home shows separate counts for proxied and direct connections. The traffic view drops the five-minute trend chart.
- **Improved**: Screenshots and screen recording are enabled by default.
- **Fixed**: Manual delay tests use the **Test URL** from **Connection test**. Tests also work correctly with duplicate proxy names and nested groups. See [Proxies](../guide/meta#proxies).
- **Fixed**: Meow failed to identify the app that opened an HTTP proxy connection in VPN Service mode.
- **Fixed**: Improved reliability when starting and stopping HevTUN and BPF2SOCKS.
- **Fixed**: Large Mihomo YAML profiles can be imported. If system Private DNS conflicts with **Application list enhancement**, the app prompts you to turn off Private DNS.
- **Core**: Updated Mihomo to v1.19.34 and Meow to v0.30.0.

## 1.2.27 · 2026-11-11 {#v1-2-27}

- **New**: rule overrides. On the profile editing page, add prepended rules and rules before the fallback, change the fallback policy, or modify and block the subscription's own rules one by one — no script needed. See [AsteriskMETA · Rule overrides](../guide/meta#rule-override).
- **New**: synced URL profiles can be edited with **Edit profile file**; the next subscription update replaces the edits.
- **New**: a new **Other** entry in settings holds geodata, **Find process mode**, and, in ROOT modes, external control (fixed controller port, secret, listening on all interfaces, CORS, and external UI override). See [AsteriskMETA · Settings](../guide/meta#settings).
- **New**: the sniffer gains an **Override sniffer** switch; turned off, the profile's own `sniffer` block is kept.
- **Improved**: a subscription update or saved change to the current profile, and a successful resource update, are applied to the running service automatically (an in-place reload in VPN Service mode, a service restart in ROOT modes); tapping "Apply now" is no longer needed.
- **Improved**: override script debugging shows the **Final YAML** the core actually receives.
- **Fixed**: restarting the service no longer swaps the controller port for a random one.
- **Fixed**: automatic resource updates in the background check the proxy state first and download through the proxy while it is running.
- **Fixed**: notifications no longer linger after a resource update finishes or is cancelled.
- **Improved**: multi-line text fields scroll horizontally instead of wrapping; compact proxy cards use at most two title lines; a new Quick Settings tile icon; refined UI text.

## 1.2.26 · 2026-11-05 {#v1-2-26}

- **New**: on Android 17 the app requests the local network permission at startup, so LAN servers and hotspot sharing keep working. See [Getting started](../guide/getting-started#first-connection).
- **New**: with the top-tab layout and many groups, tap **Show all proxy groups** to jump to a group from a sheet.
- **Fixed**: DNS hijacking rules did not load in the Meow edition in TUN2SOCKS / BPF2SOCKS modes (managed rules now use `IN-TYPE,SOCKS5`).
- **Improved**: icon accents on the enhancement toggle and settings search results.
- **Core**: Meow updated to v0.29.0.

## 1.2.25 · 2026-11-03 {#v1-2-25}

- **New**: the network activity card on Home is drawn as a dot waveform; switch to **Two lines** with **Network activity chart** in the appearance settings.
- **Improved**: the resource monitor has separate CPU and memory cards; details add averages, uptime, today's traffic, and active connections.
- **New**: in ROOT mode, if the device is already on a network matching **Stop when Wi-Fi connects** at boot, start on boot keeps the proxy stopped.
- **Improved**: the Quick Settings tile follows the running state in real time.
- **Fixed**: with a custom core in ROOT mode, subscriptions no longer fail to sync because the built-in core rejects protocols or fields it does not know. See [Common features · Custom core](../guide/common#custom-core).
- **Fixed**: a conflict when ROOT boot configuration was written while the proxy was starting or stopping.

## 1.2.24 · 2026-11-01 {#v1-2-24}

- **New**: Meow core support, shipped as `-meow` APKs. See [AsteriskMETA · Core editions](../guide/meta#core-editions).
- **New**: the Proxies page supports the **Expandable list** layout and multiple columns with a column setting; provider usage follows the profile order.
- **Improved**: the VPN Service runs in its own process, and the resource monitor measures that process.
- **Improved**: traffic statistics pause while the screen is off; the status bar speed icon shows the combined speed.
- **Fixed**: the ROOT service keeps running after you leave the page; asteriskd updated to v2.2.7 and bpf2socks to v1.2.2.

## 1.2.23 · 2026-10-28 {#v1-2-23}

- **New**: VPN Service mode can start on boot and supports Android's always-on VPN.
- **New**: optionally interrupt existing connections when switching proxies.
- **Improved**: the "Changes not applied yet" banner moved to the Profiles page and is simpler to clear.
- **Fixed**: profiles can be imported when provider prefetch fails; relaxed DNS hijacking checks for raw configs.

## 1.2.22 · 2026-10-25 {#v1-2-22}

- **New**: automatic switching supports **Switch back**, returning to the original proxy once it recovers.
- **New**: real-time download speed in the status bar.
- **Improved**: ROOT rules apply much faster; the core gets up to 15 seconds to become ready at startup.
- **Fixed**: pending profile changes apply after leaving the page, with hot reload in VPN mode; manual syncs of unscheduled profiles are saved.
- **Fixed**: the system IPv6 guard only applies to networks the app can access.

## 1.2.21 · 2026-10-21 {#v1-2-21}

- **Improved**: the interface consistently says "proxy".
- **Core**: AndroidLibClashLite updated to v1.19.33.

## 1.2.20 · 2026-10-20 {#v1-2-20}

- **New**: automatic switching to available proxies, with expected latency; groups proven healthy by live traffic are shown. See [AsteriskMETA · Automatic switching](../guide/meta#auto-switch).
- **New**: auto-hide navigation bar setting.
- **Fixed**: a consistent Fake IP pool default; IPv6 ranges are rejected.

## 1.2.19 · 2026-10-18 {#v1-2-19}

- **New**: a **Privacy** section in settings, with screenshot protection and hiding the launcher icon.
- **New**: connection test settings and the **Unified delay** toggle.
- **Fixed**: relaxed readiness probes for core and helper ports.

## 1.2.18 · 2026-10-15 {#v1-2-18}

- **New**: user data backup and restore.
- **New**: URL profiles can be named automatically from the subscription title.
- **Fixed**: profiles without proxies or providers are allowed; bpf2socks relay, hotspot, and idle wake-up issues.

## 1.2.17 · 2026-10-13 {#v1-2-17}

- **Fixed**: managed DNS rules are unified and must cover both TCP and UDP; DNS and netd issues in the enhancement module.
- **Improved**: simpler profile cards; improved module installation dialog.

## 1.2.16 · 2026-10-13 {#v1-2-16}

- **New**: option to hide the app from recent tasks.
- **New**: app list and DNS enhancements (requires the enhancement module).
- **Fixed**: DNS hijacking is scoped to proxy inbounds; statistics notification sessions are isolated and handle startup failures.

## 1.2.14 · 2026-10-09 {#v1-2-14}

- **New**: locate the selected proxy on the Proxies page; egress address probing in network monitoring is dual-stack (IPv4 / IPv6) and shows the Cloudflare data center.
- **Fixed**: network monitoring bypasses the local proxy when the service is stopped; private address ranges bypassed in ROOT modes.

## 1.2.13 · 2026-10-05 {#v1-2-13}

- **Improved**: unified page search with animated search bars; the service button sits beside the floating navigation bar.
- **Improved**: read-only previews share the same copy actions.
- **Fixed**: all-app mode is enforced when Fake IP is on in ROOT mode; subscription updates use the local proxy first and fall back to a direct connection.
- **Core**: Mihomo updated to v1.19.32.

## 1.2.12 · 2026-09-29 {#v1-2-12}

- **New**: HWID support for subscriptions.
- **Fixed**: policy chain order, with provider sources shown separately.
- **Improved**: consistent spacing for page tops and section titles.

## 1.2.11 · 2026-09-27 {#v1-2-11}

- **New**: lightweight automatic pause and resume.
- **New**: lock / unlock service control on Android 13 and later.
- **Fixed**: stale delays no longer mask failed tests; YAML formatting no longer accumulates blank lines; the UI updates immediately after changing the language.

## 1.2.10 · 2026-09-24 {#v1-2-10}

- **Improved**: "Enable local DNS" is renamed "Enable DNS hijacking"; page transitions keep rounded corners and dimmed backgrounds.
- **Fixed**: asteriskd honors the configured runtime paths.
- **Other**: custom resource files are removed from resource management; only the fixed Mihomo resources remain.

## 1.2.9 · 2026-09-18 {#v1-2-9}

- **New**: automatic resource updates.
- **New**: broadcast commands for subscription and resource updates.
- **New**: "Scan Chinese apps" in the per-app proxy menu.
- **New**: ROOT startup failure diagnostics.
- **Fixed**: provider caches are isolated for ROOT mode.
- **Improved**: latency colors, colorful settings icons, and refreshed accent colors.
- **Core**: Mihomo updated to v1.19.31.

## 1.2.8 · 2026-09-13 {#v1-2-8}

- **New**: the connection monitor keeps disconnected connections for the session.
- **New**: floating format buttons in the YAML and JavaScript editors.
- **Improved**: refreshed top bars, floating navigation, and card styles; editors expand while the keyboard is visible.

## 1.2.7 · 2026-09-05 {#v1-2-7}

- **New**: traffic statistics in ROOT modes.
- **Fixed**: cleanup after the VPN permission is revoked.

## 1.2.6 · 2026-08-30 {#v1-2-6}

- **Fixed**: service control no longer depends on `awk`.

## 1.2.5 · 2026-08-30 {#v1-2-5}

- **Fixed**: IKE and NAT-T traffic is bypassed so Wi-Fi Calling keeps working.
- **Fixed**: IPv6 DNS hijacking in bpf2socks; the in-app standby Mihomo runtime is released before starting a ROOT mode.

## 1.2.4 · 2026-08-26 {#v1-2-4}

- **Fixed**: IPv6 DNS paths enabled across ROOT modes.

## 1.2.3 · 2026-08-23 {#v1-2-3}

- **Improved**: service logs are cleaned up on launch; smoother page transitions.

## 1.2.2 · 2026-08-18 {#v1-2-2}

- **Fixed**: Clash API hot updates work in ROOT mode; restarts wait for the supervisor socket to be released.

## 1.2.1 · 2026-08-17 {#v1-2-1}

- **Improved**: the ROOT runtime is managed by asteriskd, making boot configuration and service startup more reliable.
- **Fixed**: ROOT runtime probes no longer run in VPN mode; custom core replacement is restored.

## 1.1.7 · 2026-08-07 {#v1-1-7}

- **Fixed**: compatibility with HevTUN 2.17; local address bypass rule order.

## 1.1.6 · 2026-08-06 {#v1-1-6}

- **Improved**: runtime and provider data are preloaded on cold start; faster profile builds.
- **Fixed**: delay results are kept for provider servers that only appear in groups.

## 1.1.5 · 2026-08-03 {#v1-1-5}

- **New**: detailed provider subscription usage on Home.
- **New**: resource file updates are queued.
- **Fixed**: delay tests for provider servers; usage loading no longer stalls on large profiles.

## 1.1.45141919810 · 2026-08-01 {#v1-1-45141919810}

- **New**: Rule Providers management with unified previews.
- **Fixed**: compatibility with HyperOS / Qualcomm mangle hooks; event-driven IPv6 leak prevention.

## 1.1.3 · 2026-07-28 {#v1-1-3}

- **New**: provider usage in the profile list.
- **Fixed**: core logs keep their original timestamps.

## 1.1.2 · 2026-07-20 {#v1-1-2}

- **New**: bulk subscription updates can be cancelled.

## 1.1.1 · 2026-07-18 {#v1-1-1}

- **Improved**: unified profile validation and sync.
- **Fixed**: lower CPU usage from repeated config rebuilds; more consistent proxy state.

## 1.1.0 · 2026-07-16 {#v1-1-0}

- **Fixed**: IPv6 connected UDP and downlink backpressure; stale proxy mode switching on Home; follow-system mode uses the current system language and theme.

## 1.0.7 · 2026-07-11 {#v1-0-7}

- **Fixed**: several IPv6 and UDP issues in BPF2SOCKS mode; Android's IPv6 tc offload is disabled for ROOT hotspot modes.
- **Fixed**: list changes are no longer lost after rapid saves.

## 1.0.6 · 2026-07-05 {#v1-0-6}

- **New**: broadcast control for the proxy service.
- **New**: full sniffer settings.
- **New**: update action for individual resource files.
- **Fixed**: automatic proxy groups allow manual selection; selections for uninstalled apps are pruned on refresh.

## 1.0.5 · 2026-07-02 {#v1-0-5}

- **New**: BPF2SOCKS (ROOT) run mode.
- **New**: proxy traffic statistics notification.
- **Fixed**: automatic proxy groups stay visible.

## 1.0.4 · 2026-06-27 {#v1-0-4}

- **New**: Proxy Providers management.
- **New**: optional Hev TUN for the VPN Service.
- **New**: clipboard import / export for app lists.
- **Fixed**: the Age secret key is passed when loading providers.

## 1.0.3 · 2026-06-23 {#v1-0-3}

- **New**: eBPF matcher and direct CIDR resources.
- **Fixed**: ROOT modes respect the local DNS setting; boot startup uses a dedicated config.

## 1.0.2 · 2026-06-15 {#v1-0-2}

- **New**: Geodata mode and loader options.
- **New**: Age secret keys for URL profiles.
- **New**: proxy list display options.

## 1.0.1 · 2026-06-14 {#v1-0-1}

- **New**: option to disable system IPv6 to prevent WebRTC leaks.
- **Improved**: manual HTTP subscription URLs are allowed with a warning.
- **Fixed**: custom resource file names are validated.

## 1.0.0 · 2026-06-09 {#v1-0-0}

The first stable release of AsteriskMETA, with run modes including VPN Service and TUN (ROOT).
