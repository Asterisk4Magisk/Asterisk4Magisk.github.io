---
title: 文档概览
description: Asterisk App Family 使用文档：AsteriskNG、AsteriskMETA 与 AsteriskBOX 的安装、配置与排错指南。
---

# 文档概览

Asterisk App Family 包含三款面向 Android 的开源代理客户端，主要区别在于代理核心和配置方式。

| 应用 | 版本 | 代理核心 | 配置方式 |
| --- | --- | --- | --- |
| [AsteriskNG](./ng) | 1.5.8 | Xray | 节点（分享链接 / 订阅分组） |
| [AsteriskMETA](./meta) | 1.3.7 | Mihomo 或 Meow | 配置文件（Clash/Mihomo YAML） |
| [AsteriskBOX](./box) | 1.2.8 | sing-box | 出站分组 + 选择器 + 路由 |

## 如何选择应用

三款应用都支持导入订阅，可根据订阅格式和使用习惯选择。

- **AsteriskNG** 采用类似 v2rayNG 的节点列表，支持单独编辑和分享节点，也可自建策略组和链式代理。
- **AsteriskMETA** 可直接使用 Clash / Mihomo 订阅中的策略组和分流规则。
- **AsteriskBOX** 支持自定义 DNS、路由和出站，还可配置 WireGuard、OpenVPN、OpenConnect 和 Tailscale 等 VPN 端点。

三款应用可以同时安装，但同一时间只能有一款应用运行在 [ROOT 模式](./run-modes#root-exclusive)。

## 阅读路线

1. 按照 [快速开始](./getting-started) 安装应用、导入订阅并连接。
2. 参阅 [运行模式与 ROOT](./run-modes)，选择适合设备的运行模式。
3. 分应用代理、资源管理和备份与还原等设置见 [通用功能](./common)。
4. 按所用应用查看 [AsteriskNG](./ng)、[AsteriskMETA](./meta) 或 [AsteriskBOX](./box) 的配置指南。
5. 如需自动启停代理或通过 Tasker、adb 控制服务，见 [自动化与外部控制](./automation)。
6. 自定义核心配置时，参阅 [Xray](./core-xray)、[Mihomo](./core-mihomo) 或 [sing-box](./core-singbox)。
7. 遇到问题时，查看 [常见问题与排错](./faq)。

## 获取帮助

- 源代码与发行版：[GitHub · Asterisk4Magisk](https://github.com/Asterisk4Magisk)
- 讨论与公告：[Telegram 频道](https://t.me/Asterisk4Magisk)
- 反馈问题时，请附上应用版本、运行模式、Android 版本，以及从 **设置 → 日志** 导出的日志。
