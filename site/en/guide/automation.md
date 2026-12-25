---
title: Automation & control
description: Service control (start and stop by Wi-Fi, lock screen, or schedule) and broadcast control (Tasker, adb, and automation apps).
---

# Automation & control

## Service control {#service-control}

In ROOT modes, go to **Settings → Proxy settings (current mode) → Service control** and turn on **Enable service control** to start or stop the proxy based on Wi-Fi, screen lock, or a schedule. In VPN Service mode, use [broadcast control](#broadcast) with an automation app.

::: info Before you start
In AsteriskNG, select a server first. In AsteriskMETA, select a non-empty profile. Saving the rules restarts the service.
:::

### Wi-Fi control

With **Enable Wi-Fi control** on, choose what happens when Wi-Fi connects or disconnects. For example, add your home network to the **SSID list** and select **Stop when Wi-Fi connects** and **Start when Wi-Fi disconnects**. The proxy stops when you get home and starts when you leave.

A match in either the **SSID list** or the **BSSID list** triggers the action. Leave both lists empty to match any Wi-Fi network. A BSSID looks like `00:11:22:33:44:55`.

If the device boots on a network matching **Stop when Wi-Fi connects**, the proxy stays off until you start it manually or another rule starts it.

### Lock screen control

With **Enable lock screen control** on, set **Start on lock / Stop on lock** and **Start on unlock / Stop on unlock**.

### Scheduled control

With **Enable scheduled control** on, enter **Service start time** and **Service stop time** as five-field cron expressions (`minute hour day month weekday`). You can use `*`, commas, ranges, and steps.

| Expression | Meaning |
| --- | --- |
| `0 9 * * 1-5` | 09:00 on weekdays |
| `30 23 * * *` | 23:30 every day |
| `0 */2 * * *` | Every two hours, on the hour |

::: warning Timers do not wake the device
When the device wakes up, the most recent missed action runs. If start and stop are due at the same time, the proxy stops.
:::

## Broadcast control {#broadcast}

With **Settings → Advanced settings → Broadcast control** on, other apps (Tasker, MacroDroid, automation scripts) or adb can control the service with **explicit broadcasts**.

### Receivers and actions

| App | Receiver component | Action prefix |
| --- | --- | --- |
| AsteriskNG | `org.asterisk.zcc.ang/features.automation.BroadcastControlReceiver` | `org.asterisk.zcc.ang.action.` |
| AsteriskMETA | `org.asterisk.zcc.ameta/features.automation.BroadcastControlReceiver` | `org.asterisk.zcc.ameta.action.` |
| AsteriskBOX | `org.asterisk.zcc.abox/features.automation.BroadcastControlReceiver` | `org.asterisk.zcc.abox.action.` |

| Operation | Action suffix |
| --- | --- |
| Start proxy | `PROXY_START` |
| Stop proxy | `PROXY_STOP` |
| Toggle proxy | `PROXY_TOGGLE` |
| Update all URL subscriptions | `SUBSCRIPTION_UPDATE` |
| Cancel broadcast subscription update | `SUBSCRIPTION_UPDATE_CANCEL` |
| Update all resources | `RESOURCE_UPDATE` |
| Cancel resource update | `RESOURCE_UPDATE_CANCEL` |

### Examples

Update all subscriptions in AsteriskNG through adb:

```sh
adb shell am broadcast \
  -n org.asterisk.zcc.ang/features.automation.BroadcastControlReceiver \
  -a org.asterisk.zcc.ang.action.SUBSCRIPTION_UPDATE
```

In Tasker: add a **Send Intent** action, set **Action** to the full action (prefix + suffix), **Package** to the app's package name, **Class** to `features.automation.BroadcastControlReceiver`, and **Target** to **Broadcast Receiver**.

### Behavior

- In VPN Service mode, grant VPN permission before starting the proxy by broadcast.
- Updates run in the background and **do not start the proxy**. If the proxy is running, updates take effect automatically. Search the app logs for `BroadcastControl` to check the result.
- Subscription updates skip local entries. Cancelling preserves completed updates and existing schedules.
- Cancelling a resource update also clears the queue of pending resource updates.

::: warning Security
With broadcast control on, any app on the device can send these broadcasts to the receiver. Only enable it when you need automation.
:::
