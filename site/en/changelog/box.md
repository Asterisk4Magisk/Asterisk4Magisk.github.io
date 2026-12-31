---
title: AsteriskBOX changelog
description: Notable changes in every stable AsteriskBOX release.
---

# AsteriskBOX changelog

This page summarizes the user-facing changes in every stable AsteriskBOX release. For the full commit lists and APKs, see [AsteriskBOX Releases](https://github.com/Asterisk4Magisk/AsteriskBOX/releases).

Dates are GitHub Releases publication dates (UTC).

## 1.2.9 · 2026-12-31 {#v1-2-9}

- **New**: XDRIVE now supports MySQL, PostgreSQL, and Redis. **Storage endpoint** replaces **Remote folder**. Reconfigure existing XDRIVE outbounds after upgrading. See [Protocol plugins](../guide/box#plugins).
- **New**: AsteriskBOX preserves route suffixes when importing VLESS links. Outbounds with a route suffix automatically use the VLESS (Xray) plugin. Install v26.12.31 or later.
- **New**: Long-press and drag to reorder endpoints, DNS servers, and entries in **Predefined hosts**. See [Endpoint management](../guide/box#endpoint-management) and [DNS management](../guide/box#dns-management).
- **New**: You can reorder conditions within the same **Logical group** in routing and DNS rules. See [Routing management](../guide/box#routing-management).
- **Improved**: The **Global selector** now lists custom Selector and URLTest groups in the order you set in [Selector management](../guide/box#outbound-management-selector-management).

## 1.2.8 · 2026-12-30 {#v1-2-8}

- **New**: With the built-in core and a Tailscale endpoint configured, open **Connections → Tailscale** to check device status, test latency, and switch exit nodes. See [Home](../guide/box#home).
- **New**: You can now import, edit, and share Mihomo Sudoku v1 and v2 outbounds. See [Protocol plugins](../guide/box#plugins).
- **New**: In VPN Service mode, turn on **Allow apps to bypass VPN** to let apps explicitly use another network. See [VPN Service](../guide/run-modes#vpn-service-no-root).
- **New**: You can expand or collapse the navigation sidebar on wide screens.
- **Improved**: The Home card now shows service status and live speeds together. Its header is the default service switch unless you’ve already chosen a location. See [Home](../guide/box#home).
- **Improved**: When you start the service, AsteriskBOX prompts you to install or update any missing or outdated plugins.
- **Improved**: In ROOT modes, **Enable deep sleep** is now **Enable sleep support**. This experimental option also reduces background activity during light Doze. See [Shared root settings](../guide/run-modes#shared-root-settings).
- **Improved**: Reduced duplicate Logcat messages and redacted sensitive details in diagnostics.
- **Fixed**: The app’s own traffic now goes through the VPN in VPN Service mode.
- **Fixed**: You can switch back to VPN Service after losing root access.
- **Core**: Updated AndroidLibBoxLite to v1.15.0-beta.7-reF1nd.

## 1.2.7 · 2026-12-25 {#v1-2-7}

- **New**: Tap the traffic or VPN service notification to test latency and switch servers. You can also set **Quick settings tile long press** to **Switch proxy**. See [Notifications and the Quick Settings tile](../guide/common#notifications-and-the-quick-settings-tile).
- **New**: Add a **Group Selector** as a single member of another selector. Long-press a nested selector to jump to its group. See [Selector management](../guide/box#outbound-management-selector-management).
- **New**: The **Resolve domain** action looks up IP addresses before routing continues with the next rule. See [Routing management](../guide/box#routing-management).
- **New**: Detect WireGuard and Tailscale Disco traffic and search by protocol in **Connections**. See [Protocol sniffing](../guide/box#protocol-sniffing).
- **New**: The outbound editor offers **TCP segmentation**, **Out-of-order TCP segments**, and **TLS record fragmentation** under **TLS fragmentation**. See [Outbounds](../guide/box#outbounds).
- **New**: ROOT modes support ICMP interception to answer `ping` requests locally. On Android 13 and later, the experimental deep sleep option pauses the idle core during deep sleep. See [Shared root settings](../guide/run-modes#shared-root-settings).
- **New**: On IPv4-only networks, TPROXY, TUN2SOCKS, and BPF2SOCKS can now reach IPv6 addresses through the proxy.
- **Improved**: Tap the latency on an outbound card to test it.
- **Improved**: The editor checks VLESS Encryption, REALITY, and multiplexing settings for compatibility with XDRIVE. See [Protocol plugins](../guide/box#plugins).
- **Improved**: **Scan Chinese apps** produces fewer false positives, skips ChatGPT, and preserves whitelist selections for apps outside the scan. See [Per-app proxy](../guide/common#per-app-proxy).
- **Fixed**: VLESS imports respect explicit TLS settings even when the link contains a leftover REALITY public key. Shared links preserve WebSocket early data settings.
- **Fixed**: In Rule mode, Home shows the default outbound and its latency. Traffic and connection counts refresh as soon as the app reconnects to the running core. See [Home](../guide/box#home).
- **Fixed**: ROOT modes now recover from network changes that could leave the proxy offline. Traffic notifications return after a reboot or app update.
- **Fixed**: Syncing the ROOT boot script no longer changes the local proxy port unexpectedly. Resource downloads recheck the proxy port before retrying.
- **Fixed**: In ROOT modes, per-app DNS handling resumes after a failed or canceled configuration reload. See [Enhancement module](../guide/run-modes#enhance).
- **Core**: Updated AndroidLibBoxLite to v1.15.0-beta.6-reF1nd.

## 1.2.6 · 2026-12-14 {#v1-2-6}

- **New**: Export share links for Hysteria2 Realm outbounds and import the shorter `hy2+realm://` form. See [Outbounds](../guide/box#outbounds).
- **New**: Import and copy full `mieru://` links. See [Protocol plugins](../guide/box#plugins).
- **New**: Share single-peer WireGuard endpoints by link or QR code. See [Endpoint management](../guide/box#endpoint-management).
- **Improved**: Mihomo subscription imports apply server filters, renaming rules, and supported overrides. See [Adding a group](../guide/box#adding-a-group).
- **Improved**: The outbound editor keeps settings and request headers separate for each transport.
- **Improved**: You can view and copy error details when the proxy fails to start or changes to an outbound group fail to apply. Reports mask sensitive details such as passwords and private keys. See [General troubleshooting steps](../guide/faq#general-troubleshooting-steps).
- **Fixed**: Imported VLESS Vision UDP443 outbounds use the built-in core unless another setting requires the VLESS (Xray) plugin. See [Protocol plugins](../guide/box#plugins).
- **Fixed**: Charts and connection details stay visible until the monitoring page or details panel finishes closing. See [Home](../guide/box#home).
- **Fixed**: ROOT modes now recognize interface names with special characters and address aliases such as `wlan0:1` when collecting local addresses. See [Shared root settings](../guide/run-modes#shared-root-settings).

## 1.2.5 · 2026-12-13 {#v1-2-5}

- **Improved**: Reduced memory use for traffic notifications and service logs. See [Notifications and the Quick Settings tile](../guide/common#notifications-and-the-quick-settings-tile).
- **Improved**: Grouped DNS updates in ROOT modes to reduce redundant work when the network changes in quick succession.
- **Fixed**: The traffic notification calculates speeds from fresh samples when a configuration reload resets the traffic counters.
- **Fixed**: Resolved a hang while broadcasting ROOT service status that could prevent some devices from suspending.
- **Core**: Updated AndroidLibBoxLite to v1.15.0-beta.1-reF1nd.

## 1.2.4 · 2026-12-07 {#v1-2-4}

- **New**: Tap **Stop service** in the traffic notification to stop the proxy. See [Notifications and the Quick Settings tile](../guide/common#notifications-and-the-quick-settings-tile).
- **New**: Custom resource cards show how many times each file is referenced. See [Resource management](../guide/box#resource-management).
- **Improved**: Supported plugins can handle multiple outbounds in one process. See [Protocol plugins](../guide/box#plugins).
- **Fixed**: Standard VLESS outbounds use the built-in sing-box core, while outbounds with Xray-specific features use the VLESS (Xray) plugin automatically. See [Protocol plugins](../guide/box#plugins).
- **Fixed**: AsteriskBOX is excluded from the DNS rule app picker. See [DNS management](../guide/box#dns-management).
- **Fixed**: UDP bridging now preserves source ports for direct traffic, retires stale sessions, and handles large replies correctly.
- **Fixed**: Stopping a ROOT service cleans up the app’s traffic control rules while preserving rules installed by other software.
- **Core**: Updated AndroidLibBoxLite to v1.15.0-alpha.17-reF1nd.

## 1.2.3 · 2026-12-03 {#v1-2-3}

- **New**: Move the service switch between the navigation bar and the Home card in **Personalization**. See [Home](../guide/box#home).
- **New**: Turn on **Bypass private addresses** in VPN Service to let Android handle traffic to private addresses, such as devices on your local network. See [VPN Service](../guide/run-modes#vpn-service-no-root).
- **Improved**: Optimized UDP bridge forwarding and reduced the overhead of looking up which app owns a connection.
- **Core**: Updated AndroidLibBoxLite to v1.15.0-alpha.16-reF1nd.

## 1.2.2 · 2026-11-29 {#v1-2-2}

- **New**: Set an **Exit proxy** for a group and exclude outbounds by name using a regex when subscriptions update. See [Adding a group](../guide/box#adding-a-group).
- **New**: Let sing-box refresh remote rule sets periodically while the proxy service is running. See [Resource management](../guide/box#resource-management).
- **New**: Choose the **HTTP version** and control version fallback when editing HTTP outbounds. See [Outbounds](../guide/box#outbounds).
- **Improved**: Close individual connections from the floating monitor. See [Home monitoring](../guide/box#home).
- **Fixed**: Imports handle `none` as a packet encoding value, and importing or sharing VLESS links preserves an explicit choice to disable packet encoding. See [Outbounds](../guide/box#outbounds).
- **Fixed**: AsteriskBOX is now excluded from the list of apps you can select for routing rules.
- **Core**: Updated AndroidLibBoxLite to v1.15.0-alpha.15-reF1nd.

## 1.2.1 · 2026-11-27 {#v1-2-1}

- **New**: The VLESS (Xray) plugin supports XDRIVE transport. See [Protocol plugins](../guide/box#plugins).
- **New**: Set **Custom request headers (JSON)** for subscription downloads. An existing HWID is carried over as the `x-hwid` header. See [Adding a group](../guide/box#adding-a-group).
- **Improved**: Scroll horizontally to view long lines when editing request headers.
- **Core**: Updated AndroidLibBoxLite to v1.15.0-alpha.14-reF1nd.

## 1.2.0 · 2026-11-26 {#v1-2-0}

- **New**: Added Sudoku and VLESS (Xray) plugins. The VLESS plugin adds XHTTP, mKCP, and VLESS Encryption. See [Protocol plugins](../guide/box#plugins).
- **New**: Custom selectors can automatically include nodes whose names match a rule, limited to the groups you choose. See [Selector management](../guide/box#outbound-management-selector-management).
- **New**: In **Connections**, view connections by app and see recent DNS queries.
- **New**: Open a floating monitor to keep an eye on connection stats while using other apps. See [Home monitoring](../guide/box#home).
- **New**: Home shows the current outbound's latency. In **Network**, you can see a proxy group's **Entry IP** and **Exit IP**.
- **New**: Preview `.srs` rule sets and drag to reorder custom resources. See [Resource management](../guide/box#resource-management).
- **New**: With the bundled core, routing rules can match the app's package name or process in every run mode. See [Routing management](../guide/box#routing-management).
- **Improved**: Updated the app icon and improved layouts for tablets and foldables.
- **Improved**: Appearance options are now under **Settings → Personalization**. Added a **Compact** navigation bar.
- **Improved**: The Quick Settings tile updates when you start or stop the proxy. On Android 10 and later, it also shows the current outbound while the service is running.
- **Improved**: Home shows separate counts for proxied and direct connections. The traffic view drops the five-minute trend chart.
- **Improved**: Screenshots and screen recording are enabled by default. You can run several individual server delay tests at once.
- **Fixed**: Improved reliability when starting and stopping HevTUN and BPF2SOCKS.
- **Fixed**: In ROOT modes, transparent proxying now skips traffic from AsteriskBOX itself.
- **Fixed**: Large Mihomo YAML subscriptions can be imported. If system Private DNS conflicts with **Application list enhancement**, the app prompts you to turn off Private DNS.
- **Core**: Updated AndroidLibBoxLite to v1.15.0-alpha.13-reF1nd-android.7.

## 1.1.27 · 2026-11-11 {#v1-1-27}

- **Improved**: a subscription update that changes the outbounds, or a successful resource update, is applied to the running service automatically (an in-place reload in VPN Service mode, a service restart in ROOT modes); manual edits to groups or outbounds still go through the **Changes not applied** prompt. See [AsteriskBOX · Groups and outbounds](../guide/box#groups-and-outbounds).
- **Fixed**: restarting the service no longer swaps the control port for a random one.
- **Fixed**: automatic resource updates in the background check the proxy state first and download through the proxy while it is running.
- **Fixed**: notifications no longer linger after a resource update finishes or is cancelled.
- **Improved**: multi-line text fields scroll horizontally instead of wrapping; compact proxy and outbound cards use at most two title lines; a new Quick Settings tile icon; refined UI text.

## 1.1.26 · 2026-11-05 {#v1-1-26}

- **New**: protocol plugins. With the plugin APKs installed you can use Mieru, ShadowQUIC, and Juicity outbounds, or switch Hysteria2 / NaiveProxy to their plugin implementations. See [AsteriskBOX · Protocol plugins](../guide/box#plugins).
- **New**: on Android 17 the app requests the local network permission at startup.
- **New**: with the top-tab layout and many selectors, tap **Show all proxy groups** to jump to a selector from a sheet.
- **Fixed**: Mieru share links use the official `mierus://` format, and plugin outbound configuration generation is corrected.

## 1.1.25 · 2026-11-03 {#v1-1-25}

- **New**: share and export outbound groups — subscription QR code, copy subscription link, copy every outbound link in the group, or export links to a file. See [AsteriskBOX · Adding a group](../guide/box#adding-a-group).
- **New**: the network activity card on Home is drawn as a dot waveform with an optional two-line style; the resource monitor has separate CPU and memory cards.
- **New**: in ROOT mode, if the device is already on a network matching **Stop when Wi-Fi connects** at boot, start on boot keeps the proxy stopped.
- **Improved**: the Quick Settings tile follows the running state in real time.
- **Fixed**: with a custom core in ROOT mode, import, save, and start are no longer rejected by the built-in core's checks.
- **Fixed**: a crash caused by the default Mihomo provider fetcher.

## 1.1.24 · 2026-11-01 {#v1-1-24}

- **New**: the Proxies page supports the **Expandable list** layout.
- **Improved**: the VPN Service runs in its own process; runtime data refresh and traffic statistics pause in the background and while the screen is off.
- **Improved**: new Hysteria2 outbounds disable Chrome QUIC parroting by default.
- **Fixed**: the ROOT service keeps running after you leave the page; asteriskd updated to v2.2.7 and bpf2socks to v1.2.2.

## 1.1.23 · 2026-10-28 {#v1-1-23}

- **New**: VPN Service mode can start on boot and supports Android's always-on VPN.
- **New**: Hysteria2 Realm URIs; improved subscription imports.
- **Fixed**: selector regex filters match server names only; REALITY compatibility with Xray 26.9.8 and later is restored.
- **Improved**: a clearer "Changes not applied" banner that is simpler to clear.

## 1.1.22 · 2026-10-25 {#v1-1-22}

- **New**: ordered **failover** in URLTest groups.
- **New**: add subscription groups by scanning a QR code; create a group from a local config file; fetch the subscription as soon as a group is saved; retry failed syncs.
- **New**: group cards show sync time and expiry; a warning when outbound changes need a service restart.
- **New**: real-time download speed in the status bar.
- **Improved**: ROOT rules apply much faster; group config changes coordinate with service control and hot-reload in VPN mode.
- **Fixed**: the system IPv6 guard only applies to networks the app can access.
- **Core**: sing-box updated to v1.15.0-alpha.13-reF1nd.

## 1.1.21 · 2026-10-21 {#v1-1-21}

- **Fixed**: AAAA queries are routed to FakeIP.
- **Core**: AndroidLibBoxLite updated to v1.15.0-alpha.11-reF1nd-android.3, with local DNS as the default.

## 1.1.20 · 2026-10-20 {#v1-1-20}

- **New**: pick installed apps for `package_name` conditions in routing rules.
- **New**: dedicated IPv4 FakeIP settings, applied to all apps in ROOT mode.
- **New**: auto-hide navigation bar setting.
- **Fixed**: FakeIP mappings are only persisted when FakeIP is active.

## 1.1.19 · 2026-10-18 {#v1-1-19}

- **New**: a **Privacy** section in settings: hide from recent tasks, screenshot protection, and hide the launcher icon.
- **New**: global connection test settings; the delay test button shows live progress.
- **Fixed**: relaxed readiness probes for core and helper ports.

## 1.1.18 · 2026-10-15 {#v1-1-18}

- **Fixed**: DNS events and restart recovery in the enhancement module; bpf2socks relay, hotspot, and idle wake-up issues.

## 1.1.17 · 2026-10-13 {#v1-1-17}

- **Fixed**: DNS and netd issues in the enhancement module.
- **Improved**: simpler outbound group cards; improved module installation dialog.

## 1.1.16 · 2026-10-13 {#v1-1-16}

- **New**: app list and DNS enhancements (requires the enhancement module).
- **Fixed**: unused fields are cleared when switching DNS and routing rule types; statistics notification sessions are isolated and handle startup failures.

## 1.1.14 · 2026-10-09 {#v1-1-14}

- **New**: a toggle to bypass private addresses in eBPF mode.
- **New**: dual-stack public egress probing, including through the proxy; locate the current server on the Proxies page; the navigation bar hides while scrolling.
- **Fixed**: network monitoring bypasses the local proxy when the service is stopped; private address ranges bypassed in ROOT modes.
- **Core**: sing-box updated to v1.15.0-alpha.11-reF1nd.

## 1.1.13 · 2026-10-06 {#v1-1-13}

- **New**: config validation warnings in override script debugging; copy from the config preview.
- **Improved**: unified page search with animated search bars; the service button sits beside the floating navigation bar.
- **Fixed**: override scripts are skipped when validating settings; subscription updates use the local proxy first and fall back to a direct connection.
- **Core**: sing-box updated to v1.15.0-alpha.10-reF1nd.

## 1.1.12 · 2026-09-29 {#v1-1-12}

- **New**: bulk copy and delete in the outbound management menu.
- **Fixed**: outbound IDs are kept across subscription updates; duplicate outbound imports are allowed; policy chain display order; Rule mode uses `route.final`.
- **Core**: sing-box updated to v1.15.0-alpha.9-reF1nd.

## 1.1.11 · 2026-09-27 {#v1-1-11}

- **New**: override scripts and configuration preview. See [sing-box configuration](../guide/core-singbox).
- **New**: group-level pre-proxy (detour).
- **New**: editable hosts files for DNS servers; `dns_server_address` and `dns_search_domain` in routing and DNS rules.
- **New**: lightweight automatic pause and resume; lock / unlock service control on Android 13 and later.
- **Fixed**: longer ROOT connection retries; the UI updates immediately after changing the language.

## 1.1.10 · 2026-09-24 {#v1-1-10}

- **Fixed**: no false DNS reference warnings when restoring a backup; asteriskd honors the configured runtime paths.
- **Core**: sing-box updated to v1.15.0-alpha.8-reF1nd.

## 1.1.9 · 2026-09-18 {#v1-1-9}

- **New**: network quality test (Apple networkQuality).
- **New**: subscription deep links; groups are named from the subscription and show its traffic.
- **New**: automatic resource updates; broadcast commands for subscription and resource updates.
- **New**: "Scan Chinese apps" in the per-app proxy menu; a ROOT startup failure diagnostic dialog.
- **Improved**: latency colors and thresholds, settings icons, and refreshed accent colors.
- **Core**: sing-box updated to v1.15.0-alpha.6-reF1nd.

## 1.1.8 · 2026-09-13 {#v1-1-8}

- **New**: eBPF data plane and DNS mode options.
- **New**: the connection monitor keeps disconnected connections for the session.
- **Fixed**: early data is parsed from WebSocket paths.
- **Improved**: refreshed top bars, floating navigation, and card styles; outbound management is available while the service is stopped.
- **Core**: sing-box updated to v1.15.0-alpha.3-reF1nd.

## 1.1.7 · 2026-09-05 {#v1-1-7}

- **New**: complete sing-box outbound options.
- **Improved**: `auto_redirect` in TUN mode uses core-managed routing.

## 1.1.6 · 2026-08-31 {#v1-1-6}

- **New**: traffic statistics in ROOT modes.
- **Fixed**: cleanup after the VPN permission is revoked.
- **Core**: sing-box updated to v1.14.0-reF1nd.

## 1.1.5 · 2026-08-30 {#v1-1-5}

- **Fixed**: IKE and NAT-T traffic is bypassed so Wi-Fi Calling keeps working; service control no longer depends on `awk`.
- **Fixed**: IPv6 DNS hijacking in bpf2socks.
- **Core**: sing-box updated to v1.14.0-rc.4-reF1nd.

## 1.1.4 · 2026-08-26 {#v1-1-4}

- **Fixed**: IPv6 DNS paths enabled across ROOT modes.
- **Improved**: outbound credential fields are shown as plain text for easier checking.
- **Core**: sing-box updated to v1.14.0-rc.1-reF1nd.

## 1.1.3 · 2026-08-23 {#v1-1-3}

- **Improved**: service logs are cleaned up on launch; smoother page and form animations.

## 1.1.2 · 2026-08-18 {#v1-1-2}

- **Fixed**: switching the proxy mode restarts the ROOT service correctly and keeps the VPN service running; restarts wait for the supervisor socket to be released.
- **Core**: sing-box updated to v1.14.0-beta.17-reF1nd.

## 1.1.1 · 2026-08-17 {#v1-1-1}

- **Improved**: the ROOT runtime is managed by asteriskd, making boot configuration and service startup more reliable.
- **Fixed**: ROOT runtime probes no longer run in VPN mode; custom core replacement is restored.

## 1.0.10 · 2026-08-10 {#v1-0-10}

- **New**: drag reordering in custom selectors.
- **Fixed**: URLTest groups can no longer be switched manually.
- **Core**: sing-box updated to v1.14.0-beta.13-reF1nd.

## 1.0.9 · 2026-08-09 {#v1-0-9}

- **New**: logical rule groups.
- **Fixed**: VLESS and VMess UUIDs are no longer decoded as Base64; routing rules are validated.
- **Core**: sing-box updated to v1.14.0-beta.12-reF1nd.

## 1.0.8 · 2026-08-08 {#v1-0-8}

- **New**: delay tests for a single outbound.
- **Fixed**: daily traffic accounting.
- **Core**: sing-box updated to v1.14.0-beta.10-reF1nd.

## 1.0.7 · 2026-08-07 {#v1-0-7}

- **Fixed**: compatibility with HevTUN 2.17; local address bypass rule order.
- **Core**: sing-box updated to v1.14.0-beta.9-reF1nd.

## 1.0.6 · 2026-08-06 {#v1-0-6}

- **Fixed**: OpenVPN configurations with legacy ciphers can be imported.

## 1.0.5 · 2026-08-06 {#v1-0-5}

- **New**: FakeIP and DNS cache persistence options; DNS group server type.
- **New**: Hysteria2 option to disable Chrome parroting; AnyTLS client metadata.
- **New**: regex search with select all matches.
- **Improved**: VPN config import compatibility.
- **Core**: sing-box updated to v1.14.0-beta.7-reF1nd.

## 1.0.4 · 2026-08-04 {#v1-0-4}

- **Fixed**: Base64 subscriptions and common aliases; group delay tests keep running in the background.
- **Improved**: clearer descriptions for selectors, the resource catalog, and DNS / eBPF options.

## 1.0.3 · 2026-08-02 {#v1-0-3}

- **New**: outbound share links and QR codes.
- **New**: app data backup and restore.
- **New**: queued resource file updates, with automatic download after import.
- **Improved**: reorderable group list; consistent editor layouts.
- **Fixed**: `spx` in VLESS Reality share links; VPN status syncs after revocation.

## 1.0.2 · 2026-08-01 {#v1-0-2}

- **New**: eBPF (ROOT) run mode.
- **Fixed**: compatibility with HyperOS / Qualcomm mangle hooks; event-driven IPv6 leak prevention.
- **Core**: sing-box updated to v1.14.0-beta.4, with the reF1nd build for the ROOT core.

## 1.0.1 · 2026-07-30 {#v1-0-1}

- **New**: routing settings; DNS settings consolidated into **DNS management**.
- **Improved**: subscription and endpoint import support.
- **Core**: sing-box updated to v1.14.0-beta.3.

## 1.0.0 · 2026-07-28 {#v1-0-0}

The first stable release of AsteriskBOX.

- **New**: NaiveProxy outbounds; the global selector includes custom selectors.
- **Fixed**: more reliable nested group delay tests with clearer feedback; built-in outbounds are labeled in policy chains.
