---
title: Advanced ADB Shell Commands for Android Devices
slug: adb-shell-commands-android
description: Practical guide to ADB shell commands for rooted and unrooted
  Android devices — installation, USB debugging, file transfer, screenshots,
  screen recording, simulated input, package inspection, run-as, dumpsys, and
  troubleshooting.
summary: Learn ADB from setup to advanced shell commands on Android devices —
  USB debugging, device targeting, getprop, push/pull, screenshots, input
  automation, run-as, packages, and dumpsys, with official docs and safety
  notes.
date: 2026-03-18T16:06:39+01:00
lastmod: 2026-12-28T08:58:00.000+01:00
tags:
  - adb
  - shell
  - Sysadmin
categories:
  - Android
keywords:
  - adb shell commands
  - android adb
  - adb debugging
  - android shell
  - root adb
  - adb input tap
  - adb dumpsys
draft: false
---

## Introduction

**Android Debug Bridge (`adb`)** is a command-line tool that lets your computer communicate with an Android device or emulator. According to the [official Android Debug Bridge documentation](https://developer.android.com/tools/adb), it is a client–server program made of three parts: a **client** on your computer (the `adb` command you run), a **server** on your computer that manages connections, and a **daemon (`adbd`)** running on the device that executes commands. Through it you can install and debug apps, transfer files, open a Unix shell on the device, capture screenshots and video, simulate taps and key presses, and inspect system services.

You do **not** need the full Android SDK or Android Studio to use ADB: the standalone [Android SDK Platform-Tools](https://developer.android.com/studio/releases/platform-tools) package contains `adb` and `fastboot`, and most Linux distributions package them too. This guide combines a structured walkthrough of the core ADB workflow — based on Ben Cadell's ADB commands walkthrough and the associated [easy-dumpsys](https://github.com/Kardelio/easy-dumpsys) tool — with a categorized reference of advanced shell commands for both **unrooted** and **rooted** devices.

> **Verification boundary:** The host used to write this guide is Void Linux with `adb` from the `android-tools` package (`Android Debug Bridge version 1.0.41`, `Version 36.0.1-android-tools`); running `adb devices -l` here returned an empty `List of devices attached`, because no phone or emulator is connected. Device-specific output below (serial numbers, `getprop` values, screen coordinates, `dumpsys` excerpts) is **illustrative** and drawn from documented syntax, not captured from a live device. No screenshots or invented terminal results are presented as real output.

## What you will learn

- How to install standalone Platform Tools, put `adb` on your `PATH`, and enable **USB debugging** via Developer options.
- How to read `adb devices -l` states (`device`, `offline`, `unauthorized`) and target a specific device with `-s SERIAL` or `$ANDROID_SERIAL`.
- How to inspect Android properties with `getprop` and use an interactive `adb shell` (including why `whoami` returns `shell`).
- How to copy files with `adb push` and `adb pull`, capture screenshots with `adb exec-out screencap -p`, and record video with `adb shell screenrecord`.
- How to discover tap coordinates with **Pointer location**, then automate taps, text, and key events with `adb shell input`.
- How to list packages with `pm`, read a debuggable app's private `shared_prefs` with `run-as`, and interpret fragment/activity state with `dumpsys activity <package>` (plus the third-party `easy-dumpsys` parser).
- Where the original command catalog remains valid, which commands are legacy/root-only, and what can soft-brick a device or break its security model.

## Prerequisites

- An Android phone, tablet, or emulator running ADB, plus a **USB cable** capable of data transfer (charge-only cables will not work).
- ADB installed on your computer. Choose one method:

| System | Install method |
| --- | --- |
| **Void Linux** | `doas xbps-install -S android-tools` (provides `/usr/bin/adb` and `/usr/bin/fastboot`) |
| **Debian / Ubuntu** | `sudo apt install android-tools-adb` |
| **Fedora** | `sudo dnf install android-tools` |
| **Arch Linux** | `sudo pacman -S android-tools` |
| **macOS (Homebrew)** | `brew install android-platform-tools` |
| **Windows / any OS** | Download the standalone [Platform Tools ZIP](https://developer.android.com/studio/releases/platform-tools), extract it, and add the `platform-tools` folder to `PATH` |

- On the Android device, enable Developer options and USB debugging as described in [Set up a device for development](https://developer.android.com/studio/run/device) and [Developer options](https://developer.android.com/studio/debug/dev-options):
  1. Open **Settings → About phone** (on some devices: **About emulated device** / **About tablet**) and tap **Build number** seven times until you see "You are now a developer!" (on Android 4.1 and lower, Developer options is shown by default).
  2. Open **Settings → System → Advanced → Developer options** (the path varies by Android version and manufacturer; use the Settings search bar for "developer options").
  3. Enable **USB debugging** (on Wear OS 6+, called **ADB debugging**).
  4. Connect the USB cable and **accept the RSA debugging fingerprint prompt** on the device. Until you accept it, `adb devices` shows `unauthorized`.
- For the `dumpsys` workflow, basic familiarity with Android packages (for example `com.example.app`) and a terminal pager such as `less` or `vim`.
- For wireless debugging on Android 11+: device and computer on the **same Wi-Fi network**. For file transfer without ADB enabled, see [Mount Android Phone on Linux — MTP File Transfer Guide](/tutorials/mount-android-phone-linux/).

## Explanation of important concepts

**Host commands vs device commands.** `adb devices`, `adb push`, `adb pull`, `adb install`, `adb exec-out`, and `adb -s SERIAL ...` run on your **computer**. Commands after `adb shell` (or inside an interactive `adb shell`) run on the **device**: `getprop`, `pm`, `am`, `input`, `dumpsys`, `logcat`, `wm`, `screencap`, `screenrecord`, `run-as`, and most `toybox` utilities. Everything after `adb shell` passes through the local shell *and* the device shell, so quoting is sometimes needed twice (official docs example: `adb shell setprop key "' two words '"`). Run `adb shell ls /system/bin` to list available device utilities.

**Device states and targeting.** `adb devices` reports each serial and its state: `device` means the daemon is reachable (the system may still be booting), `offline` means `adbd` is not responding, and `unauthorized` means the RSA debugging prompt has not been accepted. Add `-l` for the long description (`product:`, `model:`, `device:`, `usb:`), which helps tell multiple devices apart. When more than one device is attached, generic commands fail with `adb: more than one device/emulator`; insert `-s SERIAL` right after `adb` (for example `adb -s emulator-5554 shell`), or use `-d` for the single USB device, `-e` for the single TCP/IP device, or set `ANDROID_SERIAL`.

**Unrooted vs rooted shell.** An ordinary `adb shell` runs as the `shell` user. You can read and write `/sdcard` (shared external storage), query `getprop`, list packages with `pm`, dump services with `dumpsys`, and control input with `input`. Private app data under `/data/user/0/<package>` is blocked **unless** the app is debuggable, in which case `run-as <package>` switches to that app's identity — no root required. A rooted device or `userdebug`/`eng` build adds `su` (or `adb root`) and access to `/system`, `setenforce`, and kernel interfaces, at the cost of safety and OTA integrity.

**USB vs wireless ADB.** Android 11 (API level 30) and higher support **Wireless debugging** paired with `adb pair IP:PORT` and a pairing code or QR code. Older guides use `adb tcpip 5555` plus `adb connect DEVICE_IP:5555` after a USB session; this legacy method still exists on many devices but transmits unencrypted debugging traffic over the LAN, so prefer pairing on trusted networks.

**Official vs third-party tools.** `dumpsys` is an official Android system service diagnostic tool. `easy-dumpsys` (by Kardelio / Ben Cadell) is a **third-party** Bash script that parses `adb shell dumpsys activity <package>` into a shorter activity/fragment tree; it is not part of Android SDK Platform Tools. Review any third-party script before running it.

## Step-by-step implementation

The examples below use `emulator-5554` as the serial and `bk.yt.example` as an example package name, matching the walkthrough. Replace them with the values from **your** `adb devices -l` and `pm list packages` output; they are illustrative, not captured device output.

### 1. Confirm ADB is on your PATH

```sh
adb version
```

If you extracted Platform Tools manually, add its directory to your shell profile (see [Configuration examples](#configuration-examples)), or invoke it by absolute path such as `$HOME/Android/Sdk/platform-tools/adb version`. On this Void host, `adb version` reports `Android Debug Bridge version 1.0.41` / `Version 36.0.1-android-tools`.

### 2. List devices and check their state

```sh
adb devices
adb devices -l
```

Illustrative output shape (your serial and description will differ):

```text
List of devices attached
emulator-5554   device product:sdk_gphone model:Pixel device:generic_x86_64
```

A `device` state after accepting the RSA prompt means you can issue commands. If you see `unauthorized`, unlock the phone and accept the prompt; if you see `offline`, restart the ADB server (`adb kill-server && adb start-server`) and check the cable/driver. With several devices connected, target one explicitly:

```sh
adb -s emulator-5554 shell
```

### 3. Read device properties with `getprop`

```sh
adb shell getprop                            # every property on the device
adb shell getprop ro.build.version.release    # Android OS version (e.g. 11)
adb shell getprop ro.build.version.sdk        # API level (e.g. 30)
adb shell getprop ro.product.model            # device model
```

`adb shell getprop` without a key prints the full property table — useful for discovering keys such as `ro.build.version.release` and `ro.build.version.sdk` (the transcript's Android 11 / SDK 30 values are examples from an emulator, not universal).

### 4. Open an interactive device shell and create a file

```sh
adb shell
```

You are now inside the device's shell, not your computer's. Illustrative session (exit with `exit` or `Ctrl+D`):

```sh
whoami                    # shell
cd /sdcard
ls
touch temp.txt
echo hello > temp.txt
cat temp.txt              # hello
exit
```

`whoami` returning `shell` on the device versus your normal username back on the host is a quick way to tell which machine you are typing into. `/sdcard` is the shared storage area that appears in the device's Files app, so files created there are visible to both sides. On a non-rooted device, directories outside `/sdcard` (and app-private data) are restricted by Android permissions.

### 5. Push and pull files

```sh
adb push temp_dell.txt /sdcard/temp_dell.txt   # computer -> device
adb pull /sdcard/temp_dell.txt .               # device -> computer ('.' = current directory)
adb push --sync ./photos /sdcard/DCIM          # only files with different timestamps
adb push -n ./big.iso /sdcard/big.iso          # dry run, nothing written
```

Run `adb push` / `adb pull` from the host (outside `adb shell`). Change directory on the host before using `.` as the destination, or give an explicit local path. If MTP is not available or you already have USB debugging enabled, ADB is a reliable alternative; see [Mount Android Phone on Linux](/tutorials/mount-android-phone-linux/) for the MTP comparison.

### 6. Capture a screenshot and record the screen

```sh
adb exec-out screencap -p > pic.png
```

Use `exec-out`, not `shell`, to stream raw PNG bytes to your computer (official docs note that `shell` can mangle binary output); `-p` selects PNG format. To record video:

```sh
adb shell screenrecord --time-limit 30 /sdcard/vidfile.mp4
# interact with the device; press Ctrl+C to stop early
adb pull /sdcard/vidfile.mp4 .
```

Per the [Android Debug Bridge documentation](https://developer.android.com/tools/adb#screenrecord), `screenrecord` works on Android 4.4 (API 19)+, writes an MP4 file on the device, stops automatically after three minutes by default (max 180 seconds, configurable with `--time-limit`), records **no audio**, and does not support screen rotation during recording — rotate before starting or use `--size 1280x720` if native resolution fails on your device. Then `adb pull` copies the file to the host.

### 7. Discover coordinates and simulate user input

In **Settings → Developer options → Input**, enable **Show taps** (visual circle under each tap) and **Pointer location** (crosshair plus an x/y coordinate bar at the top of the screen), as documented in [Developer options](https://developer.android.com/studio/debug/dev-options). Touch the target button to read its coordinates, then:

```sh
adb shell input tap 538 1099          # illustrative x/y from the walkthrough
adb shell input text Hello            # types into the currently focused field
adb shell input text 'hello%sworld'   # %s produces a space
adb shell input keyevent 4            # KEYCODE_BACK (closes keyboard / goes back)
adb shell input keyevent 3            # KEYCODE_HOME
adb shell input keyevent 66           # KEYCODE_ENTER
adb shell input swipe 500 1500 500 400 300   # swipe with 300 ms duration
```

Key event numbers come from the official [KeyEvent constants](https://developer.android.com/reference/android/view/KeyEvent): `KEYCODE_HOME = 3`, `KEYCODE_BACK = 4`, `KEYCODE_POWER = 26`, `KEYCODE_ENTER = 66`. `input text` only types into a **focused** field — tap it first — and `%s` represents a space because a literal space ends the argument; escape shell metacharacters (`&`, `$`, `(`, `)`) for both shells. Combining `tap`, `text`, and `keyevent` lets you script repetitive login or QA flows instead of typing them by hand (see [Configuration examples](#configuration-examples)).

### 8. List packages and inspect a debuggable app's data

```sh
adb shell pm list packages | grep bk.yt.example
adb shell run-as bk.yt.example pwd
```

`pm` is Android's package manager. To read an app's local `shared_prefs` **without root**, the build must be debuggable (`android:debuggable="true"`), as explained in [Debug your app](https://developer.android.com/studio/debug), which recommends `run-as your-package-name pwd` as the compatibility check. Illustrative session:

```sh
adb shell run-as bk.yt.example
pwd                              # /data/user/0/bk.yt.example
ls
cd shared_prefs
ls                               # e.g. test.xml
cat test.xml
exit
```

`SharedPreferences` are stored as XML files here and can hold saved email addresses, tokens, or UI settings. For a production (non-debuggable) app, `run-as` fails with a "not debuggable" error; you would need root or `adb root` on a `userdebug`/`eng` build.

### 9. Inspect the activity and fragment stack with `dumpsys`

```sh
adb shell dumpsys -l                        # list available system services
adb shell dumpsys activity bk.yt.example    # filter activity output for one package
adb shell dumpsys activity bk.yt.example | less
adb shell dumpsys battery
adb shell dumpsys meminfo bk.yt.example
```

`dumpsys` dumps state from Android system services (official [dumpsys documentation](https://developer.android.com/tools/dumpsys)); without a service name the output is huge, so pass a service and optionally a package name, and pipe into `less` or `vim`. The `activity` dump includes added/active fragments, child fragment managers, fragment lifecycle state, and the view hierarchy (TextView, Button, etc.) — useful for confirming which screen is actually on top after navigation.

To make that output easier to read, Ben Cadell's [easy-dumpsys](https://github.com/Kardelio/easy-dumpsys) script parses `adb shell dumpsys activity <package>` into a compact activity/fragment tree. It supports an interactive package picker via optional `fzf`, or installation with `brew tap kardelio/easy-dumpsys && brew install easy-dumpsys` (or put the `easy-dumpsys` script from the repository on your `PATH`):

```sh
easy-dumpsys bk.yt      # unique package prefix is enough
easy-dumpsys            # opens fzf picker when fzf is installed
```

Treat `easy-dumpsys` as an unofficial convenience tool: it depends on the exact format of `dumpsys activity` output, which Android versions can change.

## Configuration examples

**Persistent `PATH` for standalone Platform Tools** (replace the directory with your actual extraction path):

```sh
# ~/.bashrc or ~/.zshrc (Linux/macOS)
export PATH="$PATH:$HOME/Android/Sdk/platform-tools"
```

Reload with `source ~/.bashrc` (or `source ~/.zshrc`). On Windows, add the extracted `platform-tools` folder to **Environment Variables → Path**. If that still fails, call the binary by absolute path to confirm ADB itself works before changing `PATH`.

**Select one device repeatedly** without repeating `-s`:

```sh
export ANDROID_SERIAL=emulator-5554
adb shell getprop ro.build.version.release
adb -s 0a388e93 push notes.txt /sdcard/       # -s overrides ANDROID_SERIAL
```

**Automated login / UI flow** (illustrative; never put real passwords in a script committed to git or typed into shell history — use a test account and a debuggable test build):

```sh
#!/bin/sh
set -eu
SERIAL=emulator-5554
PKG=bk.yt.example
adb -s "$SERIAL" shell am force-stop "$PKG"
adb -s "$SERIAL" shell monkey -p "$PKG" -c android.intent.category.LAUNCHER 1
sleep 2
adb -s "$SERIAL" shell input tap 538 1099       # login button (device-specific)
adb -s "$SERIAL" shell input text 'test@example.com'
adb -s "$SERIAL" shell input keyevent 66         # next field / submit
adb -s "$SERIAL" shell input text 'TestPassword123!'
adb -s "$SERIAL" shell input keyevent 66
```

Screen coordinates, delays, and key events are device- and app-specific; use **Pointer location** and `adb exec-out screencap -p` to calibrate them.

**Wireless debugging (Android 11+):** enable **Settings → Developer options → Wireless debugging → Pair using pairing code**, note the IP, port, and code, then:

```sh
adb pair 192.168.1.25:37829       # enter pairing code when prompted
adb connect 192.168.1.25:44421    # use the connection port shown under Wireless debugging
```

**Legacy TCP/IP method** (Android 10 and older; transmit only on a trusted network):

```sh
adb -d tcpip 5555
adb connect 192.168.1.25:5555
adb usb                           # switch back to USB
```

### Additional command reference (preserved from the original guide)

The commands below are device-shell commands unless prefixed with `adb`. Where a command is restricted on unrooted or modern Android, that limitation is noted; see [Troubleshooting](#troubleshooting) and [Security considerations](#security-considerations).

**Device info, display, battery, and logs (unrooted):**

```sh
getprop ro.product.model
uname -a
dumpsys battery
wm size && wm density
wm size 1080x1920 && wm density 420   # temporary override
wm size reset && wm density reset
logcat -d > /sdcard/log.txt
logcat ActivityManager:I *:S          # filter by tag:priority
adb logcat                            # from the host, without entering a shell
```

`dmesg` is restricted on many unrooted devices. `logcat` buffers can contain private data; see the [Logcat command-line tool](https://developer.android.com/tools/logcat).

**Package control (unrooted commands, with caveats):**

```sh
pm list packages -f                              # include APK paths
pm list packages | grep youtube
pm path com.package.name
pm clear com.package.name                        # clears app data
pm disable-user --user 0 com.package.name        # disable preinstalled app for current user
pm enable com.package.name
pm uninstall --user 0 com.package.name           # remove for current user only (no root)
pm grant com.package.name android.permission.CAMERA   # runtime permission only
```

`pm grant ... android.permission.READ_LOGS` from the original guide does **not** work on a normal unrooted device: `READ_LOGS` is a signature/privileged permission not for third-party apps ([Manifest.permission](https://developer.android.com/reference/android/Manifest.permission)). Also replace `adb install` / `adb uninstall` host commands with `adb install appname.apk` and `adb uninstall com.example.app` (add `-k` to keep app data).

**Activity manager and intent control:**

```sh
monkey -p com.package.name -c android.intent.category.LAUNCHER 1
am start -n com.pkg/.MainActivity
am start -a android.intent.action.VIEW -d https://example.com
am broadcast -a android.intent.action.BOOT_COMPLETED
am force-stop com.pkg
```

**Performance and networking diagnostics:**

```sh
top
cat /proc/meminfo
dumpsys thermalservice
dumpsys SurfaceFlinger --latency
dumpsys cpuinfo
ip addr show wlan0
ip route
ping -c 3 1.1.1.1
toybox netstat -tulpn        # 'netstat' is absent on some Android builds
```

`getprop net.dns1` from the original guide is legacy and often unset on modern Android; `ip route` and `dumpsys connectivity` are more reliable.

**Shared storage (unrooted):**

```sh
ls /sdcard
cp /sdcard/file.txt /sdcard/Download/
find /sdcard -name '*.mp4'
```

**Root-only / legacy commands (rooted devices or `userdebug`/`eng` builds only):**

```sh
adb shell
su                                  # or: adb root (userdebug/eng builds only)
mount -o rw,remount /               # may fail on modern read-only/dynamic-partition systems
mount | grep system
getenforce
setenforce 0                        # permissive SELinux temporarily; weakens security
setprop debug.hwui.renderer skiagl
echo performance > /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
pm uninstall com.package.name       # full uninstall requires elevated privileges
rm -rf /system/app/AppName          # dangerous; prefer pm uninstall
```

`echo 0 > /sys/devices/system/cpu/cpu5/online` (disable a CPU core) and `rm /data/system/batterystats.bin` ("battery calibration") from the original guide are device-specific legacy tweaks: the CPU path does not exist on every device, and deleting `batterystats.bin` has no calibration effect on modern Android battery management — avoid them.

**Backup and restore (deprecated):**

```sh
adb backup -apk -all -f backup.ab
adb restore backup.ab
```

Both commands are deprecated, and since **Android 12 (API 31)** app data is excluded from `adb backup` unless the app is debuggable ([Android 12 behavior changes](https://developer.android.com/about/versions/12/behavior-changes-12#adb-backup-restrictions)). Do not rely on them for phone backups.

## Verification

Run these checks after setup; replace `emulator-5554` with your real serial:

```sh
adb version                                        # confirms client installation
adb devices -l                                     # serial present with state 'device'
adb -s emulator-5554 shell getprop ro.build.version.release
adb -s emulator-5554 shell wm size
adb -s emulator-5554 shell dumpsys -l | head       # dumpsys service list is reachable
adb -s emulator-5554 exec-out screencap -p > /tmp/adb-check.png
file /tmp/adb-check.png                            # should identify a PNG file
```

Observed on the Void Linux writing host (2026-12-28): `adb version` → `Android Debug Bridge version 1.0.41` / `Version 36.0.1-android-tools`, and `adb devices -l` → `* daemon not running; starting now at tcp:5037`, `* daemon started successfully`, `List of devices attached` (empty). No Android device was attached, so the checks above are documented rather than captured from a device.

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| `adb: command not found` | ADB is not on `PATH`. Add the `platform-tools` directory (see [Configuration examples](#configuration-examples)) or call its absolute path; verify with `adb version`. |
| `unauthorized` in `adb devices` | Unlock the device and accept the RSA debugging prompt. To reset trust, use **Revoke USB debugging authorizations** in Developer options and reconnect. |
| `offline` in `adb devices` | `adbd` is not responding. Try a different USB cable/port, `adb kill-server && adb start-server`, and re-enable USB debugging. |
| `no permissions (user in plugdev)` on Linux | Your user lacks udev permission for the device's USB VID/PID. Check `lsusb`, install/configure your distribution's Android udev rules, re-plug the device, and run `adb kill-server`. (Void's `android-tools` package does not ship a custom Android udev rules file, so OEM-specific IDs may need a local `/etc/udev/rules.d/` rule.) |
| `error: more than one device/emulator` | Attach `-s SERIAL` (from `adb devices -l`), or set `ANDROID_SERIAL`. |
| `error: no devices/emulators found` | Confirm USB debugging is enabled, the cable carries data, and the RSA prompt was accepted; for wireless mode, re-run `adb pair` / `adb connect` (or `adb tcpip 5555` on older Android). |
| `run-as: package ... is not debuggable` | `run-as` only works for apps built with `android:debuggable="true"` on user builds. Use your debug build variant, or root/`userdebug` for release builds — and never ship a debuggable production APK. |
| `input text` drops spaces or characters | Write spaces as `%s` (`hello%sworld`), tap the field first, and escape shell metacharacters for both the host and device shells (`adb shell input text "'two words'"`). |
| `screenrecord` fails, is black, or cuts off | `--time-limit` defaults to and caps at 180 seconds; there is no audio; rotation during recording is unsupported. Try `--size 1280x720 --bit-rate 6000000`, keep the screen upright, and pull the file with `adb pull`. |
| `adb backup` produces an empty `.ab` | Deprecated and restricted since Android 12 for apps targeting API 31+ unless debuggable. Use proper app backup APIs or device-to-device transfer instead. |
| `pm grant ... READ_LOGS` / `dmesg` / `mount -o rw,remount /` fails | These need signature privileges or root; unrooted `shell` cannot access them. Modern Android also uses read-only system partitions and dynamic partitions. |

## Security considerations

- **USB debugging is powerful.** It grants shell-level access over USB; an unlocked device with debugging enabled and an authorized host can be fully controlled. Disable USB debugging and Wireless debugging when you are not developing.
- **Verify RSA fingerprints and revoke old authorizations.** Only accept the fingerprint of your own computer, avoid **Always allow from this computer** on shared or public machines, and periodically use **Revoke USB debugging authorizations** in Developer options (and **Forget** paired workstations under Wireless debugging).
- **Keep wireless ADB off untrusted networks.** Android 11+ pairing requires being on the same network and should be used only on networks you control; legacy `adb tcpip 5555` exposes an unauthenticated debugging port on the LAN.
- **Never ship `android:debuggable="true"` in a release build**, because it lets `run-as`, debugging, and (on Android 12+) `adb backup` read private app data — the [android:debuggable security guidance](https://developer.android.com/topic/security/risks/android-debuggable) explicitly warns against it.
- **Protect credentials used in input automation.** Do not hard-code real passwords in scripts, shell history, screenshots, or screen recordings; use dedicated test accounts and remove `test.xml`/`shared_prefs` dumps containing personal data after troubleshooting.
- **Root-only commands carry real risk.** Remounting or deleting files in `/system` or `/vendor`, disabling CPU cores, or running `setenforce 0` can soft-brick a device, break OTA updates, cause bootloops, or disable SELinux protections. Back up before modifying system partitions and prefer `pm disable-user` / `pm uninstall --user 0` over deleting APK directories.
- **Third-party tools need review.** `easy-dumpsys` runs against your device's `dumpsys` output; read its source before trusting it with diagnostic data, and redact package names or user data when posting logs publicly.

## Conclusion

ADB lets you drive an Android device from your computer without Android Studio: install standalone Platform Tools, enable Developer options and USB debugging, check `adb devices -l`, and target a single device with `-s SERIAL` when several are attached. From there, `getprop`, an interactive `adb shell`, `adb push`/`pull`, `adb exec-out screencap -p`, `adb shell screenrecord`, `input tap`/`text`/`keyevent`, `pm`, `run-as`, and `dumpsys activity <package>` cover most day-to-day automation and debugging needs. Prefer Android 11+ wireless pairing over legacy `adb tcpip`, keep `android:debuggable` out of production builds, and treat root-only tweaks as destructive operations. For MTP file transfer instead of ADB, see [Mount Android Phone on Linux](/tutorials/mount-android-phone-linux/).

## Official references

- [Android Debug Bridge (adb)](https://developer.android.com/tools/adb) — client/server model, `devices -l`, shell quoting, `push`/`pull`, `screencap`, `screenrecord`, wireless debugging.
- [Run apps on a hardware device](https://developer.android.com/studio/run/device) and [Enable developer options](https://developer.android.com/studio/debug/dev-options) — USB/Wi-Fi setup, Build number taps, Show taps, Pointer location.
- [Android SDK Platform-Tools release notes / downloads](https://developer.android.com/studio/releases/platform-tools).
- [dumpsys](https://developer.android.com/tools/dumpsys) and [Logcat command-line tool](https://developer.android.com/tools/logcat).
- [Debug your app](https://developer.android.com/studio/debug) — `run-as` and debuggable builds; [android:debuggable security risks](https://developer.android.com/topic/security/risks/android-debuggable).
- [KeyEvent constants](https://developer.android.com/reference/android/view/KeyEvent) — `KEYCODE_HOME`, `KEYCODE_BACK`, `KEYCODE_ENTER`, `KEYCODE_POWER`; [Manifest.permission.READ_LOGS](https://developer.android.com/reference/android/Manifest.permission).
- [Behavior changes: Apps targeting Android 12 — ADB backup restriction](https://developer.android.com/about/versions/12/behavior-changes-12#adb-backup-restrictions); [Android CLI skill (text input)](https://developer.android.com/agents/skills/devtools/android-cli/skill).
- Third-party: [Kardelio/easy-dumpsys](https://github.com/Kardelio/easy-dumpsys) (GPL-3.0, based on Ben Cadell's `dumpsys activity <package>` parsing approach).
- Related guides on this site: [Mount Android Phone on Linux — MTP File Transfer Guide](/tutorials/mount-android-phone-linux/).
