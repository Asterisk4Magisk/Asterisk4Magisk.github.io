---
title: Xray 配置（AsteriskNG）
description: AsteriskNG 如何生成 Xray 配置：固定标签、入站与运行模式、节点到出站的映射、路由规则写法，以及 Custom 节点的覆写规则。
---

# Xray 配置（AsteriskNG）

AsteriskNG 不直接让你编辑完整的 Xray 配置文件，而是根据界面中的节点、路由与设置**在每次启动时生成**一份 Xray JSON 配置。理解生成规则，有助于你写出正确的路由规则，或在 **Custom** 节点中直接使用自己的 Xray 配置。

## 生成的配置结构 {#生成的配置结构}

| Xray 字段 | 来源 |
| --- | --- |
| `log` | **日志等级**、**记录访问日志** |
| `inbounds` | 当前运行模式与 **本地代理设置**（见下文） |
| `outbounds` | 选中的节点 / 策略组 / 链式代理，以及固定的 `direct`、`block` 等出站 |
| `routing` | **路由** 页的规则、**默认出站标签**、**域名解析策略** |
| `dns`、`fakeDns` | **常规 → DNS 设置** |
| `observatory`、`burstObservatory` | 为 **最低延迟**、**最低负载** 和包含多个节点的 **故障转移（按节点顺序）** 策略组生成测速配置 |
| `stats`、`api`、`policy` | 开启 **显示统计数据** 时追加，供流量统计使用 |

::: details 应用如何读取流量统计
VPN Service 模式通过应用私有的 Unix 套接字读取数据。ROOT 模式使用本地端口，由 `asteriskd` 限制访问。
:::

## 固定标签 {#tags}

以下标签由应用保留，路由规则或 Custom 配置中可以直接引用：

| 标签 | 类型 | 说明 |
| --- | --- | --- |
| `proxy` | 出站 | 当前选中的节点 |
| `direct` | 出站 | `freedom` 直连 |
| `block` | 出站 | 通过 `freedom` 的 `firewall` 规则阻止连接 |
| `dns-out` | 出站 | DNS 出站，用于 DNS 劫持 |
| `fragment` | 出站 | 开启 **Fragment** 时的 `freedom` 分片出站 |
| `dns-proxy` / `dns-direct` | 内部 | 代理 DNS / 直连 DNS 查询使用的标签 |

## 入站与运行模式

| 入站标签 | 出现条件 |
| --- | --- |
| `vpn-tun-in` | VPN Service 模式且未开启 **使用 Hev TUN**，使用 Xray 的 `tun` 入站 |
| `asterisk-bridge` | VPN Service 开启 **使用 Hev TUN** 时，以及 TUN2SOCKS 和 BPF2SOCKS 模式下，接收带有应用归属信息的流量 |
| `socks-in` | **本地代理设置** 中的本地代理 |
| `vpn-http-in` | VPN Service 开启 **追加 HTTP 代理** |
| `tproxy-in` | TPROXY 模式 |

开启 DNS 劫持后，应用在 **路由** 页的规则前插入一条规则，把相关入站发往 53 端口的 TCP / UDP 流量交给 `dns-out`。VPN Service 开启 **使用 Hev TUN** 时，这条规则匹配 `asterisk-bridge` 和 `socks-in`。在 TUN2SOCKS 和 BPF2SOCKS 模式下只匹配 `asterisk-bridge`。

## 节点如何变成出站 {#outbounds}

