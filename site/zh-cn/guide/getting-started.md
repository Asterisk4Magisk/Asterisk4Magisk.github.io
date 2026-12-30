---
title: 快速开始
description: 下载与安装 Asterisk 应用、导入订阅并完成首次连接。
---

# 快速开始

## 系统要求

- Android 8.0 及以上。
- 默认的 VPN Service 模式无需 ROOT。使用 ROOT 模式需安装 Magisk、KernelSU 或 APatch 等 ROOT 方案。

## 下载安装包 {#download}

请从对应应用的 GitHub Releases 页面下载官方 APK，按设备架构选择安装包。

- [AsteriskNG Releases](https://github.com/Asterisk4Magisk/AsteriskNG/releases/latest)
- [AsteriskMETA Releases](https://github.com/Asterisk4Magisk/AsteriskMETA/releases/latest)
- [AsteriskBOX Releases](https://github.com/Asterisk4Magisk/AsteriskBOX/releases/latest)

| 文件名包含 | 适用设备 |
| --- | --- |
| `arm64-v8a` | 绝大多数近年的手机与平板（推荐） |
| `armeabi-v7a` | 较老的 32 位 ARM 设备 |
| `x86_64` / `x86` | 模拟器、部分 x86 平板 |
| `universal` | 包含全部架构，不确定时可选此版本 |

::: info AsteriskMETA 的两个核心版本
文件名带 `-meow` 的是 **Meow** 版，其余为 **Mihomo** 版。详见 [AsteriskMETA · 核心版本](./meta#core-editions)。
:::

## 首次连接

以下步骤以默认的 VPN Service 模式为例。

::: tip Android 17 的本地网络权限
在 Android 17 及以上设备上，如需连接局域网节点、开启 **监听全部网络接口** 或共享网络，请在首次打开应用时授予 **本地网络** 权限。
:::

### AsteriskNG

1. 在 **设置 → 常规 → 分组管理** 中点击 **添加订阅**，填写订阅地址并保存。回到 **代理** 页，在更多菜单中点击 **更新订阅**。
2. 选中节点，点击 **启动代理**。首次连接时，在 VPN 授权提示中点击 **确定**。

如需导入单个节点，点击 **代理** 页的添加按钮，选择 **扫描二维码**、**从剪贴板导入**、**从文件导入** 或 **手动输入**。

### AsteriskMETA

1. 在 **配置** 页点击 **添加配置**，选择 **URL** 并填写订阅地址，也可通过 **文件** 或 **二维码** 导入配置。
2. 保存并选中配置，回到 **首页**，点击卡片顶部的服务状态，按提示授予 VPN 权限。
3. 在 **代理** 页按策略组切换节点。

### AsteriskBOX

1. 在 **分组** 页点击 **添加分组**，选择 **手动填写** 并输入订阅地址，也可通过 **文件** 或 **二维码** 导入。
2. 分组同步完成后，回到 **首页**，点击卡片顶部的服务状态，按提示授予 VPN 权限。
3. 在 **代理** 页的选择器中切换节点。

如果服务商提供一键导入链接，打开链接即可导入订阅。

::: details 订阅导入链接格式
`url` 参数为订阅地址，`name` 可选。

- `clash://install-config?url=…`、`clashmeta://install-config?url=…`（三款均支持）
- `v2rayng://install-sub?url=…`（AsteriskNG、AsteriskBOX）
- `sing-box://import-remote-profile?url=…`（AsteriskBOX）
:::

## 验证是否生效

- 状态栏出现钥匙（VPN）图标，表示 VPN Service 已建立。
- AsteriskMETA / AsteriskBOX 的首页会显示运行时长、流量和 **网络状态**（本地地址与出口地址）。
- AsteriskNG 可在 **代理** 页使用 **真连接测试** 检查节点是否可用。

启动失败时，可在 **代理启动失败** 对话框中查看详情，点击 **复制日志** 获取错误报告。详见 [常见问题与排错](./faq#排错的一般步骤)。

## 下一步

- [设置分应用代理](./common#per-app-proxy)
- [配置 ROOT 模式与网络共享](./run-modes)
- [设置开机自启](./common#start-on-boot)
