---
title: 常见问题与排错
description: Asterisk 应用的常见问题：启动失败、无法联网、订阅更新失败、ROOT 模式冲突、耗电与后台保活等。
---

# 常见问题与排错

## 排错的一般步骤 {#排错的一般步骤}

1. 启动失败时，查看 **代理启动失败** 对话框中的 **错误详情**。从快捷设置磁贴启动时，可打开应用查看。
2. 在 **设置 → 日志** 中查看 **核心日志** 和 **Logcat**。如需更多信息，调高 **日志等级** 后复现问题。
3. 逐项尝试更换节点、切回 VPN Service、暂时关闭分应用代理或覆写脚本，找出问题所在。
4. 在 [Telegram 频道](https://t.me/Asterisk4Magisk) 或对应仓库的 GitHub Issues 反馈时，请附上应用版本、Android 版本、运行模式和导出的日志。分享前请移除订阅地址和服务器信息。

## 安装与启动

### 提示「VPN 权限未授予，无法启动 VPN Service」

首次启动时系统会弹出 VPN 连接请求，需要点击确定。如果没有弹窗：

- 检查系统设置中是否有其他应用开启了「始终开启的 VPN」/「屏蔽未使用 VPN 的连接」，请先关闭。
- 部分厂商系统会拦截 VPN 授权弹窗，请在系统的 VPN 设置中手动选择本应用。

### Android 17 上局域网节点或热点设备无法连接

在系统的应用信息 → 权限中授予 **本地网络** 权限，然后重启代理服务。

### 启动后显示已连接，但无法上网

- 用 **真连接测试**（AsteriskNG）或 **整组测试**（AsteriskMETA）确认节点本身可用。
- 使用白名单模式时，确认需要代理的应用已加入名单。
- 检查 DNS：尝试关闭 FakeDNS / 覆写 DNS 等自定义项，或换用默认设置。
- 检查系统时间：时间偏差过大会导致 TLS / REALITY 等握手失败。
- AsteriskMETA 使用原始配置时，确认 YAML 中包含必要的入站与 DNS 字段（看 **配置检查** 提示）。

### 订阅更新失败

- 无法直连订阅地址时，开启 **通过代理更新** 或 **通过当前运行的代理更新**，启动代理后重试。
- 有的服务商根据 User-Agent 返回不同格式；可换用 Clash Meta、v2rayNG、sing-box 等预设或自定义 User-Agent。
- 若服务商要求额外的 HTTP 请求头，请在 **自定义请求头（JSON）** 中填写 JSON 对象，名称不能重复，值需用双引号括起来。以 `{}` 保存可清空自定义请求头和默认的 `x-hwid`。
- 若提示 HWID 被拒绝，请核对 **自定义请求头（JSON）** 中的 `x-hwid`。如果设备数量已达上限，请在服务商处解绑旧设备。
- 订阅使用 Age 加密时，需要填写对应的 Age 私钥。

## ROOT 模式

### 提示「获取 ROOT 权限失败」

请在 ROOT 管理器（Magisk / KernelSU / APatch）中为应用授权。若之前拒绝过，请删除拒绝记录后重试。设备已无 ROOT 权限时，可在 **设置 → 高级设置 → 运行模式** 中切回 **VPN Service**。

### 提示「ROOT 代理服务正被 X 占用」

先在提示中的应用里停止 ROOT 服务，再启动当前应用的代理。

### eBPF / BPF2SOCKS 模式无法启动

在「关于手机」中查看内核版本，或执行 `uname -r`。这两种模式通常需要 **GKI 5.10 及以上** 内核。内核不支持 eBPF 时，请改用 TPROXY 或 TUN2SOCKS。

### 网络共享的设备没有走代理

- 在 ROOT 模式的 **代理设置 → 网络共享设置** 中勾选共享类型。TUN 模式和 AsteriskBOX 的 eBPF 模式需填写实际接口名。
- VPN Service 模式下，在 **本地代理设置** 中开启 **监听全部网络接口**，设置用户名和密码，再在共享网络的设备上手动配置代理。

### 开启了 FakeDNS 后无法使用白名单 / 黑名单 {#fakedns-app-list}

ROOT 模式开启 FakeDNS / FakeIP 后，默认只支持全应用模式。如需使用白名单或黑名单，可关闭 FakeDNS / FakeIP，或在 TPROXY、TUN2SOCKS、BPF2SOCKS 模式下开启 [应用名单增强](./run-modes#enhance)。

### ColorOS / RedMagic OS 上 Google Play 商店与 Google Play 服务无法联网

系统检测到 Google 无法访问时，可能会限制 Google Play 商店和 Google Play 服务联网。ColorOS 上主要影响 ROOT 模式。

已安装 Zygisk 和 LSPosed 的设备可使用 [GoogleFirewallFixer](https://github.com/Asterisk4Magisk/GoogleFirewallFixer)。下载对应版本，在 LSPosed 中启用模块并勾选作用域，然后重启设备。

| 系统 | 模块版本 | LSPosed 作用域 |
| --- | --- | --- |
| ColorOS 16 及以上 | ColorOS 版 | 电池 |
| RedMagic OS 8 及以上 | RedMagic OS 版 | 系统框架 |

## 后台与耗电

### 代理在后台被系统停止

- 在系统设置中将本应用的电池策略设为「不限制」/「无限制」，并允许自启动与后台运行。
- 部分厂商系统需要在最近任务中锁定应用。

### 开机自启不生效

- VPN Service：确认已经授予过 VPN 权限，且系统允许本应用开机自启动。
- ROOT 模式：确认 ROOT 方案支持 `service.d` 脚本。还原备份后，ROOT 开机脚本会被禁用，需要重新开启。

## 其他

### 隐藏桌面图标后怎么打开应用？

在拨号界面输入应用对应的[暗码](./common#privacy)，或长按快捷设置磁贴。如果弹出节点选择面板，点击 **打开主界面** 即可。

### 三款应用可以同时安装吗？

可以。同一时间只能建立一个 VPN 连接，也只能有一款应用在 ROOT 模式下运行。

### AsteriskMETA 如何在 Mihomo 和 Meow 之间切换？

下载另一个核心版本的 APK 直接覆盖安装即可，用户数据保留。Meow 版不支持 TUN（ROOT），见 [AsteriskMETA · 核心版本](./meta#core-editions)。
