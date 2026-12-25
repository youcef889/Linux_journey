---
title: "Picom Config: picom.conf Example and Settings Explained"
slug: picom-configuration
description: Copy a picom.conf example with blur, shadows, rounded corners and
  fading, then learn what each setting does and how to fix common problems.
summary: A ready-to-copy picom.conf with shadows, fading, rounded corners and
  blur, plus backends, window rules, animations and fixes for common problems.
date: 2026-03-18T16:06:39+01:00
lastmod: 2026-12-25T19:21:00.000+00:00
tags:
  - x11
  - compositor
  - window-manager
categories:
  - Desktop
keywords:
  - picom config
  - picom.conf example
  - picom configuration
  - picom blur
draft: false
---

Picom is a compositor for X11. It adds shadows, transparency, blur and animations to window managers such as dwm, i3 and bspwm. Below is a complete `picom.conf` you can copy, followed by an explanation of each part.

## Picom config example

Save this as `~/.config/picom/picom.conf`:

```conf
# Backend
backend = "glx";
vsync = true;

# Shadows
shadow = true;
shadow-radius = 12;
shadow-opacity = 0.35;
shadow-offset-x = -12;
shadow-offset-y = -12;

# Fading
fading = true;
fade-in-step = 0.03;
fade-out-step = 0.03;
fade-delta = 8;

# Rounded corners
corner-radius = 8;

# Blur (visible behind transparent windows)
blur-background = true;
blur: {
  method = "dual_kawase";
  strength = 4;
};

# Per-window settings
rules = (
  { match = "window_type = 'dock'";
    shadow = false; corner-radius = 0; blur-background = false; },
  { match = "class_g = 'firefox' && !focused";
    opacity = 0.9; },
  { match = "fullscreen";
    corner-radius = 0; }
);
```

This configuration uses the current `rules` syntax. Check your version first:

```bash
picom --version
```

Older releases don't support `rules` or animations.

## Install picom

```bash
# Void Linux
sudo xbps-install -S picom

# Arch Linux
sudo pacman -S picom

# Debian and Ubuntu
sudo apt install picom

# Alpine Linux (community repository)
doas apk add picom
```

## Config file location

Without `--config`, picom looks for its configuration file in this order:

1. `~/.config/picom.conf`
2. `~/.config/picom/picom.conf`
3. `/etc/xdg/picom.conf`
4. `/etc/xdg/picom/picom.conf`

A file in the first location takes priority over the second. To use another file:

```bash
picom --config /path/to/picom.conf
```

## Start and reload picom

To start picom with dwm or another window manager launched from `~/.xinitrc`, add this line before the `exec` line:

```bash
picom --daemon
```

`daemon` only works on the command line. Setting it in the config file does nothing.

To reload the configuration without restarting:

```bash
pkill -USR1 -x picom
```

If you're setting up dwm, see [how to install dwm and st on Void Linux](/tutorials/install-dwm-st-void-linux/).

## Picom backends

| Backend | When to use it |
| --- | --- |
| `glx` | OpenGL rendering. Much faster for blur, and needed for `dual_kawase` and custom shaders. Requires OpenGL 3.3. |
| `xrender` | The default. A safe fallback for virtual machines, old GPUs or visual glitches. |

## Picom blur methods

| Method | Settings | Notes |
| --- | --- | --- |
| `dual_kawase` | `strength` (0 to 20) | Strong blur at a reasonable cost. |
| `gaussian` | `size`, `deviation` | Smooth, but heavier at large sizes. |
| `box` | `size` | Simple blur. |
| `kernel` | `kernel` | Your own convolution matrix. |
| `none` | | Disables blur. |

Gaussian example:

```conf
blur: {
  method = "gaussian";
  size = 10;
  deviation = 5.0;
};
```

Blur only shows where a window is transparent. If you see no effect, lower that window's opacity.

## Shadows, corners and fading

| Setting | What it does |
| --- | --- |
| `shadow` | Turns shadows on. |
| `shadow-radius` | Size of the shadow blur in pixels. |
| `shadow-opacity` | Shadow strength, from 0 to 1. |
| `shadow-offset-x`, `shadow-offset-y` | Shadow position. |
| `shadow-color` | Shadow color as a hex string. |
| `corner-radius` | Corner rounding in pixels. |
| `fading` | Fades windows on open, close and opacity changes. |
| `fade-in-step`, `fade-out-step` | Opacity change at each step. |
| `fade-delta` | Milliseconds between steps. Lower is faster. |

## Window rules

Each rule has a `match` condition and the settings to apply. Rules are read from top to bottom, and the last value set wins.

| Rule setting | What it does |
| --- | --- |
| `opacity` | Window opacity, from 0 to 1. |
| `dim` | Darkens the window, from 0 to 1. |
| `shadow` | Turns the shadow on or off. |
| `corner-radius` | Sets the corner rounding. |
| `blur-background` | Turns background blur on or off. |

Common conditions include `class_g`, `name`, `window_type`, `focused` and `fullscreen`. To find a window's class or name, run this and click the window:

```bash
xprop WM_CLASS _NET_WM_NAME
```

For example, to dim windows that aren't focused:

```conf
{ match = "!focused && window_type = 'normal'"; dim = 0.15; }
```

Add it inside your existing `rules = ( ... );` list, separated from the other rules by a comma.

### Moving from old options

When `rules` is present, the older options below have no effect:

| Old option | In a rule |
| --- | --- |
| `opacity-rule`, `active-opacity`, `inactive-opacity` | `opacity` |
| `inactive-dim` | `dim` |
| `shadow-exclude` | `shadow = false` |
| `rounded-corners-exclude` | `corner-radius = 0` |
| `blur-background-exclude` | `blur-background = false` |
| `fade-exclude` | `fade = false` |
| `wintypes` | `match = "window_type = '...'"` |

## Picom animations

To use animations for opening and closing windows, remove the fading lines and add:

```conf
animations = (
  { triggers = [ "open", "show" ];
    preset = "appear"; duration = 0.2; },
  { triggers = [ "close", "hide" ];
    preset = "disappear"; duration = 0.2; }
);
```

Other presets include `slide-in`, `slide-out`, `fly-in`, `fly-out` and `geometry-change`. The last one is experimental.

## Troubleshooting

Start picom in a terminal to read its errors and warnings:

```bash
pkill -x picom
picom --log-level=debug
```

**Screen tearing.** Set `vsync = true` and try the `glx` backend.

**Stuttering or low frame rate.** Start picom with `--no-frame-pacing`.

**High GPU or CPU use.** Disable blur first, then shadows. In a virtual machine, try `xrender` without blur.

**Flickering with fullscreen windows.** Set `unredir-if-possible = false`.

**Delayed updates on NVIDIA.** With the `glx` backend, try `xrender-sync-fence = true`.

**Picom doesn't start.** Look for the line number in the error, and check for a missing semicolon or comma.

## References

- [picom man page](https://manpages.debian.org/testing/picom/picom.1.en.html)
- [picom on GitHub](https://github.com/yshui/picom)
