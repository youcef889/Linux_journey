---
title: Linux System Information Commands - Complete Reference
date: 2026-03-18T16:06:37+01:00
tags:
  - Sysadmin
  - Shell
  - hardware
categories:
  - Linux Administration
draft: false
summary: Complete reference for Linux system information commands. Learn to use
  lscpu, free, df, lsblk, lspci, ip, and other tools for monitoring.
keywords:
  - linux system commands
  - check cpu linux
  - check ram linux
  - system monitoring
  - linux hardware info
slug: linux-system-info-commands
description: Comprehensive list of Linux commands to get system information.
  Covers CPU, RAM, disk, GPU, network, and hardware info tools.
---

Linux exposes an enormous amount of information about the running machine through pseudo-filesystems such as `/proc` and `/sys`, and the command-line tools described here are simply friendly readers of those kernel interfaces. Most of them come from a handful of base packages (`procps-ng`, `util-linux`, `coreutils`, `iproute2`, `pciutils`, and `usbutils`), so a fresh installation already has a surprising amount of diagnostic power. Knowing which tool answers which question saves you from scrolling through thousands of raw lines when you only wanted to check a disk, a network interface, or the reason a process is slow.

## Reading the CPU and the load average

Start with `lscpu`, which summarises architecture, vendor, model name, sockets, cores per socket, threads per core, CPU flags, and cache sizes in a compact table. It reads `/proc/cpuinfo` and sysfs and is far easier to interpret than the raw file, although `cat /proc/cpuinfo` is still useful when you want the exact per-core flag list or stepping information. When a build script needs to know how many parallel jobs to launch, `nproc` prints the number of usable processing units, taking cgroup and affinity restrictions into account; this makes it more reliable than counting entries in `/proc/cpuinfo`.

For live behaviour rather than static specifications, use `top` or `htop`. Both show per-process CPU and memory consumption, load averages, and uptime, while `htop` adds scrolling, colour, tree view, and keyboard-driven process management. The three load-average numbers reported by `uptime` and `top` are the exponential moving averages of runnable and uninterruptible tasks over one, five, and fifteen minutes. They are averages per CPU core, not percentages, so a load of 4 on a dual-core machine means the system is heavily oversubscribed, whereas the same number on a sixteen-core server is unremarkable. When you need a historical-looking snapshot from the shell, `vmstat 1 5` prints five one-second samples of runnable and blocked processes, swap activity, I/O, and CPU time split between user, system, idle, and I/O wait.

## Memory: why "free" is rarely the number you want

`free -h` prints total, used, free, shared, buffer/cache, and available memory with human-readable suffixes. The column that matters most for judging pressure is `available`, not `free`: Linux deliberately uses spare RAM to cache file data and will drop those caches instantly when an application needs the space. A machine showing almost no `free` memory after a large file copy is usually healthy, while a low `available` figure combined with growing `si`/`so` columns in `vmstat` indicates genuine swapping. `/proc/meminfo` is the underlying source and contains finer details such as `MemAvailable`, `SwapTotal`, `SReclaimable`, and `Committed_AS`; `grep -E 'MemTotal|MemAvailable|Swap' /proc/meminfo` pulls out the useful lines quickly. For a moving view of per-process memory, press `m` in `htop` or run `ps -eo pid,comm,rss,%mem --sort=-rss | head`.

## Block devices, mount points, and disk usage

These tools answer subtly different questions, and confusing them is a common source of bad conclusions. `lsblk` draws the tree of block devices from kernel sysfs data, showing disks and the partitions or LVM volumes built on top of them. A more informative variant is `lsblk -o NAME,SIZE,TYPE,FSTYPE,UUID,MOUNTPOINT`, which adds filesystem types and UUIDs so you can match a device to an `/etc/fstab` entry. `findmnt` does the complementary job of listing mounted filesystems with their options, and `mount` prints the same information in a denser format.

When you care about capacity, `df -h` reports used and available space per mounted filesystem, and `df -i` reports inode usage. It is entirely possible to run out of inodes on a filesystem full of tiny files while `df -h` still shows plenty of bytes free. To find which directory is consuming space, `du -sh /var/* | sort -h` walks the tree and summarises each subtree; note that `du` counts files by traversal, whereas `df` reads filesystem metadata, so the two totals can disagree when a deleted file is still held open by a running process or when a smaller mount is nested inside a directory. `sudo fdisk -l` displays partition tables including disk labels and partition types, which is helpful when identifying an unmounted drive, but ordinary users do not need root privileges just to inspect mounted capacity.

