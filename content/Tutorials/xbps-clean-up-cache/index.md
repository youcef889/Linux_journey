---
title: Clean XBPS Cache on Void Linux - Free Disk Space Safely
slug: xbps-clean-cache-void-linux
description: Learn what the XBPS cache contains and how to clean outdated or
  uninstalled package archives on Void Linux with xbps-remove -O and -OO,
  including dry-run checks and troubleshooting.
summary: Understand what Void Linux stores in /var/cache/xbps and clean it
  safely with xbps-remove -O and -OO, plus how to preview removals and avoid
  deleting package metadata.
date: 2026-03-18T16:06:37+01:00
lastmod: 2026-12-28T08:33:00.000+01:00
tags:
  - xbps
  - Sysadmin
categories:
  - Linux
  - Void Linux
keywords:
  - void linux clean cache
  - xbps remove cache
  - free disk space void linux
draft: false
---

## Introduction

Void Linux's package manager, XBPS, keeps a copy of every binary package it downloads in `/var/cache/xbps/`. Over time this cache can grow to several gigabytes. Cleaning it is safe **if you use the XBPS commands designed for the job** instead of deleting the directory by hand.

The original short version of this guide called `xbps-remove -O` a command that "removes all cached packages". That is not quite accurate, and the difference matters: `-O` removes *outdated* cached packages, while `-OO` also removes cached packages that are no longer installed. This guide explains what is stored where, how to preview exactly what will be deleted, and how to free space without breaking future updates or offline downgrades.

## What you will learn

- What lives in `/var/cache/xbps/` and how it differs from installed packages and the package database.
- How to measure cache size and inspect orphans before changing anything.
- The difference between `xbps-remove -O`, `xbps-remove -OO`, and `xbps-remove -o`.
- How to preview removals with `-n` (dry run) and verify the result.
- What to do when cleanup fails or frees less space than expected.

## Prerequisites

