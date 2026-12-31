---
title: Build libmount and mount from Source on Linux
date: 2026-03-18T16:06:36+01:00
tags:
  - Hardware
  - building-from-source
categories:
  - Development
draft: false
summary: Guide to building libmount and mount from source. Covers util-linux
  compilation, library linking, and fixing version mismatches.
keywords:
  - build libmount
  - compile mount
  - util-linux source
  - library mismatch fix
slug: build-libmount-from-source
description: Learn how to build libmount and mount from source on Linux. Fix
  library mismatches and rebuild util-linux.
---

`libmount` is the util-linux library that parses `/etc/fstab`, reads `/proc/self/mountinfo`, tracks mount options, and performs the actual `mount(2)` and `umount(2)` system calls. The `mount(8)` command is a relatively thin front end linked against `libmount.so.1`, which is why a mismatch between the two produces confusing failures such as `mount: /etc/fstab: parse error`, `undefined symbol`, or a refusal to recognise options that the kernel supports. On a healthy **Void Linux** system both files come from the same `util-linux` package, so compiling them yourself is a recovery technique rather than routine maintenance. It becomes useful when a manually copied library, a binary from another distribution, or a botched manual installation has left `/usr/bin/mount` and `/usr/lib/libmount.so.1` out of sync.

## Diagnose the mismatch before reaching for a compiler

Start by establishing what is actually installed and which library the running `mount` resolves to:

```bash
mount --version
ldd /usr/bin/mount
ls -l /usr/lib/libmount*
xbps-query -f util-linux | grep -E 'bin/mount|libmount'
xbps-pkgdb -a
```

Compare the `mount` version with the `libmount.so.1` symlink target and with the version XBPS believes it installed. Also check `ls -l /usr/bin/mount` and `xbps-alternatives -l`, because on some setups a busybox applet or an alternatives symlink can sit in front of the util-linux binary; overwriting the file behind that symlink will not change what runs. Look in `/usr/local/lib` and `/usr/lib` for stray `libmount.so.*` files that XBPS does not own — `xbps-query -o /usr/lib/libmount.so.1` will tell you whether the path belongs to a package.

If the `util-linux` package itself is intact, the clean fix is far safer than a source build:

```bash
sudo xbps-install -Sf util-linux
sudo xbps-reconfigure -f util-linux
```

A full `sudo xbps-install -Syu` also pulls in any glibc or kernel-interface updates that the util-linux build expects. Void's glibc does not rely on `ldconfig` the way Debian-based distributions do, so libraries are found through the linker's configured search paths and the symlinks present in `/usr/lib`; a missing or mispointed `libmount.so.1` symlink is enough to break `mount` without anything being deleted.

## Prerequisites and obtaining the util-linux source

Compiling requires a C toolchain, GNU make, autotools, `pkg-config`, and gettext development files. Void splits development headers into separate `-devel` packages, so install the build group explicitly:

```bash
sudo xbps-install -Sy base-devel pkg-config gettext-devel
```

You may also see advice to install `util-linux-devel` for libblkid headers. That package is only needed if you intend to link against the *system* libblkid; the build described below compiles libblkid from the same util-linux source tree, which is useful precisely when the installed util-linux package is broken and its `-devel` subpackage cannot be installed cleanly. XBPS itself does not depend on `libmount`, so package installation normally remains usable even when `mount` is failing.

