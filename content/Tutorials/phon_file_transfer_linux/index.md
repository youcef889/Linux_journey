---
title: Mount Android Phone on Linux - MTP File Transfer Guide
date: 2026-03-18T16:06:38+01:00
tags:
  - Hardware
  - file-transfer
categories:
  - Linux
  - Android
draft: false
summary: Understand MTP and transfer files between an Android phone and Linux using jmtpfs or simple-mtpfs, with package lists for Void, Debian, and Alpine plus troubleshooting.
keywords:
  - android file transfer linux
  - mount phone linux
  - mtp linux
  - adb file transfer
slug: mount-android-phone-linux
description: Learn how MTP works and how to mount an Android phone on Linux with jmtpfs or simple-mtpfs. Includes Void, Debian, and Alpine packages, USB setup, unmounting, and MTP troubleshooting.
---

## Introduction

If you connect an Android phone over USB and see an error such as `fuse: mountpoint /home/youcef/Phone does not exist`, the mount point is only part of the story. Modern Android phones normally expose storage through **MTP (Media Transfer Protocol)** rather than as a standard USB mass-storage disk, so Linux needs an MTP-aware driver before any folder can be mounted.

The original version of this guide started with `mkdir -p ~/Phone && jmtpfs ~/Phone`. That works once MTP is detected, but it skips the prerequisites and gives no way to diagnose `No MTP devices found`. This guide covers the full path: understanding MTP, installing the right packages on Void Linux, Debian/Ubuntu, or Alpine Linux, connecting the phone, mounting and unmounting safely, and fixing the most common failures.

## What you will learn

- What MTP is and why Android phones do not appear as `/dev/sdX` disks.
- Which packages and permissions are needed on Void, Debian/Ubuntu, and Alpine.
- How to verify MTP detection with `mtp-detect` before mounting.
- How to mount and unmount with `jmtpfs` and `simple-mtpfs`.
- How to troubleshoot locked screens, USB modes, unknown VID/PID devices, and FUSE errors.

## Prerequisites

- A Linux system with a USB data cable (charge-only cables will not work).
- An Android phone with **File transfer / MTP** selected in its USB notification and the screen **unlocked**.
- A regular user account with FUSE access; on Void Linux, membership in the `plugdev` group (explained below).
- Root access (`doas` on Void, `sudo` on Debian/Ubuntu, `doas` or root on Alpine) to install packages.

## Explanation of important concepts

**MTP vs USB mass storage.** USB mass storage exposes a raw block device that the host mounts directly (like a USB flash drive). Android does not normally do this because the phone's storage is also in use by the operating system. Instead, MTP negotiates file-level operations over USB: the host asks the device for folders and files, and the device replies. That is why an MTP phone does not show up in `lsblk`, and why you need a userspace FUSE filesystem such as `jmtpfs` or `simple-mtpfs` to make it look like a directory.

**libmtp and device permissions.** `libmtp` is the underlying MTP library. On Void Linux, the `libmtp` package installs `/usr/lib/udev/rules.d/69-libmtp.rules`, which assigns `GROUP="plugdev"` to recognised MTP devices. If your user is not in `plugdev`, detection or mounting can fail even when the cable is fine. Adding a group takes effect after logging out and back in.

**MTP is device-dependent.** Implementations vary between phone vendors and Android versions. If one FUSE client fails, trying the other (`simple-mtpfs` instead of `jmtpfs`) is often the fastest fix.

## Step-by-step implementation

### 1. Install MTP packages

Commands are grouped by distribution — run only the section that matches your system.

**Void Linux** (`doas`; use `sudo` only if you installed and configured it):

```bash
doas xbps-install -S libmtp jmtpfs simple-mtpfs
doas usermod -aG plugdev "$USER"
```

`jmtpfs-0.5_1` and `simple-mtpfs-0.4.0_1` both depend on `libmtp` and `fuse`; `libmtp` provides `/usr/bin/mtp-detect`. Log out and back in after `usermod`.

**Debian / Ubuntu:**

