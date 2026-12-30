---
title: FAQ & troubleshooting
description: Common questions about the Asterisk apps — startup failures, no connectivity, subscription update errors, ROOT conflicts, battery and background limits.
---

# FAQ & troubleshooting

## General troubleshooting steps {#general-troubleshooting-steps}

1. Check **Error details** in the **Failed to start proxy** dialog. If you started the proxy from the Quick Settings tile, open the app to see the error.
2. Check **Core logs** and **Logcat** under **Settings → Logs**. For more detail, raise the **Log level** and reproduce the problem.
3. Try one change at a time. Switch servers, return to VPN Service, or temporarily disable per-app proxy or override scripts.
4. When reporting an issue in the [Telegram channel](https://t.me/Asterisk4Magisk) or on GitHub Issues, include the app version, Android version, run mode, and exported logs. Remove subscription URLs and server details before sharing.

## Installing and starting

### "VPN permission was not granted. VPN Service cannot be started"

Android shows a VPN connection request on first start; tap OK. If no prompt appears:

- Check whether another app has "Always-on VPN" / "Block connections without VPN" enabled in system settings, and turn it off.
- Some vendor ROMs suppress the VPN prompt; select this app manually in the system VPN settings.

### LAN servers or hotspot clients cannot connect on Android 17

Grant **local network** access under App info → Permissions, then restart the proxy.

### Connected, but nothing loads

- Use **Real connection test** (AsteriskNG) or **Test group** (AsteriskMETA) to confirm the server itself works.
- In whitelist mode, make sure the app is on the list.
- Check DNS: try turning off FakeDNS / Override DNS and other customizations, or go back to the defaults.
- Check the system clock: a large time offset breaks TLS / REALITY handshakes.
- With a raw profile in AsteriskMETA, make sure the YAML has the required inbound and DNS fields (see the configuration check).

### Subscription updates fail

- If the subscription URL is unreachable, enable **Update via proxy** or **Update through the running proxy**, start the proxy, and try again.
- Some providers return different formats depending on the User-Agent; try the Clash Meta, v2rayNG, or sing-box presets, or a custom value.
- If your provider requires extra HTTP headers, enter them in **Custom request headers (JSON)** as a JSON object with unique names and quoted string values. Save `{}` to clear custom headers and omit the default `x-hwid`.
- If the HWID is rejected, check `x-hwid` in **Custom request headers (JSON)**. If you've reached the device limit, remove an old device with your provider.
- Age-encrypted subscriptions need the matching Age secret key.

## ROOT modes

### "No ROOT access detected!"

Grant superuser access in your root manager (Magisk, KernelSU, or APatch). If you previously denied access, remove the denial and try again. If root access is no longer available, switch back to **VPN Service** under **Settings → Advanced settings → Run mode**.

### "The ROOT proxy service is being used by X"

Stop the ROOT service in the app named in the message, then start the proxy in the current app.

### eBPF / BPF2SOCKS will not start

Check the kernel version in “About phone” or run `uname -r`. These modes typically require **GKI 5.10 or later**. If the kernel lacks eBPF support, use TPROXY or TUN2SOCKS.

### Tethered devices are not proxied

- In ROOT modes, select the tethering type under **Proxy settings → Tethering sharing**. In TUN mode and AsteriskBOX’s eBPF mode, enter the interface name.
- In VPN Service mode, enable **Listen on all network interfaces** under **Local proxy settings**, set a username and password, then configure the proxy manually on the tethered device.

### Whitelist / blacklist are unavailable with FakeDNS on {#fakedns-app-list}

With FakeDNS / FakeIP on, ROOT modes support only all-app mode by default. To use a whitelist or blacklist, turn off FakeDNS / FakeIP or enable [Application list enhancement](./run-modes#enhance) in TPROXY, TUN2SOCKS, or BPF2SOCKS mode.

### Google Play Store and Google Play services cannot connect on ColorOS / RedMagic OS

If the system cannot reach Google, it may block network access for the Google Play Store and Google Play services. On ColorOS, this mainly affects ROOT modes.

If you have Zygisk and LSPosed installed, download the [GoogleFirewallFixer](https://github.com/Asterisk4Magisk/GoogleFirewallFixer) build for your system. Enable the module in LSPosed, select the scope below, and reboot.

| System | Module build | LSPosed scope |
| --- | --- | --- |
| ColorOS 16 or later | ColorOS | Battery |
| RedMagic OS 8 or later | RedMagic OS | System Framework |

## Background and battery

### The system stops the proxy in the background

- Set the app's battery policy to "Unrestricted" in system settings, and allow auto-start and background activity.
- On some vendor ROMs you also need to lock the app in recent tasks.

### Start on boot does not work

- VPN Service: make sure the VPN permission was granted before and the system allows the app to auto-start.
- ROOT modes: make sure your root solution supports `service.d` scripts. Restoring a backup disables the ROOT boot script; turn it on again.

## Other

### How do I open the app after hiding its launcher icon?

Dial the app's [code](./common#privacy) or long-press the Quick Settings tile. If the proxy selection panel appears, tap **Open main screen**.

### Can I install all three apps?

Yes. You can have one active VPN connection and one app running in a ROOT mode at a time.

### How do I switch AsteriskMETA between Mihomo and Meow?

Download the APK of the other core edition and install it over the current one; your data is kept. The Meow edition does not support TUN (ROOT); see [AsteriskMETA · Core editions](./meta#core-editions).