Download a release tarball from [kernel.org's util-linux directory](https://www.kernel.org/pub/linux/utils/util-linux/), unpack it, and change into the source tree:

```bash
wget https://www.kernel.org/pub/linux/utils/util-linux/v2.41/util-linux-2.41.tar.xz
tar xf util-linux-2.41.tar.xz
cd util-linux-2.41
```

Pick a release compatible with the glibc version in your Void installation. A very recent util-linux release built on an older glibc will fail at link time with `GLIBC_2.xx not found` errors; in that case update Void first or choose an earlier util-linux version. The release directory also publishes `.tar.xz.asc` signatures if you want to verify the archive before compiling.

## Configure a minimal libmount and mount build

`--disable-all-programs` turns off every util-linux component by default, including the internal libraries, so you must explicitly re-enable the whole dependency chain: `mount` requires `libmount`, and `libmount` requires `libblkid`. Leaving out `--enable-libblkid` is the most common reason this configure line fails:

```bash
./configure --prefix=/usr \
  --disable-all-programs \
  --enable-libblkid \
  --enable-libmount \
  --enable-mount \
  --disable-asciidoc
```

`--prefix=/usr` matches Void's filesystem layout so that the resulting binaries and shared libraries land in `/usr/bin` and `/usr/lib`. `--disable-asciidoc` avoids pulling in documentation generators that are irrelevant to a recovery build. Read the configure summary before compiling and confirm that `libblkid`, `libmount`, and `mount` are all reported as enabled; if `libmount` says it is disabled because `libblkid` is missing, you have not enabled the full chain. Then compile:

```bash
make -j$(nproc)
```

On machines with little memory, `make -j2` is safer than one job per CPU core, since util-linux compilation can otherwise trigger the OOM killer.

## Stage and test the build without touching the system

Never run `sudo make install` first. Install into a staging directory with `DESTDIR`, which prefixes every installed path without changing the compiled `/usr` prefix:

```bash
make DESTDIR="$HOME/mount-test" install
find "$HOME/mount-test" -type f -o -type l | sort
```

You will find the new binary at `$HOME/mount-test/usr/bin/mount` and the libraries under `$HOME/mount-test/usr/lib`. Because the binary was compiled with `--prefix=/usr`, its dynamic linker search path points at `/usr/lib`, not at the staging directory. Simply running `ldd "$HOME/mount-test/usr/bin/mount"` will therefore show your *system* libmount, not the newly built one. Point the loader at the staged tree to inspect the real linkage:

```bash
LD_LIBRARY_PATH="$HOME/mount-test/usr/lib" ldd "$HOME/mount-test/usr/bin/mount"
LD_LIBRARY_PATH="$HOME/mount-test/usr/lib" "$HOME/mount-test/usr/bin/mount" --version
```

Running the staged `mount` with no arguments is a useful non-destructive smoke test: it reads `/proc/self/mountinfo` and prints the current mount table without modifying anything. For a slightly deeper test as root, create two directories under `/tmp` and try a bind mount with the staged binary, passing the environment through `sudo env` because `sudo` strips `LD_LIBRARY_PATH` by default:

```bash
mkdir -p /tmp/mnt-src /tmp/mnt-dst
sudo env LD_LIBRARY_PATH="$HOME/mount-test/usr/lib" \
  "$HOME/mount-test/usr/bin/mount" --bind /tmp/mnt-src /tmp/mnt-dst
sudo env LD_LIBRARY_PATH="$HOME/mount-test/usr/lib" \
  "$HOME/mount-test/usr/bin/mount" /tmp/mnt-dst
```

The second command unmounts the bind mount (`mount` with a single directory argument calls `umount`). If the staged binary reports the expected version, links against `$HOME/mount-test/usr/lib/libmount.so.1`, and reads and unmounts cleanly, you have a working replacement.

## Installing system-wide and verifying the result

Be aware that `sudo make install` overwrites files tracked by XBPS, including `/usr/bin/mount` and `/usr/lib/libmount.so.*`, without updating the package database. That is why reinstalling the distribution package with `sudo xbps-install -Sf util-linux` is always preferable. Reserve the source installation for situations where the packaged build cannot be obtained or will not run, and afterwards confirm consistency with `mount --version`, `ldd /usr/bin/mount`, and `xbps-pkgdb -a`.

As an emergency measure to regain a usable shell before you can reinstall the package, `LD_LIBRARY_PATH` or `LD_PRELOAD` can force the dynamic loader to pick a specific library for one command:

```bash
export LD_LIBRARY_PATH=/usr/local/lib:/usr/lib
LD_PRELOAD=/usr/lib/libmount.so.1 mount
```

Keep these overrides scoped to the recovery session. Adding them to `/etc/profile` hides the underlying library mismatch and can break other programs that expect a different `libmount` ABI. If you need to run `xbps-install` under an override, use `sudo env LD_LIBRARY_PATH=... xbps-install -Sf util-linux` so the variable survives `sudo`.

## Troubleshooting the build and the result

If `configure` stops on a missing `libblkid`, add `--enable-libblkid` and rerun it. If compilation ends with `undefined reference` errors or a `GLIBC_2.xx not found` message at runtime, the source release is newer than Void's libc; update the system or select an older util-linux release. If `mount` works from the staging directory but fails after `sudo make install`, check the symlink chain with `ls -l /usr/lib/libmount*` and confirm that `libmount.so.1` points to the newly installed `libmount.so.1.x.y` rather than a stale file. A `wrong fs type, bad option` error on a previously working `/etc/fstab` usually means the `mount` binary and `libmount` library still come from different releases.

## Reference material

The [util-linux releases index](https://www.kernel.org/pub/linux/utils/util-linux/) hosts the source tarballs, while the [Void Linux Handbook](https://docs.voidlinux.org/xbps/index.html) and [xbps-pkgdb(1)](https://man.voidlinux.org/xbps-pkgdb.1) explain how to verify and repair package-owned files after manual intervention.
