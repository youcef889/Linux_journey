---
title: Install Bliss OS on Linux with GRUB (No USB Needed)
slug: install-bliss-os-linux
description: Install Bliss OS on Linux without a USB drive or repartitioning.
  GApps vs FOSS, GRUB entries, root access and boot loop fixes.
summary: Install Bliss OS on Linux without a USB drive or repartitioning.
  GApps vs FOSS, GRUB entries, root access and boot loop fixes.
date: 2025-08-17T11:48:21+01:00
lastmod: 2026-12-25
tags:
  - android-x86
  - bliss-os
  - grub
  - Kernel
categories:
  - Android
  - Operating Systems
draft: false
robots: index, follow
keywords:
  - bliss os install linux
  - bliss os grub manual install
  - android x86 linux grub boot
  - bliss os without usb linux
  - bliss os foss vs gapps
  - bliss os root
  - android on pc linux
---

<!-- Complements the theme's Article JSON-LD with the article image and publisher. -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebPage",
  "url": "https://linuxjourney.blog/tutorials/install-bliss-os-linux/",
  "name": "Install Bliss OS on Linux with GRUB (No USB Needed)",
  "primaryImageOfPage": {
    "@type": "ImageObject",
    "url": "https://linuxjourney.blog/tutorials/install-bliss-os-linux/featured.jpg",
    "width": 1366,
    "height": 768
  },
  "publisher": {
    "@type": "Organization",
    "name": "My Linux Journey",
    "url": "https://linuxjourney.blog/"
  }
}
</script>

Bliss OS can be installed on an x86_64 Linux PC directly from its ISO, without a USB drive or repartitioning. This guide walks through downloading the right build, copying the boot files, adding GRUB entries, and fixing the most common boot problems.

{{< figure default=true src="mpv-shot0002.jpg" alt="Bliss OS running on a Linux PC after manual GRUB installation" caption="Bliss OS running on Linux after a successful manual GRUB installation" loading="eager" width="1366" height="768" >}}