## Graphics cards and peripheral hardware

`lspci -nn` lists every PCI and PCIe device with its numeric vendor and device IDs, and filtering with `grep -iE 'vga|3d|display'` isolates the GPU. The numeric IDs are especially handy when searching for the correct driver package on a distribution forum, because device names are sometimes abbreviated or misreported. USB peripherals show up in `lsusb`, which is the first command to run when a keyboard, audio interface, or webcam is not detected. For OpenGL details on an X11 or Wayland session with Mesa drivers, `glxinfo -B` (from `mesa-utils` on Void Linux) reports the renderer, OpenGL version, and accelerated video profiles; on NVIDIA hardware with the proprietary driver, `nvidia-smi` reports driver version, GPU utilisation, temperature, and VRAM. Vulkan applications can be inspected with `vulkaninfo --summary` from `vulkan-tools`.

## Network interfaces, routes, and listening sockets

The modern networking suite is `iproute2`. `ip -br address` gives a clean one-line-per-interface view of link state and IPv4/IPv6 addresses, `ip link` shows MAC addresses and operational state, and `ip route` displays the routing table including the default gateway. To see which services are actually accepting connections, `ss -tulnp` lists TCP and UDP listening sockets along with the owning process when run with sufficient privileges. Domain name resolution is configured in `/etc/resolv.conf` on most simple setups, while systems running NetworkManager can be queried with `nmcli device status` and `nmcli general status`. Active connectivity is tested with `ping` for reachability, `traceroute` or `tracepath` for the path taken by packets, and `dig` for DNS records. Legacy `ifconfig` and `netstat` come from `net-tools` and `net-tools` extras respectively; they are still installed on some systems but `ip` and `ss` are the maintained replacements.

## Kernel, distribution, and firmware identity

`uname -a` prints the kernel release, hostname, architecture, and build information in one line, while the much smaller `uname -r` is what you want when matching a kernel module to the running kernel. Distribution identity belongs in `/etc/os-release`, a standard key-value file that scripts can source or parse; `cat /etc/os-release` works on every modern distro regardless of init system. Be aware that `hostnamectl` and `lsb_release` are not universal: `hostnamectl` is part of systemd and will not exist on a plain Void Linux installation, where `hostname` and `/etc/hostname` fill the gap, and `lsb_release` requires the optional `lsb-release` package. `dmesg` dumps the kernel ring buffer and is invaluable for seeing driver probe messages or USB disconnects, although many distributions restrict it to root via the `kernel.dmesg_restrict` sysctl. For deeper hardware inventory, `sudo lshw -short` lists buses and devices, `sudo dmidecode` reads SMBIOS data such as BIOS version and memory slots, and `lsusb` and `lspci` cover the two most common buses.

## All-in-one inspectors and a practical daily check

When you want a single overview instead of a dozen commands, `inxi -Fxz` produces a detailed, colour-coded hardware and system report, while `fastfetch` or `neofetch` produces a short summary suitable for a terminal banner. `glances` is an interactive monitor that combines CPU, memory, disk I/O, network rates, and process lists in one screen. A quick snapshot for bug reports or a first look at an unfamiliar machine can be assembled with `lscpu; free -h; lsblk; df -h; ip -br a; uname -a`. Because that output reveals hostnames, MAC addresses, mount layout, and hardware details, review it before pasting it into a public forum or support ticket.

## Installing missing tools and resolving gaps

If a command returns "command not found", check `command -v lspci` to confirm the shell is looking in the right `PATH`, then install the owning package. On Void Linux, `sudo xbps-install -S pciutils usbutils iproute2 procps-ng htop mesa-utils` covers most of the commands above, and `xbps-query -O /usr/bin/lspci` tells you which package owns a given file. If `dmesg` refuses output, retry with `sudo dmesg` or read `/var/log/messages`. If `glxinfo` fails with an OpenGL error, verify that the appropriate Mesa DRI driver and graphics firmware are installed rather than assuming the GPU is broken. Official documentation worth keeping nearby includes the kernel's `/proc` filesystem guide at <https://www.kernel.org/doc/html/latest/filesystems/proc.html>, the man7 Linux manual pages at <https://man7.org/linux/man-pages/>, and the Void Linux Handbook at <https://docs.voidlinux.org/>.
