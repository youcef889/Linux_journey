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
While syncing the repositories on Void Linux, XBPS may fail like this:

```text
ERROR: failed to read archive entry: index.plist: Truncated tar archive detected while reading data
ERROR: failed to open repository: https://repo-fastly.voidlinux.org/current: failed to read index: Invalid argument
ERROR: Package 'xbps' not found in repository pool.
```

The downloaded repository index is incomplete or corrupted. The last line is
only a consequence: XBPS can't find packages in an index it can't read.

## Clear the repository cache

Remove only the cached indexes, then sync again:

```bash
sudo rm -rf /var/db/xbps/https___*
sudo xbps-install -S
```

> **Warning:** don't run `sudo rm -rf /var/db/xbps/*`. That folder also holds
> the database of installed packages and the trusted repository keys.

## Switch to another mirror

If the error comes back, replace the Fastly mirror with the default one:

```bash
sudo mkdir -p /etc/xbps.d
sudo cp /usr/share/xbps.d/*-repository-*.conf /etc/xbps.d/
sudo sed -i 's/repo-fastly/repo-default/g' /etc/xbps.d/*-repository-*.conf
sudo xbps-install -S
```

XBPS may ask you to import the repository's public key. Check that it is signed
by "Void Linux" and compare the fingerprint with a trusted source before
accepting.

## Update the system

Once the sync finishes without errors, update XBPS first, then everything else:

```bash
sudo xbps-install -u xbps
sudo xbps-install -Su
```

## If you already deleted everything

Check whether XBPS still knows about your installed packages:

```bash
xbps-query -l | wc -l
```

If the result is `0` or far lower than expected, restore `/var/db/xbps` from a
backup or snapshot before installing or removing anything. Syncing the
repositories does not rebuild this database.

## Conclusion

A truncated index is usually fixed by downloading it again. Delete only the
repository caches, and change mirrors if the problem persists.
