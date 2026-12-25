---
title: Mihomo configuration (AsteriskMETA)
description: How AsteriskMETA processes Mihomo YAML — the pipeline, fields managed by the app, DNS merge rules, the override script API with examples, raw profile requirements, and the asterisk-auto-switch field.
---

# Mihomo configuration (AsteriskMETA)

AsteriskMETA starts from the Mihomo (Clash Meta) YAML you import, makes a few necessary changes before startup, and then hands it to the core. This page explains which fields are rewritten, how override scripts work, and what a raw profile must contain.

## Pipeline

```text
Subscription / file YAML
   │
   ├─ ① Rule override (if the profile has one enabled)
   │
   ├─ ② Override script main(config) (if the profile has one)
   │
   ├─ ③ App-managed fields: ports, inbounds, API, mode, DNS, sniffer, …
   │
   └─ ④ Run by the core
```

With **Disable all overrides** (raw profile) on, steps ①, ②, and ③ are skipped. See [Raw profiles](#raw) for the listener added at runtime.

::: tip Rule override first, then the script, then managed fields
The [rule override](./meta#rule-override) runs first, so the script sees the overridden rules. The override script runs **before** the app-managed fields are applied. Changes the script makes to the managed fields below are overwritten by the app; for every other field (`proxies`, `proxy-groups`, `rules`, `proxy-providers`, `rule-providers`, and so on) the script's output wins.
:::

## Fields managed by the app {#managed}

| Field | Value written by the app |
| --- | --- |
| `mixed-port` | **Local proxy port**. See "Fields the app always handles" below for the other inbound fields |
| `authentication` | **Local proxy username / password** |
| `allow-lan`, `bind-address` | LAN access is allowed when **Listen on all network interfaces** or root tethering sharing is on |
| `external-controller`, `secret`, … | The API address and secret used internally by Home, Proxies, connection monitoring, and other features. In ROOT modes, **Other → External control** can fix the port, set the secret, listen on all interfaces, and configure CORS |
| `external-ui`, `external-ui-name`, `external-ui-url` | Written when **Override external UI** is on |
| `find-process-mode` | **Find process mode**; **Follow profile** keeps the profile's value |
| `mode` | **Rule / Global / Direct** on Home, i.e. `rule` / `global` / `direct` |
| `unified-delay` | **Connection test → Unified delay** |
| `log-level` | **Log level** |
| `geodata-mode`, `geodata-loader`, `geox-url` | **Geodata mode** and **Geodata loader** under **Other**, and the resource **Update source** |
| `ipv6` | The IPv6 switch |
| `sniffer` | **Sniffer** settings; with **Override sniffer** off the profile's block is kept as written |
| `asterisk-auto-switch` | Generated from the settings while **Enable automatic switching** is on (see below); removed when it is off, so a value in the profile never applies |
| `dns`, `hosts` | See "DNS merge rules" below |

### Fields the app always handles {#forced}

After the override script runs, the app rewrites the fields below. **Disable all overrides** (raw profile) skips these rewrites.

**Fixed, with no setting:**

| Field | Actual behavior |
| --- | --- |
| `port`, `socks-port`, `redir-port` | Always `0` |
| `tproxy-port` | Always `0`. TPROXY mode does not use this field; it generates the `asterisk-tproxy` inbound in `listeners` instead (see the next table) |
| `tun` | Always `enable: false`. TUN (ROOT) mode does not use this field; it generates the `asterisk-tun` inbound in `listeners` instead (see the next table) |
| `external-controller-unix` | The app's internal controller socket in VPN Service mode; removed in other modes |
| `external-controller-pipe`, `external-controller-tls` | Always removed |
| `profile.store-selected` | Always `true` to save policy group selections |
| `ntp` | `write-to-system` is forced to `false`; other keys are kept |
| `path` of `proxy-providers` and `rule-providers` | ROOT modes only: placed under `providers-root/`. A written `path` is appended after dropping segments such as `.` and `..`; remote providers without a `path` get a file name derived from their URL |
| `x-asteriskmeta-root-tun`, `x-asteriskmeta-root-bpf2socks` | Internal mode markers, written as `true` only in TUN (ROOT) and BPF2SOCKS mode respectively, and removed otherwise |

**Values from settings, written the app's way:**

| Field | Actual behavior |
| --- | --- |
| `profile.store-fake-ip` | Follows **Persist FakeIP mappings** when **Enable DNS hijacking** and **Override DNS** are both on and the mode is `fake-ip`. Otherwise the profile value is preserved |
| `listeners` | The app rebuilds the listener list. TPROXY uses `asterisk-tproxy` (type `tproxy`, port from **Transparent proxy port**, UDP enabled). TUN (ROOT) uses `asterisk-tun` (device `asterisk0`, `auto-route`, `auto-redirect`, and `auto-detect-interface` enabled, stack, MTU, and addresses from **TUN settings**, with the match scope built from the per-app list, tethering interfaces, and bypass rule sets). VPN Service with **Use Hev TUN** on, TUN2SOCKS, and BPF2SOCKS use `asterisk-bridge` to receive traffic with app ownership information. Its type is `socks` in Mihomo and `socks5` in Meow. The list is empty in other modes |
| `skip-auth-prefixes` | `127.0.0.1/8` and `::1/128` when a **Local proxy username** is set and **Append HTTP proxy** is on in VPN Service mode; removed otherwise |
| `proxies`, `rules` | In ROOT modes, or in VPN Service mode with **Use Hev TUN**, when **Enable DNS hijacking** is on: a `dns`-type proxy named `dns-out` is appended to `proxies` (unless one with that name exists), and two rules are inserted at the top of `rules` that send TCP / UDP to port 53 from the traffic inbound to `dns-out`; empty `rules` first get a `MATCH,DIRECT` |

## DNS merge rules {#dns}

- If **Override DNS** is on, or the profile's `dns.enable` is not `true`, the app generates the `dns` block from **DNS settings**. It uses the **Nameserver** list for `nameserver`, or the app default if the list is empty.
- Otherwise the profile's own `dns` block is kept; if **Enable DNS hijacking** is off, its `enable` is set to `false`.
- Entries from the app's **DNS hosts** are merged with the profile's `hosts`.
- When the run mode needs DNS hijacking, the app adds the corresponding `dns-hijack` settings.
- In VPN Service with **Use Hev TUN** enabled, TUN2SOCKS, and BPF2SOCKS, the app-generated DNS hijacking rules match the `asterisk-bridge` inbound by name.

## Override scripts {#script}

An override script is JavaScript that must define a synchronous `main(config)` function:

- `config` is a JavaScript object converted from the YAML, with the same key names (e.g. `config['proxy-groups']`). If the profile has no `proxy-providers`, an empty object is added first.
- Return the modified object; if you return `undefined` or `null`, the `config` you mutated in place is used.
- The return value must be an object; it is converted back to YAML.
- Scripts run in the built-in QuickJS engine, with no network or file access and no async support (`async` / Promise).
- `console` is only provided while **debugging**. It is not guaranteed to exist during a normal start; if you keep logging statements, check `typeof console !== 'undefined'` first.

### Example: add a direct rule at the top

```js
function main(config) {
  config.rules = config.rules || []
  config.rules.unshift('DOMAIN-SUFFIX,example.com,DIRECT')
  return config
}
```

### Example: add an auto-testing group for Hong Kong proxies

```js
function main(config) {
  const names = (config.proxies || [])
    .map((proxy) => proxy.name)
    .filter((name) => /香港|HK|Hong Kong/i.test(name))
  if (names.length === 0) return config

  config['proxy-groups'] = config['proxy-groups'] || []
  config['proxy-groups'].unshift({
    name: 'HK Auto',
    type: 'url-test',
    proxies: names,
    url: 'https://www.gstatic.com/generate_204',
    interval: 300,
  })
  return config
}
```

A new group only carries traffic once a rule or another `select` group references it. Use **Override scripts → Debug** to check the **Final YAML** and **Summary**, and confirm the changes in proxy, group, and rule counts are what you expect.

## Raw profiles {#raw}

With **Disable all overrides** on, the app keeps the inbounds, DNS, and routing from the YAML. In VPN Service with **Use Hev TUN** on, TUN2SOCKS, and BPF2SOCKS, it still adds `asterisk-bridge` to the runtime configuration. The app manages this inbound separately. The bridge works without a SOCKS or Mixed inbound in the YAML.

**Profile check** on the edit page still checks the original YAML against the requirements below.

| Run mode | Required | If missing |
| --- | --- | --- |
| TPROXY | `tproxy-port` | Cannot start |
| TUN (ROOT) | One compatible TUN inbound | Cannot start |
| Local proxy in any mode | A SOCKS or Mixed inbound | The service can start, but local proxy features are unavailable |

Also:

- Without `external-controller`, features that rely on the API — Home monitors, switching proxies, and so on — are unavailable.
- To enable DNS hijacking, the YAML must contain DNS rules that cover both TCP and UDP port 53. In modes that use the bridge inbound, use `IN-NAME,asterisk-bridge` if the rules filter by inbound.

## asterisk-auto-switch {#auto-switch-field}

**Automatic switching** is handed to the core through the top-level `asterisk-auto-switch` field. It is read by AsteriskMETA's built-in core; upstream Mihomo ignores it. Normally the app writes it from your settings; with a raw profile you can write it in the YAML yourself:

```yaml
asterisk-auto-switch:
  enable: true
  groups: [Proxy]               # manual select groups to monitor
  preferred-filter: '(?i)(?:HK|Hong Kong)'  # regex for preferred proxy names (regexp2 syntax)
  failure-threshold: 1          # consecutive failures before switching
  expected-delay: 300           # expected delay (ms); 0 tests all and picks the fastest
  restore: false                # switch back once the original proxy recovers
  interval: 30                  # check interval (seconds)
  url: https://www.gstatic.com/generate_204
  timeout: 5000                 # per-check timeout (ms)
  concurrency: 10               # check concurrency
```

## About the Meow edition {#about-the-meow-edition}

Meow uses the Mihomo configuration format. The Meow edition supports DNS over QUIC and HTTP/3, as well as WireGuard, MASQUE, and TrustTunnel (HTTP/2 and HTTP/3) outbounds. See the [Meow documentation](https://github.com/meow-rs/meow-rs) for differences in supported options.

## Official documentation

- [Mihomo docs](https://wiki.metacubex.one/): [configuration](https://wiki.metacubex.one/config/) · [DNS](https://wiki.metacubex.one/config/dns/) · [proxy groups](https://wiki.metacubex.one/config/proxy-groups/) · [rules](https://wiki.metacubex.one/config/rules/) · [sniffer](https://wiki.metacubex.one/config/sniff/)
- [Mihomo on GitHub](https://github.com/MetaCubeX/mihomo)
- [Meow on GitHub](https://github.com/meow-rs/meow-rs)
