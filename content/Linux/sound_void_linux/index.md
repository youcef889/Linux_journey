---
title: "Sound Setup on Void Linux "
date: 2026-03-18T16:06:37+01:00
tags:
  - pulseaudio
  - pipewire
categories:
  - Audio
  - Void Linux
draft: false
summary: Guide to configuring audio on Void Linux. Covers ALSA, PulseAudio,
  PipeWire setup, alsamixer, and troubleshooting sound issues.
keywords:
  - void linux sound
  - alsa void linux
  - pulseaudio void linux
  - pipewire_void_linux
  - audio linux
slug: sound-setup-void-linux
description: Complete guide to setting up sound on Void Linux. Covers ALSA,
  PulseAudio, and PipeWire installation and configuration.
---

Audio on Linux is layered: the kernel's ALSA subsystem talks to the sound card, a sound server such as PipeWire or PulseAudio manages per-application streams and device switching, and mixer utilities expose the controls you actually adjust. Void Linux uses runit rather than systemd, so there is no `systemctl` to enable an audio daemon, and the current Void packages deliberately avoid shipping system-wide runit services for PipeWire and PulseAudio. That surprises people coming from other distributions, but once you understand that the sound server belongs to your user session, setup is straightforward. Pick one stack: ALSA alone for a minimal window manager, PulseAudio if you want a mature per-application mixer, or PipeWire if you also want modern Wayland screen sharing and Bluetooth support. Running two stacks that both claim the same hardware at once is a frequent cause of silent output.

## Check the hardware and your permissions first

Before installing mixers, confirm that the kernel sees the card. Run `lspci | grep -i audio` for internal PCI or PCIe controllers, and `lsusb` for USB headsets, microphones, and external interfaces. The definitive ALSA view is `aplay -l`, which lists numbered cards and subdevices; if it reports no soundcards at all, no amount of userspace configuration will help until the driver or firmware is loaded.

Device nodes live under `/dev/snd`, and on a Void system without a session manager such as `elogind`, your user needs membership in the `audio` group to open them:

```bash
sudo usermod -aG audio "$USER"
id
```

Group changes only take effect at login, so log out and back in (or reboot) before testing. If you do run `elogind` or `turnstile`, they can grant device access via logind seats, but adding the group is still the simplest and most reliable approach on a bare runit desktop.

## The ALSA baseline

ALSA is already part of the kernel; what you install is the userspace tooling. `sudo xbps-install -S alsa-utils` provides `alsamixer`, `amixer`, `aplay`, `arecord`, `speaker-test`, and `alsactl`. Launch `alsamixer`, press F6 to choose a card if more than one is present, raise the Master and PCM sliders with the arrow keys, and press `M` to clear any muted channel marked `MM`. The same adjustments can be scripted with `amixer sset Master unmute` and `amixer sset Master 80%`, which is handy in a startup script or when debugging from a TTY.

To verify actual sound rather than just slider positions, run `speaker-test -c 2 -t wav` for alternating stereo noise or `aplay /usr/share/sounds/alsa/Front_Center.wav` for a short voice sample. Once the levels are right, `sudo alsactl store` writes them to `/var/lib/alsa/asound.state` so they survive a reboot. Restoring that state requires running `alsactl restore` at boot; if your Void installation includes an `alsa` runit service in `/etc/sv/alsa`, you can enable it with `sudo ln -s /etc/sv/alsa /var/service/`, otherwise add `alsactl restore` to `/etc/rc.local` or your session startup. Keep in mind that many laptops reset hardware mixer controls when suspending, so re-running `alsactl restore` after resume is sometimes necessary.

## PulseAudio for per-application control

If you want independent volume sliders for each program, a default sink that follows a newly plugged-in USB headset, and a familiar GUI mixer, install PulseAudio:

```bash
sudo xbps-install -S pulseaudio pulseaudio-utils pavucontrol pulsemixer
```

