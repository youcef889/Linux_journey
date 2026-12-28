---
description: Learn how to install and configure DWM, ST, and dmenu on Void Linux from source or packages, including config.h, .xinitrc, patches, and build troubleshooting.
categories:
  - Desktop
  - Void Linux
draft: false
summary: Guide to installing DWM (Dynamic Window Manager) and ST terminal on Void Linux. Covers build from source, patches, and configuration.
keywords:
  - install dwm void linux
  - dwm window manager
  - suckless tools
  - minimal wm
slug: install-dwm-st-void-linux
lastmod: 2026-07-08T14:30:00+01:00
title: Install DWM and ST on Void Linux - Suckless Tools
date: 2025-08-16T12:43:06+01:00
tags:
  - suckless
  - window-manager
  - x11
  - Desktop-Environment
---

## Introduction

dwm (Dynamic Window Manager), st (simple terminal), and dmenu are the core suckless tools for X11: a tiling window manager, a minimal terminal emulator, and a keyboard-driven application launcher. Their configuration is written in C (`config.h`), so changes are compiled into the binary rather than read from runtime config files. That makes them fast and predictable, but it also means you need build tools and must recompile after editing settings.

Void Linux packages `dwm-6.8_1`, `st-0.9.3_1`, and `dmenu-5.4_1` if you just want a working setup quickly. Building from upstream source gives you direct control over `config.h` and patches, which is what this guide walks through. All commands below are for **Void Linux** using `doas`; replace `doas` with `sudo` only if you installed and configured `sudo` yourself.

## What you will learn

- What dwm, st, and dmenu do and how they fit together.
- Which X11 development headers and build tools Void needs.
- How to download, configure (`config.h` / `config.mk`), compile, and install each tool.
- How to start a dwm session with `startx` and `~/.xinitrc`.
- How to apply suckless patches and diagnose compilation errors.

## Prerequisites

- A working Void Linux installation with an X11 server (`xorg-server`) and `xinit` for `startx`.
- A regular user account with `doas` privileges in the `wheel` group.
- Basic familiarity with editing text files and compiling C.

## Explanation of important concepts

**Why development headers?** Suckless programs link directly against Xlib and FreeType/Xft. Runtime libraries alone are not enough to compile: each `*-devel` package supplies the C headers (`X11/Xlib.h`, `X11/extensions/Xinerama.h`, `X11/Xft/Xft.h`, `ft2build.h`) needed by `gcc`.

**Configuration is source code.** Upstream ships `config.def.h` as a template. On first build, `make` copies it to `config.h` if no `config.h` exists. Subsequent builds use your existing `config.h`, so editing `config.def.h` after the first build has no effect. `config.mk` controls the compiler flags and install prefix (`/usr/local` by default).

**One manager, no desktop environment.** dwm replaces a full desktop environment: it manages windows and a small status bar, while dmenu launches applications and st provides a terminal. Wallpaper, network applets, and display locking are separate tools you add yourself.

## Step-by-step implementation

### 1. Install dependencies on Void Linux

```bash
doas xbps-install -S git make gcc wget \
    libX11-devel libXinerama-devel libXft-devel libXrandr-devel freetype-devel \
    xorg-server xinit xsetroot
```

| Package | Purpose |
| --- | --- |
| `gcc`, `make`, `git` | Compiler, build driver, upstream source checkout |
| `libX11-devel` | Core Xlib headers |
| `libXft-devel`, `freetype-devel` | Anti-aliased font rendering (dwm status bar, st) |
| `libXinerama-devel` | Multi-monitor support in dwm |
| `libXrandr-devel` | Screen resolution / RandR support |
| `xorg-server`, `xinit`, `xsetroot` | X server, `startx`, status-bar text helper |

Void's packaged `dwm` and `st` depend on `libX11`, `libXft`, `libXinerama`, `fontconfig`, and `freetype` (plus `ncurses` and `st-terminfo` for st), which is why the `*-devel` counterparts above are required for a source build.

### 2. Download the upstream source

```bash
mkdir -p ~/programs
cd ~/programs
git clone https://git.suckless.org/dwm
git clone https://git.suckless.org/st
git clone https://git.suckless.org/dmenu
```

### 3. Configure and install dwm

```bash
cd ~/programs/dwm
cp config.def.h config.h
```

Edit `config.h` before the first build. Common starting points from upstream `config.def.h` are:

```c
static const unsigned int borderpx  = 1;
static const char *fonts[]          = { "monospace:size=10" };
static const char dmenufont[]       = "monospace:size=10";
static const float mfact            = 0.55; /* master area ratio */
#define MODKEY Mod1Mask                     /* Alt as the modifier key */
```

To place applications on specific tags automatically, edit the `rules[]` array; to change keybindings, edit the `keys[]` array. Inspect `config.mk` if you want a different `PREFIX` than `/usr/local`, then compile and install:

```bash
doas make clean install
```

`make clean install` removes old object files, compiles dwm, and installs the binary and man page. On Void, `doas` is only needed for the install step; `make clean` and compilation can run as your normal user if you split the commands (`make clean && make` then `doas make install`).

### 4. Configure and install st

```bash
cd ~/programs/st
cp config.def.h config.h
```

Edit `config.h` for your terminal font, colours, and default `TERM` value, then build:

```bash
doas make clean install
```

`make clean install` also installs the `st` terminfo entry on upstream suckless source; if you install st without terminfo support, the upstream README notes you can compile it manually with `tic -sx st.info`.

