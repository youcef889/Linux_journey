---
title: Install Wayland Compositors on Void Linux
date: 2026-03-18T16:06:37+01:00
tags:
  - wayland
  - sway
  - Service-Management
  - Desktop-Environment
categories:
  - Desktop
  - Void Linux
draft: false
summary: Complete guide to installing Wayland compositors on Void Linux. Covers
  Sway, labwc, wayfire, seatd, and display manager setup.
keywords:
  - install wayland
  - wayland compositor
  - sway void linux
  - wayland setup
slug: install-wayland-void-linux
description: Learn how to install Wayland on Void Linux. Covers Sway, labwc,
  wayfire compositors and required packages, seatd/elogind, greetd, and troubleshooting.
---

## Introduction

Wayland is a display protocol, not a program you launch: unlike Xorg, a Wayland compositor combines the display server, window manager, and compositor in a single application. On Void Linux you install a compositor such as **Sway**, **labwc**, or **wayfire**, plus a seat manager (`seatd` or `elogind`) that grants access to the display and input devices.

This guide follows the [Void Linux Handbook's Wayland section](https://docs.voidlinux.org/config/graphical-session/wayland.html) and [Session and Seat Management](https://docs.voidlinux.org/config/session-management.html). Commands are for **Void Linux** using `doas`; replace `doas` with `sudo` only if you installed and configured `sudo` yourself.

## What you will learn

- Which Wayland compositors Void packages and how they differ.
- Why a seat manager and `XDG_RUNTIME_DIR` are required, and how to configure `seatd` (or `elogind`/`turnstile`).
- How to install Sway, labwc, or wayfire plus XWayland and useful Wayland utilities.
- How to start a compositor from a TTY or configure `greetd` for graphical login.
- How to diagnose blank screens, missing input, and X11/Wayland application issues.

## Prerequisites

- A Void Linux installation with working graphics drivers (for wlroots compositors, `mesa-dri` provides the GBM interface).
- A regular user account with `doas` privileges.
- Access to a TTY (virtual console) where no other graphical session is running.
- Basic familiarity with [runit services](/linux/runit-service-management-void-linux/).

## Explanation of important concepts

**Compositor = display server + window manager.** Standalone Wayland compositors include `sway` (i3-compatible tiling), `labwc` (Openbox-inspired stacking), `wayfire` (3D), `weston` (reference compositor), `river`, `niri`, and `cage` (kiosk). Desktop environments such as GNOME (`mutter`) and KDE Plasma also provide Wayland sessions.

**Seat management.** A Wayland compositor needs to control the display and read input devices. On Void this requires either `seatd` (minimal, primarily for wlroots compositors) or `elogind` (standalone systemd-logind replacement, needed by most desktop environments). The `seatd` runit service on Void runs `seatd -g _seatd`, so **non-root users must be added to the `_seatd` group** — not `video,input`. `seatd` only manages seats; it does not manage power or `XDG_RUNTIME_DIR`.

**`XDG_RUNTIME_DIR`.** The Wayland library uses this variable to place its socket. `elogind` or `turnstile` sets it up automatically; with `seatd` alone, you can set it manually to `/run/user/$(id -u)` with permissions `700`, or use `turnstile` for runtime-dir management. Without it, compositors and clients fail to connect.

**XWayland.** `xorg-server-xwayland` is an X server that runs X11 applications inside a Wayland session; most compositors install it as a dependency.

## Step-by-step implementation

### 1. Update the system

```bash
doas xbps-install -Syu
```

### 2. Install core Wayland libraries and seat management

```bash
doas xbps-install -S wayland wayland-protocols wlroots seatd xorg-server-xwayland mesa-dri
```

| Package | Purpose |
| --- | --- |
| `wayland` | Core Wayland client/server libraries |
| `wayland-protocols` | Standard protocol extensions |
| `wlroots` | Compositor backend library used by Sway, labwc, and wayfire |
| `seatd` | Seat management daemon for display/input access |
| `xorg-server-xwayland` | XWayland bridge for X11 applications |
| `mesa-dri` | GBM/EGL graphics driver support required by most wlroots compositors |

### 3. Enable `seatd` and add your user to `_seatd`

```bash
doas ln -s /etc/sv/seatd /var/service/
doas usermod -aG _seatd "$USER"
```

Log out and back in so the new group membership takes effect. Verify with `id` that `_seatd` appears, and with `doas sv status seatd` that the service is up.

If `seatd` alone does not provide `XDG_RUNTIME_DIR` for your login method, install `elogind` and enable its service instead (`doas xbps-install -S elogind && doas ln -s /etc/sv/elogind /var/service/`), or use `turnstile` (`turnstiled` service). The Handbook notes that if you combine `turnstile` with `elogind`, set `manage_rundir = no` in `/etc/turnstile/turnstiled.conf`; with `seatd` alone you may set `XDG_RUNTIME_DIR` manually (see Configuration examples).

### 4. Install a compositor

Install only the one(s) you intend to use:

```bash
doas xbps-install -S sway       # tiling, i3-compatible
doas xbps-install -S labwc      # lightweight Openbox-style stacking
doas xbps-install -S wayfire    # 3D compositor
```

Fonts are not pulled in by every compositor; install a font package (for example `dejavu-fonts-ttf`) if applications show missing glyphs or fail to start, as noted in the Void Handbook.

### 5. Start your Wayland session from a TTY

Switch to a virtual console (`Ctrl+Alt+F2` if a graphical session is already active), log in, and run the compositor directly:

```bash
sway
```

Replace `sway` with `labwc` or `wayfire` if you installed one of those. To quit Sway, use its default exit binding (`$mod+Shift+e`, where `$mod` is `Mod4`/Super in `/etc/sway/config` unless changed); labwc and wayfire have their own default keybindings.

### 6. (Optional) Set up a display manager with `greetd`

`greetd` is a lightweight login manager suited to Wayland compositors. The Void package `gtkgreet` (not `greetd-gtkgreet`) provides the graphical GTK greeter:

```bash
doas xbps-install -S greetd gtkgreet
```

Edit `/etc/greetd/config.toml` to start a compositor for login. For a text-based login that launches Sway after authentication (from `greetd(5)`):

```toml
[terminal]
vt = 1

[default_session]
command = "agreety -c sway"
```

For a graphical GTK greeter running under Sway, create `/etc/greetd/sway-config`:

```text
exec "gtkgreet -l; swaymsg exit"
include /etc/sway/config.d/*
```

and set `command = "sway --config /etc/greetd/sway-config"` in `/etc/greetd/config.toml`. The `greetd` package ships the `/etc/sv/greetd` runit service; test it before enabling, per the [Void runit documentation](/linux/runit-service-management-void-linux/):

```bash
doas touch /etc/sv/greetd/down
doas ln -s /etc/sv/greetd /var/service/
doas sv once greetd
```

If it starts cleanly, remove the `down` file so it runs at boot:

```bash
doas rm /etc/sv/greetd/down
```

Disable the `agetty` service on the same VT if `greetd` and `agetty` conflict (for example `doas rm /var/service/agetty-tty1`).

### 7. (Optional) Install Wayland utilities

```bash
doas xbps-install -S wofi grim slurp wl-clipboard xdg-desktop-portal-wlr
```

| Package | Purpose |
| --- | --- |
| `wofi` | Application launcher for Wayland compositors |
| `grim` + `slurp` | Screenshot capture and interactive region selection |
| `wl-clipboard` | `wl-copy` / `wl-paste` clipboard utilities |
| `xdg-desktop-portal-wlr` | Screen-sharing portal for wlroots compositors |

## Configuration examples

**Sway configuration.** Copy the shipped config to your user directory and edit it there:

```bash
mkdir -p ~/.config/sway
cp /etc/sway/config ~/.config/sway/config
$EDITOR ~/.config/sway/config
```

**Manual `XDG_RUNTIME_DIR` with `seatd` alone** (add to your shell profile before starting the compositor):

```sh
if [ -z "$XDG_RUNTIME_DIR" ]; then
    export XDG_RUNTIME_DIR="/run/user/$(id -u)"
    mkdir -p "$XDG_RUNTIME_DIR"
    chmod 700 "$XDG_RUNTIME_DIR"
fi
```

The Void Handbook specifies permission `700` for this directory and `/run/user/$(id -u)` as a good default.

**Native toolkit backends** (from the Void Handbook): Qt5/Qt6 apps need `qt5-wayland` / `qt6-wayland` and `QT_QPA_PLATFORM=wayland`; SDL apps use `SDL_VIDEODRIVER=wayland`; EFL apps use `ELM_DISPLAY=wl`. GTK+ apps and Firefox/Chromium generally select Wayland automatically.

## Verification

```bash
id                                  # _seatd (or another seat manager group) is present
doas sv status seatd                # run: seatd ... (up)
echo "$XDG_RUNTIME_DIR"             # non-empty after login (created by elogind/turnstile or manually)
echo "$XDG_SESSION_TYPE"            # wayland inside the compositor session
sway -v                             # prints the installed Sway version
```

Inside a running Sway session, open a terminal with `$mod+Enter`, then check:

```bash
swaymsg -t get_outputs             # lists active display outputs
echo "$WAYLAND_DISPLAY"            # e.g. wayland-0
```

No graphical session was launched on this Void host during verification, so no compositor screenshot or session-specific output is invented here. Use `swaymsg`, `grim`, and `loginctl`/`seatd` logs on your own machine to capture real output.

## Troubleshooting

**`Unable to create display: No such file or directory` or compositor exits immediately** — check that `XDG_RUNTIME_DIR` is set and owned by your user (`chmod 700`), and that `seatd` or `elogind` is running. Add your user to `_seatd` and re-login after `usermod`.

**Black screen or no input devices** — confirm `doas sv status seatd` is up and `id` lists `_seatd`. Ensure `mesa-dri` (or the appropriate proprietary driver with EGLStreams support for GNOME/KDE) is installed; most wlroots compositors require GBM.

**`xbps-install -S` fails with a truncated repository index** — see [Fix XBPS Truncated tar archive Error on Void Linux](/tutorials/fix-xbps-truncated-tar-archive-void-linux/).

**X11 applications do not open** — install `xorg-server-xwayland`; the compositor should start XWayland automatically. Check that `xwayland` is not disabled in your compositor config.

**Qt applications use X11 instead of Wayland** — install `qt5-wayland` or `qt6-wayland` and export `QT_QPA_PLATFORM=wayland` (Void Handbook).

**`greetd` does not appear / VT conflict** — verify `/etc/greetd/config.toml`, test the service with `sv once greetd`, and disable the `agetty` instance on `vt = 1`.

**Blank font boxes or apps refusing to start** — install a font package; the Void Handbook explicitly warns that some compositors pull in no fonts.

## Security considerations

- Adding a user to `_seatd` grants access to the seat's display and input devices (including keyboard events). Only add accounts you trust on a multi-user machine.
- `greetd`'s `[initial_session]` auto-login bypasses authentication; avoid it on shared or unattended computers (the `greetd(5)` manual warns about its security implications).
- Keep `XDG_RUNTIME_DIR` at mode `700` so other local users cannot access your Wayland socket — anyone who can write to that socket can potentially inject input or capture screens.
- Screen-sharing portals (`xdg-desktop-portal-wlr`) require explicit user consent per request; review prompts before granting access.
- Start compositors from your own user account, never as root; a compositor runs arbitrary client applications with the privileges of its user.

## Conclusion

A Void Linux Wayland setup needs three parts: a compositor (`sway`, `labwc`, or `wayfire`), a seat manager (`seatd` with `_seatd` membership, or `elogind`/`turnstile` to also manage `XDG_RUNTIME_DIR`), and graphics support via `mesa-dri`. Start from a TTY with `sway` (or your chosen compositor), add `greetd` + `gtkgreet` if you want a graphical login, and use `wofi`, `grim`, `slurp`, and `wl-clipboard` for everyday desktop tasks. If you prefer X11 instead, see [Install DWM and ST on Void Linux](/tutorials/install-dwm-st-void-linux/).

## Official references

- [Void Linux Handbook — Wayland](https://docs.voidlinux.org/config/graphical-session/wayland.html).
- [Void Linux Handbook — Session and Seat Management](https://docs.voidlinux.org/config/session-management.html).
- [Void Linux Handbook — Services and Daemons (runit)](https://docs.voidlinux.org/config/services/index.html).
- [Void Linux Handbook — Graphics Drivers](https://docs.voidlinux.org/config/graphical-session/graphics-drivers/index.html).
- [greetd(5) manual — configuration and examples](https://github.com/kennylevinsen/greetd/blob/master/man/greetd-5.scd) and [greetd config.toml](https://github.com/kennylevinsen/greetd/blob/master/config.toml).