PulseAudio normally autospawns when a client requests it, so desktop applications often work without manual startup. On a bare `startx` session you can be explicit by putting `pulseaudio --start` in `~/.xinitrc` before launching your window manager, or by adding it to your desktop environment's autostart. Verify the daemon with `pactl info`, list available outputs with `pactl list short sinks`, and choose a default with `pactl set-default-sink <sink_name>`. `pavucontrol` gives you graphical Playback, Recording, Output Devices, and Configuration tabs, which is where HDMI output and headphone jacks are selected; `pulsemixer` provides the same control in a terminal. Older programs that only speak ALSA can be routed through PulseAudio by installing `alsa-plugins-pulseaudio`.

## PipeWire and WirePlumber on Void Linux

PipeWire is the modern replacement that handles audio and video streams, cooperates with Flatpak applications, and supplies screen capture and screen sharing on Wayland through `xdg-desktop-portal`. Install the daemon, its session manager WirePlumber, and the compatibility pieces:

```bash
sudo xbps-install -S pipewire wireplumber pipewire-pulse pulseaudio-utils pavucontrol
```

Void removed the experimental `/etc/sv/pipewire`, `/etc/sv/wireplumber`, `/etc/sv/pipewire-pulse`, and `/etc/sv/pulseaudio` system services in 2023, so do not try to symlink them into `/var/service/`. Instead, start `pipewire` as your normal user from your graphical session, for example with `pipewire &` in `~/.xinitrc` before your compositor or window manager, or through `~/.config/autostart` if your environment supports the XDG autostart specification. PipeWire expects a D-Bus user session bus and a valid `XDG_RUNTIME_DIR`; if your window manager does not create one, launch the session with `dbus-run-session` and set `XDG_RUNTIME_DIR` to a directory such as `/run/user/$(id -u)` owned by your user with permissions `700`.

The Void Handbook recommends linking two example configuration snippets so PipeWire starts WirePlumber and the PulseAudio compatibility interface in the right order:

```bash
mkdir -p ~/.config/pipewire/pipewire.conf.d
ln -s /usr/share/examples/wireplumber/10-wireplumber.conf ~/.config/pipewire/pipewire.conf.d/
ln -s /usr/share/examples/pipewire/20-pipewire-pulse.conf ~/.config/pipewire/pipewire.conf.d/
```

After running `pipewire`, check `wpctl status` to confirm the daemon and session manager are alive, and `pactl info` to see `Server Name: PulseAudio (on PipeWire ...)`. That last line means ordinary PulseAudio clients are talking to PipeWire through `pipewire-pulse`. Remove the standalone `pulseaudio` package before enabling this compatibility layer so the two servers do not compete for `/dev/snd`.

## Choosing outputs and troubleshooting silence

When sound is missing, work from the bottom of the stack upward. Confirm `aplay -l` still sees a card, check `dmesg | grep -iE 'snd|firmware'` for driver or firmware errors, and verify `ls -l /dev/snd` shows your `audio` group. At the mixer layer, unmute every channel in `alsamixer`, especially `Master`, `PCM`, and any `Speaker` or `Headphone` control. If you use PipeWire, `wpctl status` and `wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%+` let you inspect and adjust the default output from a shell, while `pavucontrol` makes switching between laptop speakers, headphones, and HDMI straightforward; on PulseAudio, the equivalent commands are `pactl set-sink-volume @DEFAULT_SINK@ +5%` and `pactl set-default-sink`. A single program with no audio while others work usually has its stream muted or assigned to the wrong sink in the Playback tab of `pavucontrol`. Restarting the PulseAudio daemon with `pulseaudio -k` forces autospawn to recreate it, but on PipeWire you should restart `pipewire` instead because `pulseaudio -k` will not touch the compatibility interface.

For distribution-specific details, consult the Void Linux Handbook pages on [ALSA](https://docs.voidlinux.org/config/media/alsa.html), [PipeWire](https://docs.voidlinux.org/config/media/pipewire.html), and [PulseAudio](https://docs.voidlinux.org/config/media/pulseaudio.html), along with the upstream [PipeWire documentation](https://pipewire.org/).
