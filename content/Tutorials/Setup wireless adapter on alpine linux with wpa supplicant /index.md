---
draft: false
summary: Get a MediaTek or other USB WiFi adapter working on Alpine Linux using
  wpa_supplicant — step-by-step from driver install to boot persistence.
authors:
  - youcef
robots: index, follow
keywords:
  - alpine linux wifi
  - wpa_supplicant alpine
  - mediatek mt7601u linux
  - wireless setup alpine
lastmod: 2025-11-06
date: 2025-11-06
showHero: true
heroStyle: big
title: How to Setup WiFi on Alpine Linux with wpa_supplicant
description: Complete guide to configuring wireless adapters on Alpine Linux.
  Covers driver installation, wpa_supplicant setup, WiFi connection, and
  persistent configuration.
tags:
  - alpine-linux
  - wifi
categories:
  - Networking
sharingLinks:
  - linkedin
  - twitter
  - reddit
---

## Introduction

Getting a **MediaTek 802.11n WLAN adapter** (such as the USB MT7601U) working on **Alpine Linux** requires three things: a kernel driver and firmware for the chipset, `wpa_supplicant` to negotiate WPA/WPA2 keys, and a DHCP client to obtain an IP address. This guide also covers making the connection persistent at boot with OpenRC.

The original guide skipped the OpenRC service package (`wpa_supplicant-openrc`), used `sudo` (not installed by default on Alpine), and suggested enabling the community repository for packages that actually live in Alpine's `main` repository. The steps below follow the [Alpine User Handbook — Manual Installation: Configure Wireless Networking](https://docs.alpinelinux.org/manual.html#configure-wireless-networking) and the official Alpine package index.

> **Note on verification:** These commands are documented from official Alpine sources; Alpine Linux is not installed on the Void Linux machine used to write this guide, so no device-specific `dmesg`, `lsusb`, or `wpa_cli` output is invented here. Terminal snippets showing `wlan0` or example SSIDs are illustrative — substitute your own interface name and network credentials.

![My wifi adapter](featured.webp "wifi adapter")

## What you will learn

- How to identify a WiFi chipset (PCI or USB) and find its driver and firmware.
- Which Alpine packages in `main` provide the driver firmware, `iw`, `wpa_supplicant`, and its OpenRC init script.
- How to generate a WPA configuration safely with `wpa_passphrase` instead of storing a plaintext password.
- How to connect manually for testing and make WiFi persistent at boot via `/etc/network/interfaces` or the `wpa_supplicant` OpenRC service.
- How to troubleshoot firmware, driver, authentication, and DHCP failures.

## Prerequisites