```bash
sudo apt update
sudo apt install libmtp-runtime mtp-tools jmtpfs simple-mtpfs
sudo usermod -aG plugdev "$USER"
```

`libmtp-runtime` installs the udev rules that grant access to the `plugdev` group. Re-login is required after adding the group.

**Alpine Linux** (community repository must be enabled in `/etc/apk/repositories`):

```bash
apk add libmtp libmtp-examples libmtp-udev simple-mtpfs
addgroup "$USER" plugdev
```

Alpine's community repository provides `simple-mtpfs` and `libmtp-examples` (which includes `mtp-detect`); `jmtpfs` is not in Alpine's standard repositories, so use `simple-mtpfs` there. If you use Alpine's `eudev`, plug the adapter in after installing `libmtp-udev` and re-login after `addgroup`.

### 2. Connect the phone and check detection

Plug in the USB cable, unlock the phone, and choose **File transfer (MTP)** when Android asks about the USB connection. Then check what the kernel and libmtp see:

```bash
lsusb
mtp-detect
```

`lsusb` shows the USB vendor and product IDs (for example, `Bus 001 Device 012: ID 04e8:6860 Samsung Electronics Co., Ltd ...`). `mtp-detect` probes for an MTP interface and lists supported devices. It is a diagnostic tool, not the mount command: its "UNKNOWN device" message means `libmtp`'s device table lacks your phone's VID/PID, not necessarily that MTP is broken.

If you only need to browse files in a graphical file manager, `gvfs-mtp` (GNOME/Files) or `kio-extras` (KDE/Dolphin) can mount the phone automatically without a manual FUSE command.

### 3. Create a mount point

```bash
mkdir -p ~/Phone
```

This is the line the original guide was missing. Use an empty directory owned by your user; never mount over a directory that already contains files, since the mount will hide them until unmounted.

### 4. Mount the phone

**With `jmtpfs` (Void, Debian/Ubuntu):**

```bash
jmtpfs ~/Phone
ls ~/Phone
```

**With `simple-mtpfs` (Void, Debian/Ubuntu, Alpine):**

```bash
simple-mtpfs -l          # list detected MTP devices
simple-mtpfs --device 1 ~/Phone
ls ~/Phone
```

`--device 1` selects the first device from `simple-mtpfs -l`. On a successful mount, `ls ~/Phone` typically shows Android's standard top-level folders such as `DCIM`, `Pictures`, `Downloads`, and `Documents`. You can now copy files with `cp`, `rsync`, or your file manager as with any other directory, for example:

```bash
cp ~/Phone/DCIM/Camera/*.jpg ~/Pictures/
```

No phone was attached to the Void machine used to verify the package and udev details above, so no device-specific `mtp-detect` or directory-listing output is fabricated here. Follow the verification commands on your own hardware to capture your real output and screenshots.

### 5. Unmount safely

Always unmount before unplugging so pending writes are flushed:

```bash
fusermount -u ~/Phone          # jmtpfs or simple-mtpfs on most distributions
```

On Alpine or systems where `fusermount3` is provided by FUSE3, use `fusermount3 -u ~/Phone`. Do not use `umount` unless the FUSE mount was configured with standard mount tooling; `fusermount -u` is the portable choice for these clients.

## Configuration examples

**Give `jmtpfs` a predictable mount with `/etc/fstab`** (Void/Debian, adapt the path and UID/GID from `id`):

```text
jmtpfs /home/youcef/Phone fuse nodev,allow_other,rw,user,noauto,noatime,uid=1000,gid=1000 0 0
```

With `user,noauto`, a regular user can run `mount ~/Phone` and `umount ~/Phone` without `doas`, and the phone is not probed at boot. `allow_other` requires `user_allow_other` to be uncommented in `/etc/fuse.conf`; skip it if you do not need other users to access the mount.

**A small helper script** (`~/bin/android-mount`) to avoid typing the folder path each time:

```sh
#!/bin/sh
set -eu
mountpoint="$HOME/Phone"
mkdir -p "$mountpoint"
jmtpfs "$mountpoint"
echo "Android mounted at $mountpoint; unmount with: fusermount -u $mountpoint"
```