| 界面中的类型 | 生成的 Xray 配置 |
| --- | --- |
| 普通节点（VLESS、VMess、Trojan 等） | 一个对应协议的 `outbound`，`streamSettings` 由传输与安全设置生成 |
| XDRIVE | **存储服务**、**存储端点** 和密钥分别写入 `streamSettings.xdriveSettings` 的 `service`、`endpoint` 和 `secrets`。这些字段非空时优先于 `XDRIVE Extra` 中的同名字段。使用 S3 时，可在 `XDRIVE Extra` 中用 `s3.prefix` 指定对象前缀 |
| **策略组** | `routing.balancers` 中的一个负载均衡器。`strategy.type` 对应 **最低延迟** `leastPing`、**最低负载** `leastLoad`、**随机选择** `random`、**轮询** `roundRobin`。`leastPing` 使用 `observatory`。同一运行配置含 `leastLoad` 时，需要探测的策略组共用 `burstObservatory` |
| **故障转移（按节点顺序）** | 只有一个成员时省略负载均衡器。多个成员时，应用按顺序串联单成员负载均衡器，按 [连接探测](./ng#connection-probing) 中的规则检测可用性 |
| **链式代理** | 每个成员一个出站，后一跳通过 `streamSettings.sockopt.dialerProxy` 经由前一跳拨号 |
| **Fragment** | 节点通过 `sockopt.dialerProxy` 指向 `fragment` 出站。该出站在 `streamSettings.finalmask.tcp` 中配置 `fragment`，其中 `packets`、`length`、`delay` 分别对应分片方式、包长和间隔 |
| **连接复用** | VLESS 和 VMess 出站的 `settings.multiplex`，各字段见 [传输设置](./ng#transport) |

## 路由规则写法 {#routing-rules}

**路由** 页中的每条规则对应 `routing.rules` 中的一项，按列表顺序自上而下匹配，首条命中即生效。

**域名规则** 支持 Xray 的全部写法：

| 写法 | 含义 |
| --- | --- |
| `example.com` | 子串匹配 |
| `domain:example.com` | 匹配该域名及其子域名 |
| `full:www.example.com` | 完整匹配 |
| `keyword:google` | 关键词匹配 |
| `regexp:\.cn$` | 正则匹配 |
| `geosite:cn` | 使用 `geosite.dat` 中的分类 |
| `ext:文件名.dat:标签` | 使用资源目录中自定义 dat 文件的分类 |

**IP 规则** 支持单个 IP、CIDR（如 `10.0.0.0/8`）、`geoip:cn`、`geoip:private` 等，以及 `ext:文件名.dat:标签`。

::: tip 自定义规则文件
在 **资源管理** 中用 **添加自定义资源文件** 下载的 `.dat` 文件可以通过 `ext:` 引用。启动前应用会检查已启用的 **域名规则** 中 `ext:` 引用的文件是否存在且非空，缺失时会直接报错，而不是让核心静默忽略。
:::

## Custom 节点 {#custom}

**Custom** 节点让你直接粘贴 Xray JSON。配置必须是一个 JSON 对象，并且至少包含一个 `outbounds`。

### 开启「覆写入站设置和 DNS 设置」（默认）

适合「只想用自己的出站与路由，其他交给应用」的场景。应用会：

- 用当前运行模式的入站**替换** `inbounds`，用应用的 DNS 设置**替换** `dns` 与 `fakeDns`；
- 在 `outbounds` 中移除你写的 `direct` 与 `dns-out`，改用应用生成的 `direct`；启用 DNS 劫持时再追加应用的 `dns-out`；
- 把标签为 `proxy` 的出站视为主出站；没有时，取第一个非固定标签的出站（若它没有标签，会被命名为 `proxy`）；
- 在你的 `routing.rules` **前面**插入 DNS 劫持与 DNS 上游路由规则，你原有的规则保持原顺序。

### 关闭覆写

应用保留自定义的入站、DNS 和路由。在使用桥接入站的运行模式下，应用仍会加入 `asterisk-bridge`。开启 **显示统计数据** 时，也会补充 `stats`、`api` 和 `policy`。

- TPROXY 模式需要一个同时接收 TCP 和 UDP 的 `tunnel` 或 `dokodemo-door` 入站，设置 `followRedirect: true` 和 `streamSettings.sockopt.tproxy: "tproxy"`。应用会读取该入站的端口。如果有多个符合条件的端口，请将 **透明代理端口** 设为其中一个。
- 如果需要使用本地代理，请在配置中提供可从本机访问的 SOCKS 入站。
- 应用的 DNS 设置与 **路由** 页规则对该节点不生效；分应用代理由 VPN / ROOT 层实现，仍然生效。

::: warning
关闭覆写属于高级用法，配置与运行模式不匹配时，代理可能启动成功却无法上网。一般请保持开启。
:::

## 官方文档

- [Xray 配置文档](https://xtls.github.io/config/)（[English](https://xtls.github.io/en/config/)）
- [路由 routing](https://xtls.github.io/config/routing.html) · [DNS](https://xtls.github.io/config/dns.html) · [出站 outbounds](https://xtls.github.io/config/outbound.html) · [传输方式 transport](https://xtls.github.io/config/transport.html)
- [负载均衡 observatory](https://xtls.github.io/config/observatory.html) · [FakeDNS](https://xtls.github.io/config/fakedns.html)
- [Xray-core GitHub](https://github.com/XTLS/Xray-core)