- An Alpine Linux system with root access (Alpine's default administrative account is `root`; `sudo` is **not** installed by default — run these commands as root or install/configure `doas` separately).
- A wired network connection or other working internet access to install packages, unless the required packages are already available locally.
- A supported WiFi adapter: MediaTek MT7601U USB dongles are used as the example here, but the `wpa_supplicant` steps apply to any nl80211-compatible wireless card.
- Basic familiarity with editing files under `/etc` and with [OpenRC services](https://docs.alpinelinux.org/openrc.html).

## Explanation of important concepts

**Driver + firmware + supplicant.** The kernel driver (for example `mt7601u`, `mt76x0u`, or `mt76` for MediaTek chipsets) talks to the hardware and typically needs a firmware blob loaded from `/lib/firmware`. `wpa_supplicant` handles WPA/WPA2/WPA3 authentication and key negotiation with the access point. Finally, `udhcpc` (or `dhcpcd`/NetworkManager) obtains an IP address via DHCP. A working `wlan0` interface alone does not mean you are connected.

**Package split in Alpine.** `wpa_supplicant` provides the `/sbin/wpa_supplicant`, `wpa_cli`, and `wpa_passphrase` binaries; `wpa_supplicant-openrc` is a separate subpackage providing `/etc/init.d/wpa_supplicant` and `/etc/conf.d/wpa_supplicant` (installed automatically when OpenRC is present). Firmware for MT7601U is `/lib/firmware/mt7601u.bin.zst` inside `linux-firmware-mediatek`. All of these are in Alpine's `main` repository — the `community` repository is **not** required for this setup.

**Configuration methods.** The Alpine User Handbook configures `wpa_supplicant` via `pre-up`/`post-down` hooks in `/etc/network/interfaces`, managed by the `networking` OpenRC service. Alternatively, run `wpa_supplicant` as its own OpenRC service with `wpa_supplicant_args` set in `/etc/conf.d/wpa_supplicant`, then bring up `wlan0` with `ifup wlan0`. Choose one method to avoid running two daemons against the same interface.

## Step-by-step implementation

### 1. Identify your chipset

```sh
lspci | grep -i network     # PCI / PCIe / mini-PCIe cards (pciutils)
lsusb                       # USB WiFi dongles (usbutils)
```

For an MT7601U dongle, `lsusb` reports the USB vendor/product ID (for example `148f:7601` for MediaTek); `lspci` is only relevant for PCI cards. The example line in the original guide, `MediaTek MT7601U 802.11 n WLAN Adapter`, is the kind of description `lsusb` or `dmesg` may show for that hardware — your actual string depends on the device.

### 2. Check repositories

Inspect `/etc/apk/repositories` and ensure a `main` repository line for your Alpine version is uncommented, for example:

```text
https://dl-cdn.alpinelinux.org/alpine/latest-stable/main
```

Unlike the original guide, enabling `community` is **not** needed for `linux-firmware-mediatek`, `iw`, `wireless-tools`, `wpa_supplicant`, or `wpa_supplicant-openrc` — they are all in `main`. If your `/etc/apk/repositories` uses a pinned version (for example `v3.25`) instead of `latest-stable`, keep that version consistent across lines. Then refresh the package index:

```sh
apk update
```

### 3. Install firmware, drivers, and WiFi tools

```sh
apk add linux-firmware-mediatek iw wireless-tools wpa_supplicant wpa_supplicant-openrc
```

| Package | Purpose |
| --- | --- |
| `linux-firmware-mediatek` | Firmware files including `/lib/firmware/mt7601u.bin.zst` (and `/lib/firmware/mediatek/mt7601u.bin.zst` on some architectures) |
| `iw` | `nl80211` wireless configuration and diagnostics (`iw dev`, `iw dev wlan0 link`) |
| `wireless-tools` | Legacy `iwconfig`/`iwlist` utilities for older drivers |
| `wpa_supplicant` | WPA/WPA2/WPA3 supplicant plus `wpa_passphrase` and `wpa_cli` |
| `wpa_supplicant-openrc` | OpenRC init script `/etc/init.d/wpa_supplicant` and `/etc/conf.d/wpa_supplicant` |

If you use a USB dongle, also ensure USB hotplug device nodes are populated (Alpine systems using `eudev` need the `udev` service running; see [Alpine Wiki — Eudev](https://wiki.alpinelinux.org/wiki/Eudev)). Replug the adapter or reboot after installing firmware so the kernel can load it.

### 4. Load the kernel module and check the interface

```sh
dmesg | grep -iE 'mt7601u|firmware|wlan'
lsmod | grep -E 'mt7601u|mt76'
modprobe mt7601u          # only if the module was not loaded automatically
ip link
```

Depending on the chipset you may need `mt7601u`, `mt76x0u`, or `mt76` instead. On a working detection, `ip link` shows a wireless interface such as `wlan0` (illustrative — yours might be `wlan1` if another wireless interface exists). Unblock it if a hardware/rfkill switch is active:

```sh
rfkill unblock wifi       # if rfkill is installed and lists a blocked device
ip link set wlan0 up
```

### 5. Create the wpa_supplicant configuration

Use `wpa_passphrase` from the Alpine User Handbook to store the PSK as a hashed 256-bit key rather than a plaintext password:

```sh
mkdir -p /etc/wpa_supplicant
wpa_passphrase "YourNetworkName" "YourPassword" > /etc/wpa_supplicant/wpa_supplicant.conf
chmod 600 /etc/wpa_supplicant/wpa_supplicant.conf
```

That command writes a `network={ ... }` block containing `ssid`, `psk` (hex), and a commented plaintext `#psk=` line. Remove the commented `#psk=` line for hygiene, and add the control socket and key management settings so the file matches the Handbook's example:

```conf
ctrl_interface=/var/run/wpa_supplicant
ctrl_interface_group=wheel
update_config=1
network={
    ssid="YourNetworkName"
    psk=<generated_hex_psk>
    key_mgmt=WPA-PSK
}
```

Replace `<generated_hex_psk>` with the `psk=` value produced by `wpa_passphrase`, and `YourNetworkName` with your SSID. For a hidden network, add `scan_ssid=1` inside `network={ ... }` (as noted in the Alpine Wiki Wi-Fi page). Protect this file with mode `0600` and root ownership since it grants network access.

### 6. Test the connection manually

Run `wpa_supplicant` in the foreground first so you can see authentication messages (press `Ctrl+C` when done):

```sh
wpa_supplicant -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf
```

When the handshake completes (in another terminal, `wpa_cli -i wlan0 status` reports `wpa_state=COMPLETED`), start it in the background and request an IP address:

```sh
wpa_supplicant -B -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf
udhcpc -i wlan0
```

`udhcpc` is BusyBox's DHCP client used by Alpine's networking scripts. Verify connectivity:

```sh
ip addr show wlan0
ip route
ping -c 3 1.1.1.1
```

Substitute your real interface name for `wlan0` throughout. No live Alpine session was available on this host, so the above are documented commands rather than captured output.

### 7. Make the connection persistent at boot

**Method A — Alpine User Handbook (`/etc/network/interfaces` + `networking` service).** First stop any manually started `wpa_supplicant` process (`killall wpa_supplicant`), then edit `/etc/network/interfaces`:

```text
auto lo
iface lo inet loopback

auto wlan0
iface wlan0 inet dhcp
    pre-up wpa_supplicant -B -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf
    post-down killall -q wpa_supplicant
```

Enable and start the networking service at boot as shown in the Handbook:

```sh
rc-update add networking boot
rc-service networking start
```

**Method B — `wpa_supplicant` OpenRC service.** Set the interface in `/etc/conf.d/wpa_supplicant` (as generated by Alpine's `setup-interfaces`):

```sh
printf 'wpa_supplicant_args="-i wlan0"\n' > /etc/conf.d/wpa_supplicant
rc-update add wpa_supplicant boot
rc-service wpa_supplicant start
```

and configure `auto wlan0` / `iface wlan0 inet dhcp` in `/etc/network/interfaces` (without the `pre-up` hook), then `rc-update add networking boot`. Use **either** Method A or Method B, not both.

For an easier interactive route during installation, Alpine's `setup-alpine` / `setup-interfaces` scripts can prompt for SSID and passphrase and write these files for you; the Handbook notes that `setup-alpine`'s wireless support is limited for complex cases.

## Configuration examples

**Multiple networks** — add another `network={ ... }` block to `/etc/wpa_supplicant/wpa_supplicant.conf`; `wpa_supplicant` will associate with whichever visible network has the highest priority (or set `priority=` explicitly):

```conf
network={
    ssid="HomeNetwork"
    psk=<generated_hex_psk>
    key_mgmt=WPA-PSK
    priority=2
}
network={
    ssid="OfficeNetwork"
    psk=<another_generated_hex_psk>
    key_mgmt=WPA-PSK
    priority=1
}
```

**Static IP instead of DHCP** — replace `iface wlan0 inet dhcp` in `/etc/network/interfaces` with `iface wlan0 inet static` plus `address`, `netmask`, and `gateway` (see the Handbook's Static IP section), and configure DNS in `/etc/resolv.conf` or with `setup-dns`.

**WPA3 / SAE networks** — use `wpa_passphrase` with `key_mgmt=SAE` in `network={ ... }`; check `wpa_supplicant -v` to confirm your Alpine version supports WPA3 (v3.25 ships `wpa_supplicant 2.12.2`).

## Verification

```sh
ip link show wlan0                 # interface exists and is UP
iw dev wlan0 link                  # shows "Connected to <BSSID>" and signal (illustrative)
wpa_cli -i wlan0 status            # wpa_state=COMPLETED, ssid=..., key_mgmt=WPA-PSK
ip -4 addr show wlan0              # has an IPv4 address from DHCP
ip route                           # default route via your gateway
ping -c 3 1.1.1.1                  # external connectivity
rc-service wpa_supplicant status   # if using OpenRC service method
rc-service networking status       # if using /etc/network/interfaces method
```

Reboot and confirm the WiFi comes back automatically when using one of the persistent methods.

## Troubleshooting

**`dmesg` shows `Direct firmware load for mt7601u.bin failed with error -2`** — install `linux-firmware-mediatek` (which supplies `mt7601u.bin.zst`), then unplug and replug the dongle or reboot so the driver retries the firmware load.

**No `wlan0` in `ip link`** — check `lsusb` to confirm the adapter is detected, verify which kernel module covers your chipset (`mt7601u`, `mt76x0u`, `mt76`), and load it with `modprobe <module>`. For USB dongles, confirm `/dev/bus/usb` entries exist (eudev/udev hotplug).

**`wpa_supplicant: No wireless interfaces found`** — the `-i` interface name is wrong; list real names with `iw dev` or `ip link` and update `/etc/conf.d/wpa_supplicant` or `/etc/network/interfaces`.

**`wpa_state=SCANNING` or authentication failures** — verify the SSID is case-sensitive, the password is correct, and `key_mgmt` matches the network (WPA-PSK for WPA2-Personal, SAE for WPA3-Personal). Run `wpa_supplicant` without `-B` to read live handshake logs, or use `wpa_cli -i wlan0 status` and `dmesg | tail`.

**Interface associates but has no IP address** — run `udhcpc -i wlan0` manually; check that `auto wlan0` and `iface wlan0 inet dhcp` are present in `/etc/network/interfaces` and that `rc-service networking status` is up.

**`sudo: not found`** — Alpine does not install `sudo` by default. Run administrative commands as `root`, or install `doas` and configure `/etc/doas.d/doas.conf` (the original guide's `sudo dmesg` line does not work on a default Alpine install).

**Two `wpa_supplicant` processes / conflicting settings** — Method A (`pre-up` hook) and Method B (OpenRC service) both start `wpa_supplicant`. Stop one with `killall wpa_supplicant` or `rc-service wpa_supplicant stop` and keep only one configuration method.

**`wpa_supplicant` refuses to start as root after upgrading** — Alpine's init script warns that `command_user` defaults to `root:root` for compatibility and will default to the dedicated `wpa_supplicant` user in a future release; set `command_user=wpa_supplicant:wpa_supplicant` in `/etc/conf.d/wpa_supplicant` if your version supports it, and ensure `/var/run/wpa_supplicant` permissions are correct.

## Security considerations

- **Never leave a plaintext passphrase in `wpa_supplicant.conf`.** Use `wpa_passphrase` to generate the hex PSK, delete the commented `#psk=` line it adds, and set `chmod 600` on the file. Anyone who reads it can join the network.
- **Do not put credentials in world-readable backups, dotfiles committed to git, or public forum posts.** Redact the PSK when sharing configuration for troubleshooting.
- **Restrict `ctrl_interface_group`.** The Handbook example uses `ctrl_interface_group=wheel`: any member of that group can control `wpa_supplicant` via `wpa_cli`, including scanning and changing networks. Use a dedicated group or omit it on single-user systems.
- **Prefer WPA2/WPA3 (AES/CCMP)** and avoid WEP or WPA-TKIP; `key_mgmt=WPA-PSK` (WPA2-Personal) or `SAE` (WPA3-Personal) is recommended over legacy settings.
- **Set `command_user=wpa_supplicant:wpa_supplicant`** in `/etc/conf.d/wpa_supplicant` where supported so the daemon does not run as root; Alpine's OpenRC script notes this will become the default in a future release.
- **Use `lbu commit` on diskless/data-mode installs** after editing `/etc/wpa_supplicant/wpa_supplicant.conf` or `/etc/network/interfaces`, otherwise configuration changes are lost on reboot.

## Conclusion

On Alpine Linux, WiFi works once the chipset's kernel driver and firmware (for MT7601U: `mt7601u` plus `linux-firmware-mediatek`), `wpa_supplicant` with its OpenRC subpackage, and a DHCP client are in place. Generate `/etc/wpa_supplicant/wpa_supplicant.conf` with `wpa_passphrase`, test with foreground `wpa_supplicant` + `udhcpc -i wlan0`, then make it persistent with either the Handbook's `/etc/network/interfaces` hooks or the `wpa_supplicant` OpenRC service. Remember to use `lbu commit` on RAM-based Alpine installs, and guard the PSK file with mode `0600`.

## Official references

- [Alpine User Handbook — Manual Installation: Configure Wireless Networking](https://docs.alpinelinux.org/manual.html#configure-wireless-networking) and [Standard Installation (`setup-alpine`)](https://docs.alpinelinux.org/setup-alpine.html).
- [Alpine User Handbook — Working with OpenRC](https://docs.alpinelinux.org/openrc.html).
- [Alpine Linux package index — `wpa_supplicant-openrc`](https://pkgs.alpinelinux.org/package/v3.25/main/x86_64/wpa_supplicant-openrc), [`linux-firmware-mediatek`](https://pkgs.alpinelinux.org/package/v3.25/main/x86_64/linux-firmware-mediatek), and [`iw`](https://pkgs.alpinelinux.org/package/v3.25/main/x86_64/iw).
- [Alpine aports — `wpa_supplicant.initd` and `wpa_supplicant.confd`](https://github.com/alpinelinux/aports/tree/master/main/wpa_supplicant).
- [Alpine Wiki — Wi-Fi](https://wiki.alpinelinux.org/wiki/Wi-Fi) and [Eudev](https://wiki.alpinelinux.org/wiki/Eudev).
- [wpa_supplicant upstream project (w1.fi)](https://w1.fi/wpa_supplicant/).
