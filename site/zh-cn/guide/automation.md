---
title: 自动化与外部控制
description: 服务控制（Wi-Fi、锁屏、定时自动启停）与广播控制（Tasker、adb、自动化应用）。
---

# 自动化与外部控制

## 服务控制 {#service-control}

在 ROOT 模式下，前往 **设置 → 代理设置（当前模式）→ 服务控制**，打开 **启用服务控制**，即可按 Wi-Fi、锁屏状态或时间自动启停代理。VPN Service 模式可配合自动化应用使用 [广播控制](#broadcast)。

::: info 前提
请先在 AsteriskNG 中选中节点，或在 AsteriskMETA 中选中非空配置。保存规则后，服务会重启。
:::

### Wi-Fi 控制

开启 **Wi-Fi 控制** 后，可分别设置连接和断开 Wi-Fi 时的操作。例如，将家庭网络加入 **SSID 列表**，选择 **连接 Wi-Fi 时停止** 和 **断开 Wi-Fi 时启动**，即可在回家时停止代理，离家时自动启动。

网络匹配 **SSID 列表** 或 **BSSID 列表** 中的任一项即可触发操作。两个列表都为空时匹配所有 Wi-Fi。BSSID 格式如 `00:11:22:33:44:55`。

开机时若已连接到匹配 **连接 Wi-Fi 时停止** 的网络，代理不会自动启动，仍可手动启动。

### 锁屏控制

启用 **锁屏控制** 后，可设置 **锁屏时启动 / 停止**、**解锁时启动 / 停止**。

### 定时控制

开启 **定时控制** 后，按 cron 格式 `分 时 日 月 周` 填写 **服务启动时间** 和 **服务停止时间**。支持 `*`、逗号、范围和步进。

| 表达式 | 含义 |
| --- | --- |
| `0 9 * * 1-5` | 工作日 9:00 |
| `30 23 * * *` | 每天 23:30 |
| `0 */2 * * *` | 每两小时整点 |

::: warning 定时器不会唤醒设备
设备唤醒后会补执行最近一次错过的操作。启动和停止同时到期时，以停止为准。
:::

## 广播控制 {#broadcast}

开启 **设置 → 高级设置 → 广播控制** 后，其他应用（Tasker、MacroDroid、自动化脚本）或 adb 可以通过**显式广播**控制服务。

### 接收器与 Action

| 应用 | 接收器组件 | Action 前缀 |
| --- | --- | --- |
| AsteriskNG | `org.asterisk.zcc.ang/features.automation.BroadcastControlReceiver` | `org.asterisk.zcc.ang.action.` |
| AsteriskMETA | `org.asterisk.zcc.ameta/features.automation.BroadcastControlReceiver` | `org.asterisk.zcc.ameta.action.` |
| AsteriskBOX | `org.asterisk.zcc.abox/features.automation.BroadcastControlReceiver` | `org.asterisk.zcc.abox.action.` |

| 操作 | Action 后缀 |
| --- | --- |
| 启动代理 | `PROXY_START` |
| 停止代理 | `PROXY_STOP` |
| 切换代理启停 | `PROXY_TOGGLE` |
| 更新全部 URL 订阅 | `SUBSCRIPTION_UPDATE` |
| 取消广播订阅更新 | `SUBSCRIPTION_UPDATE_CANCEL` |
| 更新全部资源 | `RESOURCE_UPDATE` |
| 取消资源更新 | `RESOURCE_UPDATE_CANCEL` |

### 示例

通过 adb 让 AsteriskNG 更新全部订阅：

```sh
adb shell am broadcast \
  -n org.asterisk.zcc.ang/features.automation.BroadcastControlReceiver \
  -a org.asterisk.zcc.ang.action.SUBSCRIPTION_UPDATE
```

在 Tasker 中：新建 **发送意图（Send Intent）** 动作，**Action** 填完整的 Action（前缀 + 后缀），**Package** 填应用包名，**Class** 填 `features.automation.BroadcastControlReceiver`，**Target** 选择 **Broadcast Receiver**。

### 行为说明

- VPN Service 模式下，请先授予 VPN 权限，再通过广播启动代理。
- 更新在后台执行，**不会启动代理**。代理运行时，更新会自动生效。可在应用日志中搜索 `BroadcastControl` 查看结果。
- 订阅更新会跳过本地项。取消更新时，已完成的结果和定时更新设置会保留。
- 取消资源更新会同时清空待更新的资源队列。

::: warning 安全提示
开启广播控制后，设备上任何应用都可以向接收器发送这些广播。仅在需要自动化时开启。
:::
