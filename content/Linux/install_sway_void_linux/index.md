---
title: Install Sway on Void Linux - Complete Guide
date: 2026-03-18T16:06:37+01:00
tags:
  - sway
  - wayland
  - Desktop-Environment
categories:
  - Desktop
  - Void Linux
draft: false
summary: Step-by-step guide to install Sway on Void Linux. Includes seatd setup,
  greetd display manager, waybar configuration, and troubleshooting.
keywords:
  - install sway void linux
  - sway wayland
  - void linux desktop
  - sway config
  - tiling window manager
slug: install-sway-void-linux
description: Complete guide to installing and configuring Sway on Void Linux.
  Covers seatd, greetd, waybar, and common fixes.
---

Sway is a tiling Wayland compositor compatible with i3's configuration syntax and keybindings. Unlike an X11 window manager, it combines the display server, window manager, and compositor in a single process, which means three pieces have to be in place before it will start: a working graphics driver, a seat manager that grants access to input and DRM devices, and a few environment variables provided by a login session. Because Void Linux uses runit and does not install a display manager or `elogind` by default, a Sway setup on Void involves a couple of decisions that guides for systemd distributions gloss over. This walkthrough builds a working desktop from a minimal installation and explains what each layer is doing.

## Install Sway and the desktop utilities

Update the XBPS repository index and install the compositor along with the small programs that make a tiling desktop usable: a wallpaper setter, idle and lock helpers, a panel, a terminal, a launcher, a notification daemon, screenshot tools, a display-profile daemon, and clipboard utilities.

```sh
sudo xbps-install -S sway swaybg swayidle swaylock \
  waybar foot wl-clipboard grim slurp bemenu-wayland \
  kanshi mako
```

A few additional packages cover common desktop needs. `seatd` supplies seat management, `dbus` provides the system message bus used by network applets and portals, `xorg-server-xwayland` runs legacy X11 applications inside Sway, `brightnessctl` adjusts backlit keyboards and laptop panels, `network-manager-applet` pairs with NetworkManager, and `alsa-utils` gives you `alsamixer` for basic sound control.

```sh
sudo xbps-install -S seatd dbus xorg-server-xwayland \
  brightnessctl network-manager-applet alsa-utils
```

Install a font package as well if your base system has none; Sway itself does not pull one in, and applications with missing fonts may render blank or fail to start. `sway --version` confirms the installation succeeded.

## Seat management, groups, and the runtime directory

Wayland compositors need permission to open `/dev/dri/card0` for rendering and the evdev nodes under `/dev/input` for keyboard and mouse input. On Void, `seatd` is the lightweight seat manager intended for wlroots compositors such as Sway. Install its runit service and add your user to the `_seatd` group, noting the leading underscore that distinguishes Void's group name from the daemon name:

```sh
sudo ln -s /etc/sv/seatd /var/service/
sudo sv up seatd
sudo usermod -aG _seatd "$USER"
sudo usermod -aG video "$USER"
sv status seatd
id
```

Log out and log back in so the new group memberships take effect. If you also want power management, D-Bus activation, and automatic creation of `XDG_RUNTIME_DIR`, install and enable `elogind` instead of or alongside `seatd`, making sure the `dbus` service is enabled. Seatd itself deliberately does very little beyond managing seats: it does not create `XDG_RUNTIME_DIR`, which Wayland clients use to find the compositor socket. If you stay with seatd alone, set that variable in your login shell or session launcher and create a private directory owned by your user, for example `install -d -m 700 "/run/user/$(id -u)"` followed by `export XDG_RUNTIME_DIR="/run/user/$(id -u)"`. Launching Sway as `dbus-run-session sway` gives applications a working user D-Bus session bus in the same situation.

## Install the graphics driver and make the first launch

Sway requires a driver with GBM support rather than NVIDIA's EGLStreams-only path. For Intel hardware install `mesa-intel-dri`, for AMD install `mesa-amdgpu-dri`, and the generic `mesa-dri` package covers the common Mesa drivers on other cards; proprietary NVIDIA drivers will not drive a plain Sway session. Firmware for many cards lives in `linux-firmware`, so check `dmesg | grep -i firmware` if the driver complains during boot.

Log in on a virtual terminal as your normal user and run `sway`. If you see `permission denied: /dev/dri/card0`, your account has not picked up the `video` group yet; if Sway reports that it cannot create or find `XDG_RUNTIME_DIR`, fix that variable before blaming the compositor. Running `sway -d` prints verbose diagnostics directly to the terminal and is the fastest way to see why a compositor exits immediately. Once you are inside Sway, `swaymsg -t get_outputs` lists connected displays and their current modes, which is useful later when writing monitor rules.

## Log in automatically with greetd and tuigreet