- A Void Linux system using XBPS (glibc or musl).
- Access to an account in the `wheel` group so you can use `doas` (Void's default privilege tool). If your system uses `sudo` instead, substitute `sudo` in the root commands below.
- A little free disk space for XBPS to write its transaction logs.

## Explanation of important concepts

It helps to separate four things that are often confused:

| Location | Contents | Safe to delete? |
| --- | --- | --- |
| `/var/cache/xbps/` | Downloaded `.xbps` binary package archives and their `.sig2` signature files | Yes, with `xbps-remove -O` / `-OO` |
| `/` (installed system) | The actual files of installed packages, tracked in `/var/db/xbps/.*-files.plist` | No — clearing the cache does not uninstall software |
| `/var/db/xbps/pkgdb-0.38.plist` | The package database recording installed versions and properties | **No** |
| `/var/db/xbps/https___...` | Cached repository metadata (`x86_64-repodata`) used by `xbps-install -S` | No — see [Fix XBPS Truncated tar archive Error](/tutorials/fix-xbps-truncated-tar-archive-void-linux/) |

A cached `.xbps` archive is a compressed copy of a package version that XBPS downloaded during an install or update. Once the files are unpacked onto your system, the archive is not needed for normal operation. However, the Void Handbook documents two useful reasons you might want to keep some archives: offline downgrades with `xdowngrade` or `xbps-install -f`, and building a local repository from cached packages with `xbps-rindex -a /var/cache/xbps/`. Cache cleaning is a trade-off, not a requirement.

Also note that clearing the cache and removing **orphans** are different tasks:

- **Cache files** are downloads sitting in `/var/cache/xbps/`.
- **Orphans** are packages installed on your system as dependencies that nothing depends on anymore. They are listed with `xbps-query -O` and removed with `xbps-remove -o` (lowercase `o`). That deletes installed files, not cache downloads, so review the list first.

## Step-by-step implementation

### 1. Measure the cache before cleanup

```bash
du -sh /var/cache/xbps
ls -1 /var/cache/xbps | wc -l
```

On the Void Linux machine used to verify these commands (2026-12-28), the starting state was:

```text
4.1G    /var/cache/xbps
3487
```

Of those 3487 entries, 1740 ended in `.xbps` (package archives) and 1746 in `.sig2` (signatures), with 1152 packages installed and 50 orphans reported by `xbps-query -O`. Your numbers will differ; use these only to recognise the shape of the output, not as expected values for your system.

### 2. Preview what `-O` would remove

Always dry-run first. `-n` prints the planned cache removals without touching any files and does not need root privileges:

```bash
xbps-remove -On
```

Real output from the test machine (abbreviated):

```text
Removed libspa-alsa-1.6.9_1.x86_64.xbps from cachedir (obsolete)
Removed kf6-kpeople-6.30.0_1.x86_64.xbps from cachedir (obsolete)
Removed python3-3.14.8_1.x86_64.xbps from cachedir (obsolete)
```

The `595` lines printed by `xbps-remove -On` were all archives of older versions of packages that are now installed at newer versions. That is exactly what `-O` is for: it compares cached archives against the package database and removes outdated ones.

### 3. Clean outdated cached packages

```bash
doas xbps-remove -O
```

Or with `sudo`, if that is what your installation uses:

```bash
sudo xbps-remove -O
```

This keeps cached archives for the versions currently installed on your system while removing older ones. If you want the maximum space back and do not need offline downgrades, pass `-O` twice:

```bash
doas xbps-remove -OO
```

On the test machine, `xbps-remove -OOn` listed 600 removals — the same 595 outdated archives plus 5 archives for packages that were not installed at all (`blender-5.0.0_2`, `isl-0.26_1`, `libicu78-devel-78.3_1`, `libmpc-1.4.1_1`, and `waydroid-1.6.3_1`, confirmed absent with `xbps-query -S`). The manual page states that `-O` specified twice also removes packages that are not installed from the cache. Because neither `-O` nor `-OO` was actually executed for this guide, no "after" disk-space figure is claimed here — measure it on your own machine in step 6.

### 4. Optional: remove installed orphan packages

This is a separate operation from cache cleaning. List them first:

```bash
xbps-query -O
```

To preview the transaction:

```bash
xbps-remove -o -n
```

Real output from the test machine (abbreviated):

```text
Haru-2.3.0_3 remove x86_64 https://repo-fastly.voidlinux.org/current 780272 459767
OpenSubdiv-3.6.0_1 remove x86_64 https://repo-fastly.voidlinux.org/current 30650225 2319022
```

Only when you recognise those packages as unneeded, run:

```bash
doas xbps-remove -o
```

Unlike cache cleaning, `-o` removes **installed software** and runs package REMOVE scripts. Read the list carefully; packages installed manually with `xbps-install` are not orphans (`xbps-query -m` shows manual packages).

## Configuration examples

The default cache directory is `/var/cache/xbps/`, set in `/usr/share/xbps.d/xbps.conf` as `#cachedir=var/cache/xbps` (commented out, so the built-in default applies). If you move the cache to another partition, set it in a file under `/etc/xbps.d/`, for example `/etc/xbps.d/10-cachedir.conf`:

```text
cachedir=/mnt/data/xbps-cache
```

You can also override the location for a single command with `-c`, which both `xbps-remove` and `xbps-install` support:

```bash
doas xbps-remove -c /mnt/data/xbps-cache -O
```

When using a custom cache directory, always check that path with `du -sh` and `xbps-remove -c <dir> -On` — checking `/var/cache/xbps` would report the wrong directory.

## Verification

After cleaning, confirm both space and system integrity:

```bash
du -sh /var/cache/xbps
xbps-remove -On          # should list far fewer, if any, outdated archives
xbps-query -l | wc -l    # installed package count should be unchanged after -O/-OO
doas xbps-install -Su    # confirm updates still resolve and download normally
```

If you also ran `xbps-remove -o`, the installed package count will legitimately decrease by the number of orphans removed. To check a specific package is still installed:

```bash
xbps-query -S <pkgname>
```

For more ways to inspect installed packages, see [List Installed Packages on Void Linux](/linux/void-linux-list-packages/).

## Troubleshooting

**`xbps-remove -O` frees almost nothing.** The cache may already contain only current-version archives. Run `xbps-remove -OOn` to see whether `-OO` would remove additional uninstalled archives, and check `du -sh /var/cache/xbps` against your configured `cachedir`.

**`Permission denied` when running `-O` without `doas`.** `/var/cache/xbps` is owned by `root:root` on a standard install (mode `drwxr-xr-x` on the test machine). Only the `-n` dry run works as a regular user; actual removal needs write access via `doas` or `sudo`.

**A corrupted `.xbps` archive causes install errors.** If a download was interrupted, remove the affected archive and re-sync the repository index:

```bash
doas rm -f /var/cache/xbps/<broken-package>.xbps
doas xbps-install -S
```

For repository metadata errors such as `Truncated tar archive detected`, the cache is not the cause; follow [Fix XBPS Truncated tar archive Error on Void Linux](/tutorials/fix-xbps-truncated-tar-archive-void-linux/).

**`Operation not permitted` or `Not Found` during `xbps-install -S`.** The Void Handbook notes these usually come from an incorrect system clock or repository configuration pointing at the wrong release/architecture, not from a full cache. Check `date` and the files in `/etc/xbps.d/`.

**You need an older package version after cleaning.** Once `-O` or `-OO` has deleted an older archive, you can no longer downgrade offline. Download the version you need again or keep a separate archive directory; see [Install Local XBPS Packages on Void Linux](/linux/install-local-xbps-packages/).

## Security considerations

- Use `doas` (or `sudo`) only for the specific cleanup command rather than opening a persistent root shell. On Void, `doas` is the default privilege tool; `sudo` is an optional package, so prefer `doas` unless your setup provides `sudo`.
- Prefer `xbps-remove -O` / `-OO` over `sudo rm -rf /var/cache/xbps/*`. XBPS checks the package database before deleting, whereas a wildcard `rm` ignores both the database and any custom `cachedir` setting.
- Never delete `/var/db/xbps/` while trying to free space. That directory holds the package database and repository metadata, not downloaded archives; removing it will break XBPS until the database is rebuilt.
- Removing orphans (`-o`) changes installed software. Take note of the dry-run list and make sure no manually needed package was mistakenly marked automatic before confirming.

## Conclusion

`xbps-remove -O` removes outdated cached archives, and `xbps-remove -OO` also removes archives for packages you no longer have installed. Neither command uninstalls software from your system. Preview with `-n`, check your configured `cachedir`, and keep in mind that a clean cache removes the convenience of offline downgrades. If XBPS is failing with truncated-archive errors instead of low disk space, the repository cache fix is a different procedure linked above.

## Official references

- [`xbps-remove(1)` manual page](https://man.voidlinux.org/xbps-remove.1) — definitions of `-O`, `-o`, `-n`, and `-c`.
- [`xbps-query(1)` manual page](https://man.voidlinux.org/xbps-query.1) — `-O` (list orphans), `-m` (manual packages), `-S` (show package).
- [Void Linux Handbook — XBPS Advanced Usage](https://docs.voidlinux.org/xbps/advanced-usage.html) — downgrades and using `/var/cache/xbps/` as a local repository.
- [Void Linux Handbook — XBPS Common Issues](https://docs.voidlinux.org/xbps/troubleshooting/common-issues.html) — repository errors, orphans, and truncated repodata.
