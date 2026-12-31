---
title: List Installed Packages on Void Linux - Complete Guide
date: 2026-03-18T16:06:37+01:00
tags:
  - xbps
categories:
  - Package Management
draft: false
summary: Guide to listing installed packages on Void Linux. Uses xbps-query to
  show all packages, manually installed programs, versions, and orphaned
  dependencies.
keywords:
  - void linux list packages
  - xbps-query
  - list installed programs void linux
  - xbps list
slug: void-linux-list-packages
description: Learn how to list all installed packages on Void Linux using XBPS.
  Covers xbps-query commands for all packages, explicit installs, versions, and
  orphans.
---

On **Void Linux**, every installed program is registered in the XBPS package database under `/var/db/xbps`, and `xbps-query` is the tool that reads it. A subtle point makes the whole topic worth understanding: a "program" in everyday speech is usually a single package such as `firefox`, while the system also contains hundreds of shared libraries, headers, firmware files, and metapackages that exist only to satisfy dependencies. Knowing which query answers which question saves you from wading through a two-thousand-line listing when you only wanted the applications you chose yourself.

## See everything XBPS has installed

The broadest query is `xbps-query -l`, which prints the registered packages and their state:

```bash
xbps-query -l
```

Each line begins with a two-character state code followed by the full package name and version with its revision suffix, for example `ii firefox-121.0_1`. The `ii` state means the package is installed and configured. Three other states can appear: `uu` means the package is unpacked but still needs `xbps-reconfigure`, `hr` means it is half-removed and needs a follow-up `xbps-remove`, and `??` means the state is unknown and deserves a database check. Because a full desktop installation can easily produce several hundred lines, piping the output into `less` or filtering it with `grep` is more useful than reading it raw:

```bash
xbps-query -l | less
xbps-query -l | grep '^ii linux'
xbps-query -l | wc -l
```

The `-v` flag on `xbps-query -l` enables verbose diagnostics rather than a neater version column, so it is rarely what you want for a quick inventory. When you need the exact version of one package, ask for a property directly with `xbps-query -p version firefox`.

## Separate the packages you chose from their dependencies

When you install `firefox` with `xbps-install`, XBPS records `firefox` as a **manual** package and pulls in libraries and helper packages as **automatic** dependencies. That distinction is stored in the package database and is what powers orphan cleanup. To list only the packages installed explicitly, run:

```bash
xbps-query -m
```

This is the closest match to the phrase "programs I installed myself", with one caveat: the packages selected by the Void installer, including `base-system` and the default kernel metapackage, are also marked manual. Everything returned by `-m` is protected from `xbps-remove -o`, which only considers automatic packages.

You can change either flag later with `xbps-pkgdb`. This is handy when you want a dependency to survive an orphan sweep, or when you want to demote an application you no longer consider essential:

```bash
sudo xbps-pkgdb -m manual gtk3
sudo xbps-pkgdb -m auto firefox
```

Before removing anything, preview the automatic packages that nothing else depends on. `xbps-query -O` lists those orphans without changing the system, and `xbps-remove -n -o` performs a dry run of the removal. Only then run the real cleanup:

```bash
xbps-query -O
sudo xbps-remove -n -o
sudo xbps-remove -o
```

Mind the letter case on the removal tool: lowercase `-o` removes orphaned packages, while uppercase `-O` cleans outdated binary packages out of `/var/cache/xbps`. Passing `-O` twice also clears cached packages that are no longer installed.

## Get clean names, versions, and file ownership

The output of `xbps-query -l` includes version and revision strings, which are awkward if you want to feed the list to another script. The Void Handbook recommends stripping them with `xbps-uhelper`:

```bash
xbps-query -l | awk '{ print $2 }' | xargs xbps-uhelper getpkgname
```

If you install `xtools`, the `xpkg` command does the same thing in one step and adds filtering options. For a single package's metadata, `-p` accepts a property name: `xbps-query -p version vim`, `xbps-query -p description vim`, or several at once with `xbps-query -p version,description vim`.

Two more query modes are worth keeping in your toolkit. `xbps-query -f <pkg>` prints every file owned by an installed package, which tells you where its binary, configuration, and documentation landed. The reverse lookup is `xbps-query -o /usr/bin/firefox`, which reports the package that owns a given path. To search installed package names and descriptions by keyword, use `xbps-query -s <pattern>`; adding `-R` searches the configured remote repositories instead of the local database, as in `xbps-query -Rs xfce4`. The `--regex` flag switches `-s` and `-o` to extended regular expressions. If you need to find which *repository* package provides a file that is not installed yet, install `xtools` and use `xlocate -S` followed by `xlocate <filename>`; the handbook specifically discourages `xbps-query -Ro` because it downloads parts of every package to inspect their contents.

## Save a manifest and restore it on another machine

A list of manually installed packages makes rebuilding a system after a disk failure, or moving to a new installation of the same Void flavour, far less tedious. Save bare package names rather than pinned versions so that the restore pulls current, signed packages from the repositories:

```bash
xbps-query -m | awk '{ print $2 }' | xargs xbps-uhelper getpkgname > ~/void-manual-packages.txt
```

On the target system, sync the repository index first and install everything from the file:

```bash
sudo xbps-install -S
sudo xbps-install -S $(cat ~/void-manual-packages.txt)
```

A few practical limits apply. A glibc installation's manifest cannot be restored blindly onto `voidlinux-musl`, and an `x86_64` list will not work on `aarch64`. Packages from the `nonfree` repository or packages you built locally with `xbps-src` will be missing unless those repositories are configured on the new machine. Packages marked on hold (`xbps-query -H`, set with `xbps-pkgdb -m hold <pkg>`) will not be upgraded automatically during a later `xbps-install -Su`, which is worth remembering if an old hold survives the restore. Most importantly, XBPS only manages package files: your edits under `/etc`, SSH keys, user home directories, and cron jobs are not part of the manifest and need a separate backup.

## Checking a specific program and repairing odd states

If a command is missing from your shell, first distinguish "not installed" from "installed but not in `PATH`". Run `command -v firefox`, then `xbps-query -s firefox` or `xbps-query -f firefox | grep bin/`. Sometimes the binary is present in a package whose name bears little resemblance to the command, and sometimes `xbps-alternatives` has selected a different provider for a shared command name.

When `-l` shows `uu` or `hr` entries, finish the pending transaction with `sudo xbps-reconfigure -fa` for unpacked packages or `sudo xbps-remove <pkg>` for half-removed ones. If states look inconsistent after an interrupted upgrade, `xbps-pkgdb -a` audits all registered packages for missing files, broken dependencies, and bad alternatives symlinks, and reports what needs attention. Running a full `sudo xbps-install -Su` beforehand often resolves simple dependency drift on its own.

## Official documentation

The [Void Linux Handbook's XBPS chapter](https://docs.voidlinux.org/xbps/index.html) covers routine package operations, and the [xbps-query(1)](https://man.voidlinux.org/xbps-query.1), [xbps-remove(1)](https://man.voidlinux.org/xbps-remove.1), and [xbps-pkgdb(1)](https://man.voidlinux.org/xbps-pkgdb.1) man pages list every flag and package state in detail.
