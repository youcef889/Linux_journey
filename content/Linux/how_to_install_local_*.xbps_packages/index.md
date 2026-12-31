---
title: Install Local XBPS Packages on Void Linux
slug: install-local-xbps-packages
description: Learn how to install local .xbps packages on Void Linux manually.
  Covers xbps-rindex and xbps-install commands.
summary: Guide to installing downloaded XBPS packages on Void Linux manually.
  Uses xbps-rindex to index packages and xbps-install to install locally.
date: 2026-03-18T16:06:36+01:00
lastmod: 2026-12-31T13:55:00.000+01:00
tags:
  - xbps
categories:
  - Package Management
  - Void Linux
keywords:
  - install local xbps
  - void linux manual install
  - xbps install local
draft: false
---
Sometimes you have a `.xbps` file instead of a package from your usual repositories: you downloaded it on another computer, or you want a specific build. XBPS installs packages from *repositories*, so the trick is to turn the folder holding the file into a small local repository.

## Before you start

Sync and update your system first. Void is a rolling release, so a package built against different libraries may refuse to install.

```sh
sudo xbps-install -Su
```

## 1. Download the package

The safest way is to let XBPS download it, because it verifies the repository signature:

```sh
mkdir -p ~/local-pkgs
sudo xbps-install -c ~/local-pkgs -D clang19-headers
cd ~/local-pkgs
```

`-D` downloads without installing, including any missing dependencies, and `-c` chooses the folder. If the package is already installed, nothing is downloaded.

You can also fetch the file by hand:

```sh
mkdir -p ~/local-pkgs && cd ~/local-pkgs
pkgver=$(xbps-query -Rp pkgver clang19-headers)
arch=$(xbps-uhelper arch)
curl -fLO "https://repo-fastly.voidlinux.org/current/${pkgver}.${arch}.xbps"
```

This URL is for x86_64 glibc. On x86_64 musl, use `current/musl/`.

## 2. Index the folder

```sh
xbps-rindex -a "$PWD"/*.xbps
```

This creates a `*-repodata` file, which lists the packages in the folder. Run the command again whenever you add files.

Check what XBPS can see:

```sh
xbps-query -i --repository="$PWD" -Rs ''
```

## 3. Install

Preview first with `-n`, then install. Use the package **name**, not the file name:

```sh
xbps-install -n --repository="$PWD" clang19-headers
sudo xbps-install --repository="$PWD" clang19-headers
```

Dependencies can still come from your configured repositories. On an offline machine, you need every missing dependency in the folder too.

## 4. Verify

```sh
xbps-query clang19-headers      # package details
xbps-query -f clang19-headers   # installed files
```

## Common problems

- **Package not found in repository pool:** check that you ran `xbps-rindex` and that `--repository` points to the right folder.
- **Unresolvable shared library:** the package doesn't match your system's library versions. Update, or get a newer build.
- **Wrong architecture:** compare the file name with the output of `xbps-uhelper arch`. Files ending in `.noarch.xbps` work on any architecture.

## A note on security

XBPS doesn't require signatures for local repositories. A package can run scripts as root, so only install files from sources you trust.

## Reference

- [Void Linux Handbook: XBPS](https://docs.voidlinux.org/xbps/index.html)
