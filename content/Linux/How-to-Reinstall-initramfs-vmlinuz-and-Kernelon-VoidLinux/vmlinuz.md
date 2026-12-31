---
description: Complete guide to restore deleted initramfs, vmlinuz, and kernel
  configuration files on Void Linux using a live USB boot and chroot recovery
  method.
categories:
  - Void Linux
  - System Administration
draft: false
summary: Learn step-by-step how to recover your Void Linux system when
  initramfs, vmlinuz, or kernel files are deleted, by booting from a live USB
  and using xbps-install with dracut.
keywords:
  - Void Linux kernel reinstall
  - restore initramfs Void Linux
  - vmlinuz recovery
  - initrd generation Void
  - boot repair guide
slug: "Reinstall-initramfs-vmlinuz-and-Kernel "
date: 2026-04-25
url: /linux/reinstall-initramfs-void-linux/
title: How to Reinstall initramfs, vmlinuz, and Kernel on Void Linux
tags:
  - Kernel
---

A Void Linux `/boot` directory normally contains one set of files per installed kernel series: `vmlinuz-<version>`, `initramfs-<version>.img`, `config-<version>`, and `System.map-<version>`, alongside the GRUB configuration and any UEFI boot files. Deleting those files, or filling `/boot` until an update leaves half-written images behind, makes the machine unbootable even though the rest of the installation is untouched. Recovery is straightforward: boot the Void live ISO, mount your existing root and boot partitions, chroot into the installation, reinstall the versioned kernel package, regenerate the initramfs with dracut, and rebuild the GRUB configuration. The `linux` metapackage only pulls in a versioned `linux<x>.<y>` package; it does not contain the kernel image itself, which is why reinstalling the right versioned package matters.

## Boot the live ISO and find your partitions

Write a Void live ISO matching your architecture and C library (glibc or musl) to a USB stick, boot from it, and open a root terminal. Because the chroot will run binaries from your installed system, matching the architecture and libc prevents confusing dynamic linker errors. Identify the block devices before mounting anything:

```bash
lsblk -f
blkid
```

Note the UUID and filesystem type of your root partition, any separate `/boot` partition, and the EFI System Partition (ESP) if the machine boots in UEFI mode. A typical layout might put root on `/dev/nvme0n1p2`, `/boot` on `/dev/nvme0n1p1`, and the ESP on `/dev/nvme0n1p3`, but `lsblk -f` is the only reliable guide. If root is encrypted with LUKS, open it first with `cryptsetup open /dev/<partition> void-root` and mount `/dev/mapper/void-root`. On Btrfs, pass the correct subvolume with `-o subvol=<name>`; on ZFS, import the pool before mounting its datasets. If you are unsure which partition is root, mount candidates under `/mnt` and look for `/etc/os-release` and `/usr/bin/xbps-install`.

## Mount the installation and enter the chroot

Mount root first, then `/boot` and the ESP inside it, so that kernel and bootloader files are written to the real locations. The ESP is commonly mounted at `/boot/efi` when GRUB shares `/boot`, or at `/boot` itself on some UEFI installs — follow your existing `/etc/fstab` to avoid splitting `/boot` across two devices:

```bash
mount /dev/nvme0n1p2 /mnt
mount /dev/nvme0n1p1 /mnt/boot
mount /dev/nvme0n1p3 /mnt/boot/efi
mount --rbind /dev /mnt/dev
mount --make-rslave /mnt/dev
mount -t proc /proc /mnt/proc
mount --rbind /sys /mnt/sys
mount --make-rslave /mnt/sys
cp /etc/resolv.conf /mnt/etc/resolv.conf
chroot /mnt /bin/bash
```

Recursive bind mounts with `--make-rslave` are safer than plain `--bind` because they prevent mount events from the live environment from propagating into the chroot and make cleanup predictable. Copying `/etc/resolv.conf` gives XBPS DNS access inside the chroot so it can refresh the repository index. If you use a custom `/run` mount or need a clean environment, `env -i HOME=/root TERM=$TERM chroot /mnt /bin/bash -l` avoids leaking live-ISO variables into the target system.

## Reinstall the kernel package and headers

Inside the chroot, check which kernel series XBPS believes is installed. The versioned name is what you need to reinstall:

```bash
xbps-query -l | awk '$2 ~ /^linux[0-9.]/ { print $2 }'
xbps-query -p pkgver linux
```

Then sync the index and force a reinstall of that kernel package and its matching headers, substituting your own series for `linux6.6` in the example:

```bash
xbps-install -S
xbps-install -Sf linux6.6 linux6.6-headers
```

