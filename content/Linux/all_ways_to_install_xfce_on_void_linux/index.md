---
title: Install XFCE on Void Linux - All Methods Guide
date: 2026-03-18T16:06:37+01:00
tags:
  - xfce
  - desktop-environment
categories:
  - Desktop
draft: false
summary: Comprehensive guide to installing XFCE on Void Linux. Covers
  meta-package, minimal components, display managers, startx, XWayland, VNC, and
  Docker methods.
keywords:
  - install xfce void linux
  - xfce desktop
  - void linux xfce
  - xfce4 setup
slug: install-xfce-void-linux
description: Multiple ways to install XFCE on Void Linux. Covers full desktop,
  minimal setup, LightDM, SDDM, startx, and VNC methods.
---

Void Linux ships a dedicated XFCE live image, so the easiest way to try the desktop is to boot that ISO and install from it. If you already have a minimal or base Void installation and want to add XFCE, XBPS gives you several routes: a single meta-package with a graphical login screen, a hand-picked set of components started from the console, or a remote session over VNC. The right choice depends on how much of the desktop stack you want on disk and whether the machine boots to a graphical login at all. Unlike systemd distributions, Void uses **runit** for services, so enabling a display manager means creating a symlink in `/var/service` rather than running `systemctl enable`.

## Prerequisites: Xorg, repositories, and a regular user

Refresh the repository index and apply pending updates before installing a desktop stack, since XFCE depends on GTK, D-Bus, and graphics libraries that may be behind:

```bash
sudo xbps-install -Su
```

For a full X11 installation, the `xorg` meta-package pulls in the X server, free video and input drivers, fonts, and basic utilities. If you prefer to keep things small, install `xorg-minimal` plus `xorg-fonts`, a terminal such as `xterm`, and the driver your hardware needs. The modesetting driver bundled with `mesa-dri` works for most modern GPUs without a separate `xf86-video-*` package; proprietary NVIDIA drivers live in the `nonfree` repository and are described in the Void Handbook. Don't forget `xinit`, which provides `startx` if you plan to launch XFCE without a display manager, and create an unprivileged user with `useradd -m -G video,audio <user>` for daily use.

## The full desktop through the xfce4 meta-package

For the standard experience, install the `xfce4` meta-package along with LightDM and its GTK greeter:

```sh
sudo xbps-install -S xfce4
sudo xbps-install -S lightdm lightdm-gtk3-greeter
```

The meta-package brings in `xfce4-session`, `xfwm4`, `xfdesktop`, `xfce4-panel`, `xfce4-settings`, `thunar`, `xfce4-terminal`, and the usual panel plugins and utilities. LightDM handles authentication and starts the Xorg server, then launches the XFCE session selected at login. Enable its runit service and check that it is running before rebooting:

```sh
sudo ln -s /etc/sv/lightdm /var/service/
sudo sv up lightdm
sudo sv status lightdm
```

A reboot is not strictly necessary; `sv up lightdm` starts the login screen immediately. If the service fails to stay up, remove the symlink with `sudo rm /var/service/lightdm` so it does not keep retrying at every boot, then inspect `sudo sv logtail lightdm`. The Void Handbook recommends testing a display manager service carefully before leaving it enabled, precisely because a misconfigured greeter can leave you staring at a black screen instead of a login prompt.

## Assembling a minimal XFCE session by hand

If you only need a panel, a window manager, a file manager, and a terminal, skip the meta-package and name the pieces yourself:

```sh
sudo xbps-install -S xfce4-session xfce4-panel xfce4-settings xfwm4 xfdesktop xfce4-terminal thunar xinit
```

Starting from the console with `startxfce4` avoids a display manager entirely. `startxfce4` is a session script that launches D-Bus, the window manager, the panel, the desktop icons, and the settings daemon in the right order, so putting it in `~/.xinitrc` is simpler than launching individual components:

```sh
echo "exec startxfce4" > ~/.xinitrc
startx
```

Note that `>` replaces the whole file; if you already have a `~/.xinitrc`, edit the last line instead. Background helpers such as a screen locker or a compositor can be placed above `exec startxfce4` with a trailing `&`, since `exec` hands control to the session and never returns. A bare `startx` session skips a display manager's seat and polkit setup, so power buttons may not work and some privileged actions may ask for authentication differently. Installing `polkit` and starting an authentication agent inside the session, or using a display manager, resolves most of those rough edges. Logging out of XFCE returns you to the virtual console you started from.

## Choosing between LightDM and SDDM

A display manager is optional, but it is the most convenient route on a multi-user machine. LightDM with `lightdm-gtk3-greeter` is the lightest common choice and fits XFCE visually:

```sh
sudo xbps-install -S lightdm lightdm-gtk3-greeter
sudo ln -s /etc/sv/lightdm /var/service/
```

SDDM is a Qt-based display manager that also launches X11 sessions and works with XFCE if you prefer it:

