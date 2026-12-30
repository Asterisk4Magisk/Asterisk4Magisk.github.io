---
title: 运行模式与 ROOT
description: VPN Service、TPROXY、TUN、eBPF、TUN2SOCKS、BPF2SOCKS 运行模式的区别，以及 ROOT 相关设置与增强模块。
---

# 运行模式与 ROOT

在 **设置 → 高级设置 → 运行模式** 中选择运行模式，再到 **代理设置（模式名）** 调整对应选项。

## 模式一览

| 模式 | ROOT | AsteriskNG | AsteriskMETA | AsteriskBOX | 流量接管方式 |
| --- | :-: | :-: | :-: | :-: | --- |
| VPN Service | 否 | ✓ | ✓ | ✓ | Android `VpnService` |
| TPROXY | 是 | ✓ | ✓ | ✓ | iptables + 策略路由透明代理 |
| TUN | 是 | — | ✓（仅 Mihomo 版） | ✓ | 核心自带 TUN 入站的 auto-route / auto-redirect |
| eBPF | 是 | — | — | ✓ | sing-box eBPF 入站 |
| TUN2SOCKS | 是 | ✓ | ✓ | ✓ | `hev-socks5-tunnel` 创建 TUN，送入核心 SOCKS5 入站 |
| BPF2SOCKS | 是 | ✓ | ✓ | ✓ | `bpf2socks` 劫持流量，送入核心 SOCKS5 入站 |

::: tip 怎么选
- 未获取 ROOT 权限时，使用 **VPN Service**。
- 已获取 ROOT 权限时，可优先选择 **TPROXY**，方便同时使用其他 VPN 应用。
- **eBPF / BPF2SOCKS** 需要内核支持 eBPF，通常适用于 **GKI 5.10 及以上** 内核。
:::

## VPN Service（无需 ROOT） {#vpn-service-无需-root}

首次启动时，按系统提示授予 VPN 权限。常用选项位于 **代理设置（VPN Service）**。

- **追加 HTTP 代理**（Android 10 及以上）让支持系统代理的应用直接使用 VPN 提供的 HTTP 代理。
- **使用 Hev TUN**：改用 `hev-socks5-tunnel` 处理 TUN 设备。
- **绕过私有地址**：开启后，发往局域网等私有地址的流量会绕过 VPN，由系统直接处理。默认关闭。
- **允许应用绕过 VPN** 默认关闭。开启后，应用可自行选择 Wi-Fi 或移动网络，绕过 VPN 建立连接。
- **TUN 设置**：MTU、VPN DNS、IPv4 / IPv6 地址段。

打开 **启用 DNS 劫持** 后，DNS 请求由代理核心处理。AsteriskNG 和 AsteriskMETA 的开关位于 **常规 → DNS 设置**，AsteriskBOX 的开关位于 **常规 → DNS 管理**。

各模式均可在 **本地代理设置** 中设置端口、用户名和密码。开启 **动态本地代理端口** 后，每次启动会自动选择可用端口。如需让局域网设备连接，请开启 **监听全部网络接口** 并设置用户名和密码。

::: warning 系统限制
Android 同一时间只能连接一个 VPN。若其他应用开启了「始终开启的 VPN」，请先关闭。
:::

## ROOT 模式

首次切换到 ROOT 模式时，请在 ROOT 管理器中授权。

::: details ROOT 模式的实现
应用通过 libsu 获取 ROOT 权限，由 `asteriskd` 运行核心并维护网络规则。它会在本地 IPv4 / IPv6 地址或热点接口变化时更新 iptables 规则或 BPF map，并在服务停止时清理当前模式的规则。
:::

### ROOT 通用设置 {#root-通用设置}