Adding `-f` forces XBPS to unpack and configure the package even if its entry in the package database still looks healthy, which is exactly what you want after files were deleted by hand. If you removed the default `linux` metapackage while running a different series, install `linux-base` or mark `linux` as a manual package as described in the Void Handbook's kernel chapter. Reinstalling `linux` alone only restores the metapackage's dependency metadata, not a deleted `vmlinuz`, so always name the versioned `linux<x>.<y>` package too. XBPS does not link against `libmount`, so package operations normally still work from the chroot even when the installed `mount` binary is missing; if chrooting fails entirely, you can also run `xbps-install -r /mnt -Sf linux6.6` from the live ISO.

## Regenerate the initramfs

Void registers `dracut` as the default initramfs generator through XBPS alternatives and kernel hooks. Reinstalling a kernel package usually triggers those hooks, but you should verify or explicitly regenerate the image anyway. The Void-recommended way is to reconfigure the kernel package, which runs the kernel hooks and regenerates its initramfs:

```bash
xbps-reconfigure -f linux6.6
```

Alternatively, regenerate images for all installed kernels directly with dracut:

```bash
dracut --regenerate-all --force
```

For a single kernel, use `dracut --force --kver <kernel-version>`, where `<kernel-version>` is the directory name under `/lib/modules/`. Inside a chroot, `uname -r` reports the *live ISO's* kernel, not the target system's, so take the version from `/lib/modules/` or from `xbps-query -p pkgver linux6.6` instead. Note that dracut's first positional argument is a kernel version, not an output image path; writing `dracut -f /boot/initramfs-linux.img ...` is a common mistake that fails because the path is not a valid kernel version. Check the result with `ls -lh /boot` and `lsinitrd /boot/initramfs-<kernel-version>.img | head`. If your system uses `mkinitcpio` instead of dracut, `xbps-alternatives -l -g initramfs` shows the configured alternative, and `/etc/default/initramfs-regenerate` can set `INITRAMFS_GENERATOR=mkinitcpio` for the XBPS regeneration trigger.

## Restore GRUB and its menu entries

If `/boot/grub/grub.cfg` was also deleted or still points at old kernel filenames, regenerate it from inside the chroot:

```bash
update-grub
```

`update-grub` is Void's wrapper around `grub-mkconfig -o /boot/grub/grub.cfg`, and it scans `/boot` for `vmlinuz-*` and `initramfs-*` pairs. If the bootloader code itself is missing, reinstall it for your firmware type. On BIOS systems, run `grub-install /dev/<disk>` (for example `grub-install /dev/sda`, the whole disk, not a partition). On UEFI systems, install the EFI GRUB package and register the boot entry:

```bash
xbps-install -S grub-x86_64-efi efibootmgr
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=void
update-grub
```

Kernel command line arguments such as `rd.luks.uuid=...` or `root=UUID=...` come from `/etc/default/grub` (`GRUB_CMDLINE_LINUX_DEFAULT`), so review that file before regenerating the config if your root is encrypted or on a special filesystem. Validate the root UUID against `blkid` to avoid creating a menu entry that cannot find the root device.

## Leave the chroot and test the boot

Exit the chroot and unmount in reverse order so the live USB can be removed safely:

```bash
exit
umount /mnt/dev
umount /mnt/sys
umount /mnt/proc
umount /mnt/boot/efi
umount /mnt/boot
umount /mnt
findmnt /mnt
reboot
```

Once the system boots into Void, confirm the recovery with `uname -r`, `ls -lh /boot`, and `cat /proc/cmdline`. Running `sudo xbps-reconfigure -fa` once settles any packages left in the unpacked `uu` state after the interrupted update, and `sudo xbps-pkgdb -a` audits the package database for lingering inconsistencies.

## When the system still refuses to boot

A `VFS: Unable to mount root fs` kernel panic usually means the initramfs is missing required block or filesystem drivers, or `root=` points at the wrong UUID; check the UUID with `blkid`, inspect the image with `lsinitrd`, and regenerate it after ensuring the relevant kernel modules are installed. A GRUB message such as `error: file '/vmlinuz-...' not found` means the configuration is stale, so boot the live ISO again and run `update-grub` in the chroot. If `/boot` is full, list old kernels with `vkpurge list` and remove obsolete ones with `vkpurge rm <version>`; `vkpurge` removes specific kernel versions and runs the proper hooks rather than deleting kernel packages outright, and `xbps-remove -O` clears stale cached packages. If `xbps-install -S` cannot reach the repositories inside the chroot, re-copy `/etc/resolv.conf` from the live environment and check your network connection. On UEFI machines with Secure Boot enabled, verify the `void` entry with `efibootmgr -v` as well.

## Official documentation

The [Void Linux Handbook's Kernel chapter](https://docs.voidlinux.org/config/kernel.html) documents kernel series, dracut, `xbps-reconfigure`, and `vkpurge`; the [chroot installation guide](https://docs.voidlinux.org/installation/advanced/chroot.html) covers mounts and live-medium recovery; and [dracut(8)](https://man.voidlinux.org/dracut.8) lists all image-generation options.
