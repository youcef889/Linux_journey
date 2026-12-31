---
title: Configure Monitors with xrandr on Linux
date: 2026-03-18T16:06:36+01:00
tags:
  - display
categories:
  - Desktop
draft: false
summary: Guide to configuring monitors with xrandr on Linux. Create scripts to
  detect HDMI connections and automatically set display resolution and position.
keywords:
  - xrandr multi monitor
  - configure monitor linux
  - hdmi display setup
  - linux display config
slug: configure-monitors-xrandr-linux
description: Learn how to configure multiple monitors on Linux using xrandr.
  Auto-detect HDMI connections and set up display positions.
---

`xrandr` is the command-line client for the X11 Resize, Rotate and Reflect (RandR) extension. It queries the X server for every output, the modes each monitor advertises through EDID, and the current geometry, then lets you change resolution, refresh rate, orientation, scaling, and relative placement without restarting the graphical session. That makes it ideal for a laptop that spends its day alternating between a single built-in panel and an external HDMI display. One important boundary applies before anything else: xrandr only works on an X11 session. On Wayland the compositor owns display configuration, so you would use that compositor's settings or a helper such as `kanshi` and `wlr-randr` instead.

## Prerequisites and finding your output names

You need a running X server, a `DISPLAY` variable pointing at it, and the `xrandr` client installed. On Void Linux the package is literally `xrandr` (`sudo xbps-install -S xrandr`); on Arch it is `xorg-xrandr`, and on Debian and Ubuntu it lives in `x11-xserver-utils`. If you start X with `startx`, check that `echo "$DISPLAY"` prints something like `:0` once the session is up.

Running `xrandr` with no arguments prints the screen summary followed by one section per connector. Look for lines containing `connected`, such as `eDP-1 connected primary 1366x768+0+0` for a laptop panel and `HDMI-1 connected 1920x1080+1366+0` for an external monitor, alongside several `disconnected` entries for ports with nothing attached. An asterisk marks the active mode and a plus sign marks the monitor's preferred mode. Because connector names vary by machine and kernel driver, never assume the names in someone else's example match yours; `HDMI-1`, `HDMI-A-1`, `DP-1`, and `VGA-1` are all common. `xrandr --listmonitors` gives a shorter numeric summary, and `xrandr --verbose` adds EDID details and connector properties when you need to diagnose an unusual monitor.

## Applying a layout by hand

Before writing a script, verify the exact flags on the live session. To place an external display to the right of the laptop panel and make the external screen the primary workspace, run:

```bash
xrandr --output HDMI-1 --mode 1920x1080 --right-of eDP-1 --primary
```

The `--right-of` option arranges the two screens so a pointer moving off the right edge of `eDP-1` enters `HDMI-1`; `--left-of`, `--above`, `--below`, and `--same-as` (mirroring) work the same way. Adding `--rate 60` selects a refresh rate when the monitor offers several at the same resolution, and `--auto` picks the preferred mode without hard-coding numbers. When the external monitor is unplugged, `xrandr --output HDMI-1 --off` disables the stale output and `xrandr --output eDP-1 --mode 1366x768 --rate 60 --primary` restores the laptop's native layout. Other useful options include `--rotate left` or `--rotate inverted` for a portrait monitor, `--reflect horizontal` for mirrored panels, and `--scale 1.5x1.5` when a high-density display needs larger text before toolkit scaling is configured.

## Detecting the HDMI connection in a script

Hard-coding a single layout fails as soon as you unplug the cable, so put the decision into a small shell script that checks the RandR state first. Anchoring the pattern to the start of the line with `^HDMI-1 connected` avoids matching other text and `grep -q` keeps the output quiet while returning a proper exit status for `if`:

```bash
if xrandr --query | grep -q '^HDMI-1 connected'; then
    xrandr --output HDMI-1 --mode 1920x1080 --right-of eDP-1 --primary
else
    xrandr --output HDMI-1 --off
    xrandr --output eDP-1 --mode 1366x768 --rate 60 --primary
fi
```

Save this as `~/.display.sh` and mark it executable with `chmod +x ~/.display.sh`. If you prefer to keep everything in one place, the same conditional block can be pasted directly into `~/.xinitrc` before the final `exec dwm` line, so the display is configured before the window manager takes over the screen:

```bash
~/.display.sh
exec dwm
```

With `startx`, `.xinitrc` is the right hook and does not strictly need the executable bit, although setting it causes no harm. If you log in through a display manager such as SDDM, LightDM, or GDM, `.xinitrc` is ignored; put the call in `~/.xprofile` or your desktop's autostart mechanism instead so the script runs after the X session is ready. Adjust the connector names and resolutions to match your own `xrandr --query` output.

## Checking that the configuration took effect

After running `startx` from a fresh login, re-run `xrandr --query` and confirm that the connected outputs show the intended active modes, refresh rates, and `+x+y` offsets. `xdpyinfo | grep dimensions` reports the combined virtual screen size, which should equal the union of both monitors when they are placed side by side. On recent xrandr releases, `xrandr --dryrun` previews the effect of a command without applying it, which is useful when experimenting with several layouts. You can also trigger the script while X is already running by executing `~/.display.sh` from a terminal to confirm that hot-plugging works before relying on login-time setup.

## When a mode is missing or a layout fails

If your monitor's preferred resolution is absent from the mode list, the X server may not have received a usable EDID over the cable, which often points to a cheap adapter or a driver problem. As a workaround, generate a modeline with `cvt 1920 1080 60`, feed its output to `xrandr --newmode`, and then attach it with `xrandr --addmode HDMI-1 1920x1080_60.00` before selecting it. Fixing the driver or cable is better when possible, because a hand-built modeline can exceed what the monitor actually supports.

The error `xrandr: Configure crtc 0 failed` usually appears when the combined virtual framebuffer is larger than the graphics driver allows. Either lower the resolution on one display, rearrange the outputs, or explicitly expand the framebuffer with a flag such as `--fb 3280x1080` attached to the first `--output` in the command. If the HDMI output changes name after a kernel or driver update, update the script to match the new `xrandr --query` listing, or detect the external connector dynamically instead of hard-coding one. Plugging in a monitor after the session has started does not automatically re-run your `.xinitrc`, so either execute `~/.display.sh` manually, bind it to a window-manager keybinding, or use a hotplug-aware daemon such as `kanshi`. Finally, check `dmesg | grep -i drm` and your X server log if an output never shows as `connected` at all; that points to a kernel driver or firmware issue rather than an xrandr syntax problem.

Official references worth keeping handy are the [xrandr manual page](https://man.voidlinux.org/xrandr.1), the X.Org [RandR extension page](https://www.x.org/wiki/RandrExtension/), and the [ArchWiki xrandr article](https://wiki.archlinux.org/title/Xrandr), which documents additional multi-monitor recipes and vendor-specific quirks.