| 设置项 | 作用 |
| --- | --- |
| **开机自启** | 需要 ROOT 方案支持 `service.d` 脚本，见 [开机自启](./common#start-on-boot) |
| **服务控制** | 按 Wi-Fi、锁屏、定时条件自动启停，见 [自动化与外部控制](./automation#service-control) |
| **启用休眠支持** | Android 13 及以上可用。系统进入轻度休眠时，代理核心会减少后台活动。深度休眠时，空闲的核心会暂停运行，收到流量或设备唤醒后恢复。实验性功能，默认关闭 |
| **启用 ICMP 劫持** | 由本机回应所有应用和所选共享接口的 `ping` 请求，无法据此判断目标是否可达或测量实际延迟。默认关闭 |
| **启用 eBPF 匹配器** | 仅 TPROXY 与 TUN2SOCKS 模式。分应用名单较大时提升匹配性能，并支持地址过滤 |
| **绕过直连地址** | 使用 eBPF 匹配器或 BPF2SOCKS 时，默认绕过中国地址，可在 **资源管理** 中调整。TUN 和 eBPF 模式使用 IP CIDR 规则集，不匹配域名规则 |
| **绕过私有地址** | 仅 AsteriskBOX 的 eBPF 模式。私有地址不进入代理核心 |
| **禁用系统 IPv6** | 在应用中关闭 IPv6 后出现，用于防止 WebRTC 等途径泄露 IPv6 地址 |
| **应用名单增强** | 仅 TPROXY、TUN2SOCKS、BPF2SOCKS 模式，见下文 [增强模块](#enhance) |
| **网络共享设置** | 允许通过 Wi-Fi、USB、蓝牙或以太网共享网络的下游设备流量进入代理 |
| **忽略接口设置** | 跳过指定的网络接口。末尾加 `+` 可匹配前缀，如 `wlan+`。每项最多 15 个 UTF-8 字节（含 `+`） |
| **私有地址设置** | 私有地址默认不进入代理核心；需要代理的网段在此添加 |

在 TPROXY、TUN2SOCKS 和 BPF2SOCKS 模式下开启 **IPv6** 后，即使本地网络只有 IPv4，也可通过支持 IPv6 的节点访问 IPv6 地址。

TUN 和 eBPF 模式下，请在 **网络共享设置** 中填写实际接口名（如 `ap0`、`rndis0`），不支持通配符。这两种模式下没有 **忽略接口设置** 和 **私有地址设置**。

::: info FakeDNS 与分应用代理
ROOT 模式开启 FakeDNS / FakeIP 后，默认仅支持 **全应用模式**。如需使用白名单或黑名单，可在 TPROXY、TUN2SOCKS 或 BPF2SOCKS 模式下开启 [应用名单增强](#enhance)。
:::

### 各 ROOT 模式的要点

- **TPROXY** 可设置 **透明代理端口**。
- **TUN** 可在 **绕过直连地址** 中选择 IP CIDR 规则集。AsteriskMETA 还可选择 **TUN 栈**。
- **eBPF**（AsteriskBOX）可选择 **数据面** 和 **DNS 模式**。`hijack` 接管 53 端口，`respect_policy` 遵循分应用名单。
- **TUN2SOCKS**：设置 **内部 SOCKS5 端口**、TUN 的 MTU 与地址段。
- **BPF2SOCKS**：设置 **BPF2SOCKS bridge 端口** 和 **内部 SOCKS5 端口**。

**内部 SOCKS5 端口** 不能与 **本地代理端口** 相同。

### 同一时间只能有一个 ROOT 服务 {#root-exclusive}

若提示 *ROOT 代理服务正被 X 占用*，请先在 X 中停止服务，再启动当前应用的代理。

## 增强模块（AsteriskEnhance） {#enhance}

[AsteriskEnhance](https://github.com/Asterisk4Magisk/AsteriskEnhance) 是可选模块，可让系统 DNS 按分应用名单分流。

- 需要 ROOT 和 **Zygisk Next**。支持 TPROXY、TUN2SOCKS 和 BPF2SOCKS，其中 BPF2SOCKS 需 Android 11 及以上。
- 使用 **应用名单增强** 前，必须在 Android 系统设置中将 **私人 DNS** 设为 **关闭**，否则代理服务无法正常启动。
- 在 **设置 → 代理设置（当前模式）** 中开启 **应用名单增强**，按提示由应用自动刷入（支持 Magisk、KernelSU、APatch）。
- 安装或更新模块后，请**重启设备**。
- 自动刷入失败时，可导出本应用 APK，将后缀 `.apk` 改为 `.zip`，在 ROOT 管理器中手动刷入。