Make it executable with `chmod +x ~/bin/android-mount`.

## Verification

```bash
id                         # confirm plugdev appears in groups
lsusb                      # confirm the phone's USB VID/PID is visible
mtp-detect                 # confirm an MTP interface responds
mount | grep -i 'fuse'     # confirm the active FUSE mount
ls ~/Phone                 # confirm DCIM, Pictures, Downloads, etc.
df -h ~/Phone              # confirm the mount is alive
```

After copying files, unmount with `fusermount -u ~/Phone`, wait for the command to return, and only then disconnect the cable.

## Troubleshooting

**`fuse: mountpoint /home/.../Phone does not exist`** — create the directory first with `mkdir -p ~/Phone`, then run the mount command again.

**`No MTP devices found` or `libmtp did not find any devices`** — check that the cable carries data, the phone is unlocked, and **File transfer / MTP** (not "Charging", "PTP", or "MIDI") is selected in Android's USB menu. Re-run `mtp-detect` after switching the mode.

**`cannot access ~/Phone: Input/output error` right after a successful mount** — a known MTP behaviour documented in ArchWiki: Android denies file access while the lock screen is active. Unlock the phone with the cable still connected and retry `ls ~/Phone`.

**`Device 0 (VID=xxxx and PID=xxxx) is UNKNOWN`** — your phone's USB ID is not in `libmtp`'s device table. Update `libmtp` first; if it still fails, try `simple-mtpfs` or `gvfs-mtp`, or add a udev rule matching the VID/PID from `lsusb` with `ENV{ID_MTP_DEVICE}="1"` and `GROUP="plugdev"`, then reload udev rules (`doas udevadm control --reload` on Void).

**`Permission denied` when mounting** — verify `groups` includes `plugdev` (Void/Debian) or the group used by your distro's udev rules, and that you logged out and back in after `usermod`/`addgroup`.

**`jmtpfs` hangs or shows empty folders** — MTP implementations differ by vendor; install and try `simple-mtpfs --device 1 ~/Phone`, or use a graphical client with `gvfs-mtp`. Avoid running two MTP clients against the same phone at once.

**Need to transfer files while ADB is enabled anyway?** See [Advanced ADB Shell Commands for Android Devices](/tutorials/adb-shell-commands-android/) for `adb push` / `adb pull` as an alternative when MTP is unavailable.

## Security considerations

- Only grant udev/`plugdev` access to users you trust on a multi-user machine: MTP gives file-level access to the phone's shared storage.
- Avoid `user_allow_other` in `/etc/fuse.conf` unless other local accounts genuinely need to read the mount; it widens access beyond the mounting user.
- Unmount before unplugging to avoid corrupting files being written.
- When using a public or shared computer, lock your phone immediately after transferring files; MTP access depends on the unlocked device.

## Conclusion

Successful Android file transfer on Linux comes down to three pieces: MTP mode enabled on an unlocked phone, a `libmtp`-based FUSE client (`jmtpfs` or `simple-mtpfs`), and correct user permissions (`plugdev` on Void and Debian). Create `~/Phone`, verify with `mtp-detect`, mount, copy, and unmount with `fusermount -u`. If one client misbehaves, switch to the other — MTP support varies by device.

## Official references

- [ArchWiki — Media Transfer Protocol](https://wiki.archlinux.org/title/MTP) — MTP clients, udev rules, and troubleshooting.
- [libmtp project](https://libmtp.sourceforge.net/) — MTP library and `mtp-detect`.
- [jmtpfs source](https://github.com/JasonFerrara/jmtpfs) and [simple-mtpfs source](https://github.com/phatina/simple-mtpfs/) — FUSE client usage.
- [Alpine Linux package index — simple-mtpfs](https://pkgs.alpinelinux.org/package/v3.20/community/armhf/simple-mtpfs) and [libmtp-examples](https://pkgs.alpinelinux.org/package/v3.20/community/armhf/libmtp-examples).
- [Void Linux Handbook — Users and Groups](https://docs.voidlinux.org/config/users-and-groups.html).