```sh
sudo xbps-install -S sddm
sudo ln -s /etc/sv/sddm /var/service/
```

Enable only one display manager at a time; two services fighting over the same virtual terminal produce a confusing login loop. After the session starts, XFCE should appear in the greeter's session selector because `xfce4-session` installs `/usr/share/xsessions/xfce.desktop`. If it does not show up, verify that file exists and check the greeter's log with `sudo sv logtail lightdm` or `sudo sv logtail sddm`.

## Running XFCE apps under Wayland with XWayland

XFCE 4 is an X11 desktop environment, so a complete XFCE session cannot act as a Wayland compositor. What is possible is a hybrid setup: run a Wayland compositor such as Sway or labwc, let it start `xwayland` as a compatibility bridge, and launch individual XFCE applications that still speak X11.

```sh
sudo xbps-install -S sway xwayland xfce4-terminal thunar xfce4-panel
sway
```

From inside Sway, `xfce4-terminal` and `thunar` open as XWayland clients and behave like ordinary windows. Running `xfwm4 --replace` inside that hybrid is experimental and usually counterproductive: `xfwm4` is an X11 window manager and cannot manage native Wayland surfaces, so it can only replace window management inside XWayland, not for the compositor itself. Treat this route as a way to reuse specific XFCE tools on Wayland rather than as a full XFCE desktop, and expect theme and scaling differences between X11 and Wayland applications.

## Headless XFCE over VNC

On a server or a machine with no attached monitor, TigerVNC can host a real XFCE session:

```sh
sudo xbps-install -S tigervnc xfce4
vncpasswd
```

Create `~/.vnc/xstartup`, make it executable, and start a display number:

```sh
#!/bin/sh
exec startxfce4
```

```sh
chmod +x ~/.vnc/xstartup
vncserver :1 -geometry 1280x800 -depth 24
```

Connect with a VNC viewer to `host:1`, and shut the session down with `vncserver -kill :1`. TigerVNC's default protocol is unencrypted, so do not expose port `5901` directly to the internet. Start the server with `-localhost` and forward the port over SSH instead, for example `ssh -L 5901:localhost:5901 user@host`, then point the viewer at `localhost:1`. If you want to share an X session that is already running on a physical display rather than create a new virtual one, `x11vnc` is the alternative to `Xvnc`.

## XFCE inside a container or chroot

Running XFCE in a container is useful for testing or for isolating a desktop session, but a plain Docker container has no runit PID 1, no GPU devices, and no display server. Start from the official `voidlinux/voidlinux` image, sync XBPS, and run the desktop under a virtual X server such as Xvnc:

```sh
docker run -it --rm voidlinux/voidlinux bash
xbps-install -Su
xbps-install -S xfce4 tigervnc
```

Because XFCE expects a normal user account and a writable `$HOME`, create one before launching `vncserver` and `startxfce4` rather than running the desktop as root. For a chroot or LXC container that boots runit normally, you can bind-mount `/dev`, `/proc`, and `/sys` and enable `lightdm` with the same `/var/service` symlink used on a bare-metal install; hardware acceleration additionally requires access to `/dev/dri`.

## Choosing a method and checking the session

| Method | Description |
| --- | --- |
| **`xfce4` meta-package** | Full desktop, typically paired with LightDM |
| **Individual components** | Small install, launched with `startxfce4` or `startx` |
| **LightDM / SDDM** | Graphical login via a runit service |
| **`startx` (`xinit`)** | Console-launched session without a display manager |
| **Wayland + XWayland** | Selective XFCE apps under Sway or labwc |
| **VNC (`tigervnc`)** | Headless or remote XFCE desktop |
| **Container / chroot** | Isolated desktop for testing or remote access |

Once the desktop is running, a few commands confirm what you actually got: `sv status lightdm` shows the display manager state, `echo $XDG_SESSION_TYPE` reports `x11` or `wayland`, and `xfce4-about --version` or `xbps-query -s xfce4` confirms the installed components. If `startx` returns `command not found`, install `xinit`. If a display manager starts but shows no XFCE entry, check `/usr/share/xsessions/xfce.desktop`. For a blank or frozen display, look at `/var/log/Xorg.0.log` for driver errors and `~/.xsession-errors` for session startup failures; installing the full `xorg` meta-package or explicitly selecting the `modesetting` driver in `/etc/X11/xorg.conf.d/` fixes many graphics problems.

## Official documentation

The [Void Linux Handbook's Xorg section](https://docs.voidlinux.org/config/graphical-session/xorg.html) explains display servers, drivers, `startx`, and display managers, and the [runit services guide](https://docs.voidlinux.org/config/services/index.html) covers enabling and inspecting `/var/service` symlinks. The [XFCE documentation](https://docs.xfce.org/) describes session configuration, panel plugins, and desktop settings.