{{< alert >}}
**Status (December 2026):** BlissLabs [paused public ISO releases](https://blissos.org/status.html) in August 2026. The builds on SourceForge are archives: they get no updates or official support, and will not upgrade to the next Bliss OS.
{{< /alert >}}

**Quick steps:** download the ISO → copy the boot files to `/blissos` → create the data folder → add the GRUB entries → update GRUB and reboot.

## What is Bliss OS?

Bliss OS is an Android-x86 based operating system designed to run natively on PCs and laptops. Unlike an emulator such as Android Studio AVD or Genymotion, it boots directly from your GRUB menu and runs Android on bare metal, without virtualization overhead.

It is built on top of the Android-x86 project and maintained by the BlissLabs team. You can use it to run Android apps on your PC, test apps in a real Android environment, or try Android on desktop hardware.

**Why install Bliss OS manually instead of using a USB?**
With the manual GRUB method, you extract the ISO to a directory on your existing filesystem and add a GRUB entry: no repartitioning and no USB drive.

{{< alert >}}
**Warning:** Not all apps will work smoothly on Bliss OS. Apps that rely on sensors (GPS, gyroscope) or Widevine DRM (Netflix, Disney+) may not function correctly.
{{< /alert >}}

---

## Step 1 — Download the ISO

Go to the official download page: [BlissOS-x86 on SourceForge](https://sourceforge.net/projects/blissos-x86/files/Official/)

### Choosing the Right Bliss OS Version

| Version | Android Version | API Level |
|---|---|---|
| **BlissOS 17** | Android 14 | 34 |
| **BlissOS 16** | Android 13 | 33 |
| **BlissOS 15** | Android 12L | 32 |
| **BlissOS 14** | Android 11 | 30 |

This guide uses **BlissOS 16** (Android 13). The v20.2 alpha builds are not a good choice for daily use.

### GApps vs FOSS — Which Variant to Download?

| Feature | GApps Variant | FOSS Variant |
|---|---|---|
| **Google Play Store** | ✅ Pre-installed | ❌ Not included |
| **Google Services** | ✅ Play Services, GMS | ❌ |
| **Open-Source Focus** | ❌ Includes proprietary apps | ✅ No Google apps |
| **Alternative Stores** | ❌ Play Store is primary | ✅ F-Droid, Aurora Store |
| **MicroG Support** | ❌ | ⚠️ Optional / user-installed |
| **Privacy** | 🔻 Lower (Google telemetry) | 🔺 Higher (no Google services) |

#### GApps Variant
Includes the Google Play Store and Google Mobile Services (GMS). Needed for apps that depend on Google APIs.

**Best for:** users who rely on the Google ecosystem.

Look for filenames labeled `gapps`.

#### FOSS Variant
Ships without proprietary Google apps and uses open-source app stores such as [F-Droid](https://f-droid.org/) and [Aurora Store](https://auroraoss.com/).

**Best for:** privacy-focused users.

Look for filenames labeled `foss` or `vanilla`.

---

For this guide I use the GApps variant: `Bliss-Go-v16.9.7-x86_64-OFFICIAL-gapps-20241012.iso`

---

## Step 2 — Requirements

Before starting, make sure you have:

- A Linux system with **x86_64** architecture
- At least **4 GB of RAM** (8 GB recommended)
- **GRUB 2** as your bootloader
- **p7zip** installed (`sudo apt install p7zip-full` on Debian/Ubuntu, `sudo xbps-install p7zip` on Void Linux)
- An **ext4** filesystem for `/blissos`. On Btrfs, XFS or ZFS, Bliss OS may stop at `Detecting Android-x86...`, and a `data.img` file does not fix this
- **Secure Boot** disabled if your system refuses to load the Android kernel

---

## Step 3 — Extract the ISO and Set Up the Directory

**1. Create the Bliss OS directory at the root of your filesystem:**

```bash
sudo mkdir /blissos
```

**2. Extract the ISO into a temporary folder:**

```bash
7z x Bliss-Go-v16.9.7-x86_64-OFFICIAL-gapps-20241012.iso -oblissos-iso
```

**3. Copy the boot files to /blissos:**

```bash
cd blissos-iso
ls
sudo cp initrd.img kernel system.efs /blissos/
```

These three files are what Bliss OS needs to boot:

- `kernel` — the Android-x86 Linux kernel
- `initrd.img` — the initial RAM disk that loads the Android environment
- `system.efs` — the Android system image (some builds name it `system.sfs`; if `ls` shows that name, copy it instead)

**4. Create the data directory:**

```bash
sudo mkdir /blissos/data
```

This folder stores your apps, settings and user data. If you get a boot loop, use a `data.img` file instead (see [Troubleshooting](#troubleshooting)).

---

## Step 4 — Add the GRUB Menu Entry

Open `/etc/grub.d/40_custom` with a text editor as root:

```bash
sudo nano /etc/grub.d/40_custom
```

Add the following entries at the bottom of the file:

```
menuentry "BlissOS (Default) w/ FFMPEG" {
    set SOURCE_NAME="blissos"
    search --set=root --file /$SOURCE_NAME/kernel
    linux /$SOURCE_NAME/kernel FFMPEG_CODEC=1 FFMPEG_PREFER_C2=1 quiet root=/dev/ram0 SRC=/$SOURCE_NAME
    initrd /$SOURCE_NAME/initrd.img
}

menuentry "BlissOS (Intel GPU) w/ FFMPEG" {
    set SOURCE_NAME="blissos"
    search --set=root --file /$SOURCE_NAME/kernel
    linux /$SOURCE_NAME/kernel HWC=drm_minigbm_celadon GRALLOC=minigbm FFMPEG_CODEC=1 FFMPEG_PREFER_C2=1 quiet root=/dev/ram0 SRC=/$SOURCE_NAME
    initrd /$SOURCE_NAME/initrd.img
}

menuentry "BlissOS PC-Mode (Default)" {
    set SOURCE_NAME="blissos"
    search --set=root --file /$SOURCE_NAME/kernel
    linux /$SOURCE_NAME/kernel PC_MODE=1 quiet root=/dev/ram0 SRC=/$SOURCE_NAME
    initrd /$SOURCE_NAME/initrd.img
}

menuentry "BlissOS PC-Mode (Intel GPU)" {
    set SOURCE_NAME="blissos"
    search --set=root --file /$SOURCE_NAME/kernel
    linux /$SOURCE_NAME/kernel PC_MODE=1 HWC=drm_minigbm_celadon GRALLOC=minigbm FFMPEG_CODEC=1 FFMPEG_PREFER_C2=1 quiet root=/dev/ram0 SRC=/$SOURCE_NAME
    initrd /$SOURCE_NAME/initrd.img
}
```

### What Do These Kernel Parameters Mean?

| Parameter | What It Does |
|---|---|
| `SRC=/blissos` | Tells Android-x86 where to find its system files |
| `root=/dev/ram0` | Boots Android from the RAM disk |
| `FFMPEG_CODEC=1` | Enables FFmpeg media codecs |
| `FFMPEG_PREFER_C2=1` | Prefers the Codec 2.0 FFmpeg codecs |
| `HWC=drm_minigbm_celadon` | Selects the Hardware Composer for Intel GPUs |
| `GRALLOC=minigbm` | Selects the minigbm graphics memory allocator |
| `PC_MODE=1` | Enables PC-style behavior |
| `quiet` | Hides most kernel boot messages |

**Which entry should you use?**

- **Default entries** — try these first on AMD/NVIDIA systems or if you are unsure
- **Intel GPU entries** — use these with Intel integrated graphics
- **PC-Mode** — closer to a desktop experience

---

## Step 5 — Update GRUB and Reboot

**Update your GRUB configuration with the command for your distribution:**

```bash
# Debian, Ubuntu, Linux Mint
sudo update-grub

# Void, Arch
sudo grub-mkconfig -o /boot/grub/grub.cfg

# Fedora (only if /blissos is on ext4)
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

**Check that the four entries were added** (on Fedora, use `/boot/grub2/grub.cfg`):

```bash
sudo grep -n "BlissOS" /boot/grub/grub.cfg
```

**Reboot your system:**

```bash
sudo reboot
```

At the GRUB menu, select your preferred Bliss OS entry. The first boot can take a few minutes. You will then go through the Android setup wizard. With the GApps variant, sign in to your Google account to access the Play Store.

---

## Is Bliss OS Rooted?

Some BlissOS 16 builds include **KernelSU**. Open the KernelSU app and grant root only to apps you trust.

Root access has been [reported broken](https://github.com/BlissRoms-x86/support/issues/99) on the v16.9.7 GApps build of September 2024, while v16.9.6 worked for that user. This guide uses a later v16.9.7 build (October 2024), so check that root works before relying on it.

---

## Troubleshooting

### Stuck at `Detecting Android-x86...`

The Bliss OS kernel probably cannot read the filesystem that holds `/blissos`. Put the `/blissos` folder on an ext4 partition.

### Black screen after selecting Bliss OS in GRUB

- Try the **Intel GPU** entry if you have Intel integrated graphics
- Add `nomodeset` before `quiet` on the `linux` line, then update GRUB
- Make sure `kernel`, `initrd.img` and `system.efs` are all in `/blissos/`

### Boot loop (keeps restarting Android)

Replace the data folder with a disk image. **This erases any Android data in the folder.**

```bash
sudo rm -r /blissos/data
sudo truncate -s 8G /blissos/data.img
sudo mkfs.ext4 -F /blissos/data.img
```

**Folder or image file?**

- **`data` folder (recommended on ext4):** uses the free space on your partition.
- **`data.img` file:** a virtual disk with a fixed maximum size (8 GB here). Use it if the folder causes a boot loop. It takes real disk space only as data is written.

Use one or the other. Never put `data.img` inside the `data` folder.

### GRUB does not show the Bliss OS entries

Make sure `/etc/grub.d/40_custom` is executable, then run your GRUB update command from Step 5 again:

```bash
sudo chmod +x /etc/grub.d/40_custom
```

### Touchpad / mouse not working inside Bliss OS

Try adding `INPUT_FIXES=1` to the `linux` line in your GRUB entry.

### Apps crashing or not installing

Some apps don't support x86 devices. Try [Aurora Store](https://auroraoss.com/) or sideload with ADB using our [Advanced ADB Shell Commands for Android Devices](/tutorials/adb-shell-commands-android/) guide.

---

## Verify It's Working

Once Bliss OS boots, check the following:

1. **Display** — the screen should use your native resolution.
2. **Network** — open the browser and load a webpage.
3. **Google Play** (GApps variant) — sign in and install a test app.
4. **Video playback** — play a YouTube video and check that it runs smoothly.

**Related:** need to move APKs or files between your Linux host and an Android device? See [Mount Android Phone on Linux - File Transfer Guide](/tutorials/mount-android-phone-linux/).

---

## How to Uninstall Bliss OS

Remove the Bliss OS entries from `/etc/grub.d/40_custom`, update GRUB, then delete the folder. **This erases your Android data.**

```bash
sudo rm -r /blissos
```

---

## Summary

You now have Bliss OS on your Linux PC without a USB drive or repartitioning. You copied the boot files to `/blissos`, created a data folder for persistent storage and added GRUB entries for your hardware.

If you run into issues not covered here, the [BlissOS 16.x XDA thread](https://forum.xda-developers.com/t/bliss-os-x86_64-v2-for-pcs-16-x-development-beta-builds.4608697/) and the official [BlissOS Telegram group](https://t.me/BlissROMs) are good places to get help.