Starting Sway from a TTY is fine for testing, but a desktop needs a login screen. Void packages `greetd` together with the console-based `tuigreet` greeter, and greetd's runit service starts the greeter as the unprivileged `_greeter` user while the session it launches runs as whichever account authenticates:

```sh
sudo xbps-install -S greetd greetd-tuigreet
sudo nano /etc/greetd/config.toml
```

A minimal configuration puts the greeter on the first virtual terminal and chains it into Sway:

```toml
[terminal]
vt = 1

[default_session]
command = "tuigreet --time --cmd sway"
user = "_greeter"
```

If you are using `seatd` without `elogind` or `turnstile`, wrapping the compositor in a D-Bus session is more reliable: set `command = "tuigreet --time --cmd 'dbus-run-session sway'"` in the TOML file so quoted arguments are passed intact. Enable and start the service with `sudo ln -s /etc/sv/greetd /var/service/` and `sudo sv up greetd`, then confirm with `sv status greetd`. Switching virtual terminals with the usual Ctrl+Alt+F1 through F6 shortcuts lets you recover if a configuration mistake prevents the compositor from starting.

## Build a minimal Sway configuration

Sway reads `~/.config/sway/config` by default. Create the directory and start with a small, readable configuration that covers launching a terminal, reloading after edits, closing windows, opening the launcher, and locking the screen:

```sh
mkdir -p ~/.config/sway
nano ~/.config/sway/config
```

```sh
set $mod Mod4
bindsym $mod+Return exec foot
bindsym $mod+Shift+e exec "swaymsg exit"
bindsym $mod+Shift+c reload
bindsym $mod+Shift+q kill
bindsym $mod+d exec bemenu-run
bindsym $mod+Shift+l exec swaylock
exec waybar
```

Here `$mod` is the Super or Windows key, `Mod4`; if your keyboard lacks it, use `Mod1` for Alt instead. New windows tile automatically, and `$mod+Shift+c` reloads the config without restarting Sway, so you can iterate quickly. Before reloading an edited file, `sway -C` validates the syntax and exits without touching the running session. Sway's default configuration at `/etc/sway/config` contains many more keybindings for moving focus, resizing, and switching workspaces, and can be copied into `~/.config/sway/config` as a starting point if you prefer a fuller set.

## Waybar and everyday desktop helpers

Waybar is a configurable status bar that reads Sway's IPC socket and displays workspace indicators, window titles, battery, network, and volume. Copy the packaged defaults into your user config directory so updates to the system files do not overwrite your changes:

```sh
mkdir -p ~/.config/waybar
cp /etc/xdg/waybar/config ~/.config/waybar/
cp /etc/xdg/waybar/style.css ~/.config/waybar/
```

The `exec waybar` line already in the example Sway config starts it at login; after editing Waybar's files, restart it with `pkill waybar` followed by `waybar` or by reloading Sway. The remaining utilities slot in naturally: `kanshi` applies monitor layouts when docks or HDMI displays are connected, `mako` shows notifications, `grim` and `slurp` select a screen region and save a screenshot, `wl-copy` and `wl-paste` provide the Wayland clipboard, and `swayidle` can invoke `swaylock` after a period of inactivity. Launch whichever of these you need with `exec` lines in the Sway config.

## Troubleshooting the common failures

A black screen or immediate crash is almost always a graphics driver or session-environment problem, so run `sway -d` from a TTY and read the last error lines before reinstalling packages. Check `/var/log/messages` for kernel DRM errors as well, since Void does not provide `journalctl` on a default setup. If the compositor starts but the screen stays dark after locking, verify that `swaylock` was launched from inside Sway rather than from a raw VT.

When copying and pasting fails between applications, confirm `wl-clipboard` is installed and that both programs support the Wayland clipboard protocol; test with `wl-copy < /etc/os-release` and `wl-paste`, or install `xclip` alongside XWayland for legacy X11 clients. For missing sound, install `alsa-utils`, unmute controls with `alsamixer`, and add a sound server such as PipeWire if you need per-application volumes. Non-Wayland applications can be run through XWayland, which Sway starts on demand when `xorg-server-xwayland` is installed; Qt applications may additionally need `qt6-wayland` or `QT_QPA_PLATFORM=wayland`, and SDL games often want `SDL_VIDEODRIVER=wayland`.

The Void Linux Handbook sections on [Wayland](https://docs.voidlinux.org/config/graphical-session/wayland.html), [Session and Seat Management](https://docs.voidlinux.org/config/session-management.html), and [Graphics Drivers](https://docs.voidlinux.org/config/graphical-session/graphics-drivers/index.html) cover the underlying setup in detail, and the [Sway Wiki](https://github.com/swaywm/sway/wiki) documents configuration options and IPC commands.