### 5. Configure and install dmenu

```bash
cd ~/programs/dmenu
cp config.def.h config.h
doas make clean install
```

dmenu is bound to a key in dwm's `config.h` (by default `Mod1+p` in upstream configurations), so rebuild dwm after changing dmenu-related keybindings.

### 6. Start dwm from `~/.xinitrc`

Add the following to `~/.xinitrc`:

```sh
#!/bin/sh
# Optional: show date and uptime in the dwm status bar
while xsetroot -name "$(date) | $(uptime | sed 's/.*,//')"
do
    sleep 30
done &

exec dwm
```

Make sure no display manager or other desktop session is running on the same VT, then start X from a TTY:

```bash
startx
```

To launch a specific terminal by default, set `static const char *termcmd[] = { "st", NULL };` in dwm's `config.h` and recompile.

## Configuration examples

**Applying patches.** Patches are distributed against a specific dwm release; download the one matching your checkout from [dwm.suckless.org/patches](https://dwm.suckless.org/patches/), for example `vanitygaps`, `systray`, `alpha`, `pertag`, or `fibonacci`:

```bash
cd ~/programs/dwm
git status                         # make sure your tree is clean first
curl -O https://dwm.suckless.org/patches/vanitygaps/dwm-vanitygaps-6.8.diff
patch -p1 < dwm-vanitygaps-6.8.diff
doas make clean install
```

If a patch expects additional options in `config.h`, the patch page documents them; edit `config.h` before rebuilding. Never apply several patches blindly — apply one at a time, rebuild, and test.

**Using Void's packages instead of source.** If you prefer binary packages and do not need patches:

```bash
doas xbps-install -S dwm st dmenu
```

Then follow the same `~/.xinitrc` step (`exec dwm`). Note that package builds use Void's own configuration, not your `~/programs` sources.

## Verification

```bash
command -v dwm st dmenu            # all three should resolve under /usr/local/bin
make -C ~/programs/dwm clean install
echo 'exec dwm' > ~/.xinitrc       # after backing up any existing .xinitrc
startx
```

Inside the running session, verify:

- The dwm bar appears at the top with nine tags (`1`–`9`) and a layout symbol.
- `Alt+Enter` opens st (default upstream binding).
- `Alt+p` opens dmenu and typing an application name launches it.
- `Alt+Shift+q` exits dwm and returns to the TTY.

## Troubleshooting

**`fatal error: X11/Xlib.h: No such file or directory`** — `libX11-devel` is missing. Re-run the dependency command in step 1; `X11/Xft/Xft.h` requires `libXft-devel`, and `ft2build.h` requires `freetype-devel`.

**`undefined reference to XineramaQueryScreens` or `XftDrawStringUtf8`** — development libraries are missing or `config.mk` does not include the expected linker flags (`-lXinerama`, `-lXft`). Verify `libXinerama-devel` and `libXft-devel` are installed and check `config.mk`.

**`make: *** No rule to make target 'config.h'`** — copy `config.def.h` to `config.h` as shown in steps 3–5, then rebuild.

**`dwm: cannot open display` from `startx`** — you are likely running `startx` inside an existing graphical session or without a local X server. Switch to a TTY (`Ctrl+Alt+F2`) and run `startx` there, or check that `xorg-server` and `xinit` are installed.

**`st: terminal requires TERM=st-256color` or garbled colours** — run `tic -sx st.info` from the st source directory, or install Void's `st-terminfo` package, then open a fresh terminal.

**A patch fails with `Hunk #1 FAILED`** — the patch targets a different dwm version. Check the patch page for the version it was written against, or reset with `git checkout .` (after backing up `config.h`) and use the matching source tag.

**No wallpaper or battery status** — dwm does not provide those by itself. Set a root window image with a tool such as `hsetroot`, and feed status text through `xsetroot -name` in `~/.xinitrc`.

## Security considerations

- Build and install with `doas` only for `make install`; compiling untrusted source as root is unnecessary risk. Clone only from `git.suckless.org` or verified patch authors.
- Review patches before applying them — they modify C code that runs with your user's privileges.
- `~/.xinitrc` runs with your user's permissions; keep the status-bar loop simple and avoid launching privileged commands from it.
- Lock your screen when stepping away from a dwm session (for example with `xlock` or `slock`, installed separately), since there is no desktop environment lock screen by default.

## Conclusion

On Void Linux, dwm, st, and dmenu can be installed either directly from XBPS or built from upstream source with `libX11-devel`, `libXft-devel`, `libXinerama-devel`, and `freetype-devel`. The source route lets you edit `config.h` and apply patches, then recompile with `doas make clean install`. Finish with `exec dwm` in `~/.xinitrc` and `startx` from a TTY. For a Wayland-based setup instead, see [Install Wayland Compositors on Void Linux](/tutorials/install-wayland-void-linux/).

## Official references

- [dwm README — git.suckless.org](https://git.suckless.org/dwm/file/README.html) and [config.def.h](https://git.suckless.org/dwm/file/config.def.h.html).
- [st README — git.suckless.org](https://git.suckless.org/st/file/README.html).
- [dmenu README — git.suckless.org](https://git.suckless.org/dmenu/file/README.html).
- [dwm patches index](https://dwm.suckless.org/patches/).
- [Void Linux Handbook — Graphical Session](https://docs.voidlinux.org/config/graphical-session/index.html).
