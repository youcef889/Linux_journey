---
title: Fix XBPS Truncated tar archive Error on Void Linux
slug: fix-xbps-truncated-tar-archive-void-linux
description: Fix the XBPS "Truncated tar archive detected" error on Void Linux
  by safely clearing the repository cache or switching mirrors.
summary: How to repair a corrupted XBPS repository index on Void Linux damaging
  your installed-package database.
date: 2026-12-23T06:50:00.000+00:00
lastmod: 2026-12-24T17:58:00.000+00:00
tags:
  - xbps
  - sysadmin
categories:
  - Troubleshooting
  - Void Linux
keywords:
  - xbps truncated tar archive
  - failed to open repository void linux
  - index.plist error
  - xbps-install error
draft: false
---

## Introduction

While syncing repositories on Void Linux, XBPS may fail with a truncated repository index:

```text
ERROR: failed to read archive entry: index.plist: Truncated tar archive detected while reading data
ERROR: failed to open repository: https://repo-fastly.voidlinux.org/current: failed to read index: Invalid argument
ERROR: Package 'xbps' not found in repository pool.
```

The downloaded repository index (`*-repodata`, an archive containing `index.plist`) is incomplete or corrupted — often after an interrupted download, a flaky mirror, or a network drop. The last line is only a consequence: XBPS cannot find packages in an index it cannot parse. The [Void Linux Handbook's Common Issues page](https://docs.voidlinux.org/xbps/troubleshooting/common-issues.html) documents this exact error and its fix.

This guide explains what is corrupted, how to clear **only** the cached index files without touching your installed-package database, how to use an in-memory sync as a non-destructive check, and how to switch mirrors or recover if important directories were deleted.

## What you will learn

- What `index.plist`, `*-repodata`, and `/var/db/xbps` actually contain.
- How to remove only cached repository indexes, per the Void Handbook.
- How `xbps-install -M` performs a fresh in-memory sync without changing on-disk caches.
- How to switch mirrors correctly via `/etc/xbps.d` and verify them with `xbps-query -L`.
- How to verify repository key fingerprints and recover from an accidental `/var/db/xbps` wipe.

## Prerequisites

- A Void Linux system with `xbps` installed (commands below use `doas`, Void's default privilege tool; substitute `sudo` only if you installed and configured it).
- Root privileges to modify `/var/db/xbps` or `/etc/xbps.d`.
- A working network connection and correct system date/time (an incorrect clock can cause TLS errors that look like sync failures).

## Explanation of important concepts

**Cached repodata vs installed-package database.** XBPS keeps several distinct things under `/var/db/xbps`:

| Path | Contents | Safe to delete to fix a truncated index? |
| --- | --- | --- |
| `/var/db/xbps/https___*/` (or `http*`) | Per-repository cached `*-repodata` index archives | **Yes** — only the `*-repodata` files inside |
| `/var/db/xbps/keys` | Trusted RSA public keys used to verify repositories | **No** |
| `/var/db/xbps/pkgdb-0.38.plist` | Database of installed packages and their files | **No** |

Deleting the wrong directory loses track of everything installed on the system. Syncing repositories does **not** rebuild `pkgdb-0.38.plist`.

**How XBPS names cache directories.** A repository URL such as `https://repo-default.voidlinux.org/current` is stored under a flattened directory name like `/var/db/xbps/https___repo-default_voidlinux_org_current/`. On this Void host, both `https___repo-default_voidlinux_org_current` and `https___repo-fastly_voidlinux_org_current` directories exist alongside `keys` and `pkgdb-0.38.plist`, confirming that cached indexes are separate from the package database.

**`-S` vs `-M`.** `xbps-install -S` synchronizes remote repository indexes and writes them to disk. `xbps-install -M` (`--memory-sync`) fetches fresh indexes into memory for the current operation and ignores cached on-disk indexes — useful for testing whether a local cached file is the problem without deleting anything.

## Step-by-step implementation

### 1. Confirm the failure and identify the affected repository

Run the sync that failed to see which repository URL is involved:

```bash
doas xbps-install -S
xbps-query -L
```

`xbps-query -L` lists configured repositories and their package counts and signing status, for example:

```text
14850 https://repo-fastly.voidlinux.org/current (RSA signed)
   21 https://repo-fastly.voidlinux.org/current/multilib/nonfree (RSA signed)
 5753 https://repo-fastly.voidlinux.org/current/multilib (RSA signed)
   67 https://repo-fastly.voidlinux.org/current/nonfree (RSA signed)
```

Those counts are from a healthy sync on a specific Void host; your numbers and mirror will differ.

### 2. Try a non-destructive in-memory sync first

```bash
doas xbps-install -SM
```

If `-SM` succeeds, the local cached `*-repodata` was the problem and you can proceed to step 3 to clear it permanently. If it also fails with `Truncated tar archive detected`, the mirror's copy or the transfer path is at fault — go to step 4.

### 3. Remove only the cached repository index files

The Void Handbook recommends removing just the `*-repodata` files and re-syncing:

```bash
doas rm -f /var/db/xbps/http*/*-repodata
doas xbps-install -S
```

> **Warning:** Do **not** run `doas rm -rf /var/db/xbps/*`. That directory also contains `/var/db/xbps/keys` (trusted repository keys) and `/var/db/xbps/pkgdb-0.38.plist` (the database of installed packages). Removing either is a recovery situation, not a cache clean.

If some repositories still fail after clearing `*-repodata`, remove only the specific cache directory for that mirror (for example `doas rm -rf /var/db/xbps/https___repo-fastly_voidlinux_org_current`), which leaves `keys` and `pkgdb-0.38.plist` untouched, then run `doas xbps-install -S` again.

### 4. Switch to another mirror if the error returns

Void's official mirror list is at <https://docs.voidlinux.org/xbps/repositories/mirrors/index.html>. Repository URLs are defined in `/usr/share/xbps.d/*-repository-*.conf`, and files with the same name in `/etc/xbps.d` take precedence. To switch from the Fastly mirror back to the default mirror as in the original guide:

```bash
doas mkdir -p /etc/xbps.d
doas cp /usr/share/xbps.d/*-repository-*.conf /etc/xbps.d/
doas sed -i 's|https://repo-fastly.voidlinux.org|https://repo-default.voidlinux.org|g' /etc/xbps.d/*-repository-*.conf
doas xbps-install -S
```

The files shipped by Void on this host are `00-repository-main.conf`, `10-repository-multilib.conf`, `10-repository-multilib-nonfree.conf`, and `10-repository-nonfree.conf`; copying all of them ensures every enabled subrepository moves together.

For any other mirror, replace `https://repo-default.voidlinux.org` in the `sed` command with the base URL from the official mirror list (the `xmirror` package also automates mirror selection). Keep the `/current`, `/current/multilib`, and `/current/nonfree` suffixes intact, and choose the correct repository for your architecture (`/current` for glibc x86_64, `/current/musl` for musl, `/current/aarch64` for aarch64).

XBPS may ask you to import a repository public key when switching to a mirror serving a different key. Check that the message says the repository was signed by `"Void Linux"` and compare the reported fingerprint with the official fingerprints in both [void-packages](https://github.com/void-linux/void-packages) and [void-mklive](https://github.com/void-linux/void-mklive) before answering yes.

### 5. Update XBPS first, then the system

Once the sync finishes without errors, update `xbps` itself and then the rest of the packages:

```bash
doas xbps-install -u xbps
doas xbps-install -Su
```

The first command upgrades only the package manager; the second performs the full system upgrade. Updating `xbps` first avoids known index-format incompatibilities, such as the old gzip-to-zstd repodata change documented in the Handbook.

## Configuration examples

**Check which repository config files override defaults:**

```bash
ls -1 /etc/xbps.d /usr/share/xbps.d
grep -r '^repository=' /etc/xbps.d/ /usr/share/xbps.d/
```

**Force a fresh in-memory dry-run upgrade** (shows planned actions without modifying disk state or using cached indexes):

```bash
doas xbps-install -MnSu
```

`-n` is `--dry-run` and `-M` is `--memory-sync` according to `xbps-install(1)`. This is a safe way to confirm that repository indexes parse cleanly before committing to an upgrade.

**Debug a persistent index parsing error** with `-Sd` (debug output), as shown in the Void Handbook:

```bash
doas xbps-install -Sd
```

## Verification

```bash
doas xbps-install -S          # completes with no "Truncated tar archive" or "failed to open repository"
xbps-query -L                 # shows expected mirrors as "(RSA signed)" with nonzero package counts
xbps-query -l | wc -l         # confirms your installed-package database is intact
```

The installed-package count in the third command should match what you had before troubleshooting; if it dropped to `0` or far below expected, do not install or remove packages — go to the recovery section below.

## Troubleshooting

**`ERROR: failed to read archive entry: index.plist: Truncated tar archive detected while reading data`** — cached `*-repodata` is damaged. Run `doas rm -f /var/db/xbps/http*/*-repodata` followed by `doas xbps-install -S`, or try `doas xbps-install -SM` first.

**`ERROR: [reposync] failed to fetch file ...: Operation not permitted`** — the Void Handbook notes this can be caused by an incorrect system date/time. Check `date -u` and fix NTP/time synchronisation before retrying.

**`ERROR: [reposync] failed to fetch file ...: Not Found`** — your `xbps.d(5)` configuration points to a repository path that does not exist for your architecture or glibc/musl variant. Compare `/etc/xbps.d` and `/usr/share/xbps.d` with the official [Repositories page](https://docs.voidlinux.org/xbps/repositories/index.html).

**`Transaction aborted due to unresolved shlibs`** — the repositories are in a transient "staged" state during large builds. Wait for the builds to finish (tracked in the Void Buildbot) and retry; see the [Common Issues page](https://docs.voidlinux.org/xbps/troubleshooting/common-issues.html).

**`failed to open repodata archive Invalid or incomplete multibyte or wide character` with `xbps-install -Sd`** — an outdated `xbps` cannot read zstd-compressed repodata. Follow the Handbook's `xbps-static` instructions to upgrade `xbps` using a statically linked binary.

**You already deleted everything under `/var/db/xbps`** — run `xbps-query -l | wc -l`. If the result is `0` or much lower than expected, restore `/var/db/xbps/keys` and `/var/db/xbps/pkgdb-0.38.plist` from a backup or snapshot **before** installing or removing anything. Syncing repositories does not rebuild this database; see [XBPS troubleshooting](https://docs.voidlinux.org/xbps/troubleshooting/common-issues.html) for broken-system recovery with static `xbps`.

**Cached package archives also causing trouble** — downloaded `.xbps` package files live in `/var/cache/xbps`, not `/var/db/xbps`. Clean only outdated cached packages with `xbps-remove -O` (add `-o` to remove orphaned installed packages); see [Clean Up XBPS Cache on Void Linux](/tutorials/xbps-clean-cache-void-linux/).

## Security considerations

- Never blindly accept a new RSA key prompt: verify the `"Void Linux"` signing identity and fingerprint against [void-packages](https://github.com/void-linux/void-packages) and [void-mklive](https://github.com/void-linux/void-mklive), as instructed by the Void Handbook. Accepting an unverified key defeats repository signature checking.
- Use only HTTPS mirrors from the [official mirror list](https://docs.voidlinux.org/xbps/repositories/mirrors/index.html); plain HTTP or unknown third-party mirrors can serve tampered packages.
- Keep `xbps` updated promptly so it understands current repository index formats and signature checks.
- Running `doas rm -f` with a narrow glob on `*-repodata` is deliberately safer than recursive deletion of `/var/db/xbps`: a typo or broad wildcard can destroy the package database and trusted keys.

## Conclusion

A `Truncated tar archive detected` error almost always means a corrupted cached repository index, not a broken installation. Try `doas xbps-install -SM`, remove only `/var/db/xbps/http*/*-repodata` and re-sync with `doas xbps-install -S`, and switch mirrors through `/etc/xbps.d` if the mirror itself is unreliable. Always protect `/var/db/xbps/keys` and `/var/db/xbps/pkgdb-0.38.plist`, and verify key fingerprints when XBPS asks to import a new signing key.

## Official references

- [Void Linux Handbook — Common Issues: truncated tar archive detected](https://docs.voidlinux.org/xbps/troubleshooting/common-issues.html).
- [Void Linux Handbook — Changing Mirrors](https://docs.voidlinux.org/xbps/repositories/mirrors/changing.html) and [Mirrors index](https://docs.voidlinux.org/xbps/repositories/mirrors/index.html).
- [Void Linux Handbook — Verifying RSA keys](https://docs.voidlinux.org/xbps/troubleshooting/common-issues.html#verifying-rsa-keys) and [Repositories](https://docs.voidlinux.org/xbps/repositories/index.html).
- `xbps-install(1)` manual page — `-S`, `-M`, `-n`, `-d`, and `/var/db/xbps` file paths.
- [Void Linux Handbook — XBPS Package Manager](https://docs.voidlinux.org/xbps).
