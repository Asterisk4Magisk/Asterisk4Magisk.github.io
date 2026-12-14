---
title: FAQ & troubleshooting
description: Common questions about the Asterisk apps — startup failures, no connectivity, subscription update errors, ROOT conflicts, battery and background limits.
---

# FAQ & troubleshooting

## General troubleshooting steps {#general-troubleshooting-steps}

1. Check the startup message. If a permission is missing or another app is using the ROOT service, follow the prompt and try again. If the **Failed to start proxy** dialog appears, check the run mode, time, and **Error details**. If the Quick Settings tile directs you to the app, open it to see the details.
2. Read the logs: **Core logs** and **Logcat** under **Settings → Logs**. For more detail, raise the **Log level** and reproduce the problem.
3. Narrow it down: try another server, switch back to VPN Service, and temporarily turn off per-app proxy or override scripts to find which part is at fault.
4. Report it: in the [Telegram channel](https://t.me/Asterisk4Magisk) or the app's GitHub Issues, include the app version, Android version, run mode, and exported logs (remove subscription URLs and server details first).

## Installing and starting

### "VPN permission was not granted. VPN Service cannot be started"

Android shows a VPN connection request on first start; tap OK. If no prompt appears:

- Check whether another app has "Always-on VPN" / "Block connections without VPN" enabled in system settings, and turn it off.
- Some vendor ROMs suppress the VPN prompt; select this app manually in the system VPN settings.

### LAN servers or hotspot clients cannot connect on Android 17

Starting with Android 17, LAN access requires the **local network** permission. If you denied it when the app first opened, allow local network access for the app under App info → Permissions, then restart the proxy service.

### Connected, but nothing loads

- Use **Real connection test** (AsteriskNG) or **Test group** (AsteriskMETA) to confirm the server itself works.
- Check per-app proxy: in whitelist mode, apps not on the list do not use the proxy.
- Check DNS: try turning off FakeDNS / Override DNS and other customizations, or go back to the defaults.
- Check the system clock: a large time offset breaks TLS / REALITY handshakes.
- With a raw profile in AsteriskMETA, make sure the YAML has the required inbound and DNS fields (see the configuration check).

### Subscription updates fail

- If the subscription URL itself is blocked, turn on **Update via proxy** / **Update through the running proxy** and update while the proxy is running.
- Some providers return different formats depending on the User-Agent; try the Clash Meta, v2rayNG, or sing-box presets, or a custom value.
- If your provider requires extra HTTP headers, enter them in **Custom request headers (JSON)** as a JSON object with unique names and quoted string values. Save `{}` to clear custom headers and omit the default `x-hwid`.
- If the HWID is rejected, check `x-hwid` in **Custom request headers (JSON)**. If you've reached the device limit, remove an old device with your provider.
- Age-encrypted subscriptions need the matching Age secret key.

## ROOT modes

### "No ROOT access detected!"

Grant superuser access to the app in your root manager (Magisk / KernelSU / APatch). If you denied it before, remove the denial and try again.

### "The ROOT proxy service is being used by X"

The ROOT services of the three apps cannot run at the same time. Stop the service in the app named in the message, then start the current app.

### eBPF / BPF2SOCKS will not start

These modes depend on kernel eBPF support and are generally suited to devices with a **GKI 5.10 or newer** kernel (check the kernel version in your phone's "About phone" settings, or run `uname -r`). On older or unsupported kernels, use TPROXY or TUN2SOCKS instead.

### Tethered devices are not proxied

Under **Proxy settings → Tethering sharing**, check the tethering types you use (Wi-Fi / USB / Bluetooth / Ethernet); in TUN mode and AsteriskBOX's eBPF mode, enter the actual downstream interface names. VPN Service mode cannot transparently proxy tethered devices; instead, turn on **Listen on all network interfaces** in **Local proxy settings** and configure the proxy manually on the downstream devices.

### Whitelist / blacklist are unavailable with FakeDNS on {#fakedns-app-list}

When FakeDNS / FakeIP is enabled in a ROOT mode, only all-app mode is supported by default, and a selected whitelist / blacklist is treated as all-app. Two ways around it:

- Turn on [Application list enhancement](./run-modes#enhance) in TPROXY, TUN2SOCKS, or BPF2SOCKS mode. System DNS is then split by the per-app list, so FakeDNS works together with whitelist / blacklist;
- or turn off FakeDNS.

### Google Play Store and Google Play services cannot connect on ColorOS / RedMagic OS

These systems check whether Google is reachable, and when the check fails they actively cut Google apps off the network, so those apps cannot connect even while the proxy is running. They check again on network changes and at other times, so lifting the restriction by hand is quickly undone. On ColorOS 16+ the battery component does this to Google Play services, the Google Play Store, and ConfigUpdater; in VPN Service mode its check passes outright, so mainly ROOT modes are affected. On RedMagicOS 8+ the system's **App optimization** does this to Google Play services and the Google Play Store.

Install the [GoogleFirewallFixer](https://github.com/Asterisk4Magisk/GoogleFirewallFixer) module (requires Zygisk and LSPosed):

- Download the build for your system: the ColorOS build for ColorOS 16+, the RedMagic OS build for RedMagic OS 8+;
- Enable the module in LSPosed, make sure its scope is checked (**Battery** on ColorOS, **System Framework** on RedMagic OS), then reboot;
- The module only stops the system from blocking these Google apps and leaves other restrictions alone: on ColorOS, network permissions you set in Data usage, as well as network cuts during deep sleep and app freezing, keep working; the RedMagic OS build also keeps the Google Play services push processes from being killed, so there is no need to turn off **App optimization**.

## Background and battery

### The system stops the proxy in the background

- Set the app's battery policy to "Unrestricted" in system settings, and allow auto-start and background activity.
- On some vendor ROMs you also need to lock the app in recent tasks.
- In ROOT modes the core runs as a root process and is less affected by background restrictions.

### Start on boot does not work

- VPN Service: make sure the VPN permission was granted before and the system allows the app to auto-start.
- ROOT modes: make sure your root solution supports `service.d` scripts. Restoring a backup disables the ROOT boot script; turn it on again.

## Other

### How do I open the app after hiding its launcher icon?

Dial the app's code in the phone app, or long-press the Quick Settings tile. The codes are listed in [Common features · Privacy](./common#privacy).

### Can I install all three apps?

Yes, they have different package names. In VPN Service mode only one VPN can be connected at a time; in ROOT modes only one app can run at a time.

### How do I switch AsteriskMETA between Mihomo and Meow?

Download the APK of the other core edition and install it over the current one; your data is kept. The Meow edition does not support TUN (ROOT); see [AsteriskMETA · Core editions](./meta#core-editions).
