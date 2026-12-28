---
title: "Runit Service Management and User Administration on Void Linux: A-to-Z Guide"
slug: runit-service-management-void-linux
description: Learn runit service management and Linux user administration on
  Void Linux. Step-by-step commands for sv, run scripts, svlogd logging, users,
  groups, permissions, and doas.
summary: Complete Void Linux guide to runit service supervision and user
  administration. Covers sv, runsvdir, run scripts, svlogd, users, groups,
  permissions, and doas.
date: 2026-03-18T16:06:36+01:00
lastmod: 2026-12-28T09:14:00.000+01:00
tags:
  - service-management
  - user-administration
categories:
  - System Administration
  - Void Linux
keywords:
  - runit void linux
  - void linux service management
  - sv command
  - void linux users and groups
  - doas configuration
draft: false
---

## Introduction

**Void Linux uses runit, not systemd.** Service management therefore revolves around small supervision processes, executable `run` scripts, and symbolic links in a service directory rather than unit files and `systemctl`.

This guide connects two related administration skills:

1. **Service supervision** — how PID 1, `runsvdir`, `runsv`, `sv`, `chpst`, and `svlogd` start, monitor, log, and restart daemons.
2. **User and permission administration** — how UIDs, GIDs, `/etc/passwd`, `/etc/shadow`, permissions, ACLs, and `doas` control who may run what.

They meet in day-to-day system administration: a well-managed daemon runs in the foreground under a dedicated unprivileged account, writes to a supervised log, and can be controlled with a single `sv` command.

**About the examples in this guide:** commands were checked on a Void Linux host (runit as PID 1, shadow-utils, `doas`, `svlogd`, `adb`/`android-tools` host context). Read-only inspection of the live system and an isolated test service created under `/tmp/opencode` produced the real outputs quoted below. Account creation and changes to live services are shown as documented procedures, not as actions performed on that host. Where output depends on your hardware, user names, or daemon, it is labelled as illustrative.

## What you will learn

| Area | Skills you will practice |
| --- | --- |
| Boot and supervision | Explain PID 1, Void's three runit stages, and the roles of `runsvdir`, `runsv`, `sv`, `svlogd`, `chpst`, and `utmpset` |
| Service directories | Distinguish `/etc/sv/`, `/etc/runit/runsvdir/default/`, `/etc/runit/runsvdir/current`, and `/var/service/` |
| Daily control | Use `sv status`, `up`, `down`, `restart`, `once`, `start`, `stop`, `pause`, `cont`, `hup`, and `check` |
| Enablement | Enable and disable services with symlinks, and understand the `down` file |
| Custom services | Write a foreground `run` script, a `log/run` script with `svlogd`, a readiness `check` script, and use `chpst` to drop privileges |
| Accounts | Create, modify, lock, and remove users and groups; read `/etc/passwd`, `/etc/shadow`, `/etc/group`, and `/etc/login.defs` |
| Permissions | Apply `chmod`, `chown`, `umask`, SUID/SGID/sticky bits, and ACLs |
| Privileges | Configure `/etc/doas.conf`, understand `wheel`, `sudo`, and least privilege |
| Per-user services | Use Turnstile (`~/.config/service/`) or a per-user `runsvdir` |
| Recovery | Diagnose failed starts, restart loops, permission errors, and missing logs |

## Prerequisites

- A working **Void Linux** installation using runit (the commands below are Void-specific where noted).
- A user account in the `wheel` group with a working `doas` configuration, or root access. Most service and account changes require privileges; `sv status` and `id` can be run unprivileged, but reading full supervision status on Void requires root (see [Troubleshooting](#troubleshooting)).
- Familiarity with a shell, file paths, and basic `ls`, `cat`, and `chmod`.
- Optional packages on Void:
  - `acl-progs` for `getfacl` and `setfacl` (the `acl` library alone does not install these utilities).
  - `socklog` for Void's default system log socket and `svlogd` log directories; check with `sv status socklog-unix`.
- A recovery path if you administer the machine remotely: do not change runlevels, SSH settings, or network services over a single SSH session without another way in.

For related Void administration tasks, see [Void Linux: list installed packages](/linux/void-linux-list-packages/), [install local XBPS packages](/linux/install-local-xbps-packages/), and [clean the XBPS cache](/tutorials/xbps-clean-cache-void-linux/).

## Explanation of important concepts

### The boot process and PID 1

1. **Firmware (BIOS/UEFI)** initializes the hardware.
2. **Bootloader** loads the Linux kernel.
3. **Kernel** initializes memory, devices, and kernel subsystems.
4. **Init system (PID 1)** starts userspace initialization and service supervision.
5. **System services** bring up logging, udev, networking, SSH, and scheduling.
6. **Login environment** lets users authenticate and start applications.

PID 1 is the first userspace process. It adopts orphaned processes and coordinates shutdown. On a standard Void system it is `runit`:

```bash
ps -p 1 -o pid,comm,args
```

Observed on the test host:

```text
  PID COMMAND         COMMAND
    1 runit           runit
```

(The two `COMMAND` columns are normal: `comm` is the short process name and `args` is the full command line.)

### Void's three runit stages

Runit initialization has three stages. Void ships its own scripts in `/etc/runit/`; other distributions using runit may organize them differently.

| Stage | Void script | What it does |
| --- | --- | --- |
| 1 — system initialization | `/etc/runit/1` | Prints the welcome message, reads `/etc/rc.conf`, and sources one-time scripts from `/etc/runit/core-services/*.sh` (mounts, device setup, kernel modules, and similar tasks) |
| 2 — service supervision | `/etc/runit/2` | Runs `/etc/rc.local` if executable, calls `runsvchdir` for the selected runlevel, then `exec`s `runsvdir -P /run/runit/runsvdir/current` |
| 3 — shutdown | `/etc/runit/3` | Sources `/etc/runit/shutdown.d/*.sh` to stop services and clean up before reboot or poweroff |

Stage 2 is where you work as an administrator: `runsvdir` watches a directory of service directories and keeps a `runsv` supervisor running for each one.

### How runit compares with other init systems

| Feature | Runit | systemd | OpenRC |
| --- | --- | --- | --- |
| Init system | Yes | Yes | Yes |
| Service supervision | Built in (`runsv` per service) | Built in (per-unit cgroups) | Optional/different model (`supervise-daemon`) |
| Service definitions | Executable `run` scripts in directories | Declarative unit files | Init scripts |
| Dependency handling | Manual/readiness checks | Extensive declarative dependencies | Dependency metadata in init scripts |
| Complexity | Relatively low | High | Moderate |
| Common examples | Void Linux | Debian, Fedora, Arch | Alpine Linux, Gentoo |

Runit is a process-supervision architecture, not merely a command for starting daemons. Its trade-off is that service ordering is your responsibility rather than something expressed in unit files.

### The runit components

| Component | Responsibility |
| --- | --- |
| `runit` | PID 1 init process; runs the stage scripts |
| `runsvdir` | Watches a services directory and launches one `runsv` per entry |
| `runsv` | Supervises a single service: starts `run`, restarts it on unexpected exit, handles control signals, and manages an optional `log` service |
| `sv` | Sends commands to `runsv` over its control FIFO and reports status |
| `svlogd` | Reads log data from standard input, timestamps it, and rotates log files |
| `chpst` | Changes UID, GID, supplementary groups, environment, resource limits, or root before executing a program |
| `utmpset` | Marks a terminal line logged out in `utmp`/`wtmp`; Void's `agetty-tty*` `finish` scripts call `utmpset -w "$tty"` |

The supervision tree looks like this:

```text
runit (PID 1)
└── runsvdir -P /run/runit/runsvdir/current
    ├── runsv → sshd      (+ optional log/run → svlogd)
    ├── runsv → crond
    └── runsv → myservice (+ log/run → svlogd)
```

`runsv` uses `exec` in `run` scripts so the daemon itself is the supervised child. If the daemon exits unexpectedly, `runsv` starts it again; if a `log/run` service exists, `runsv` pipes the main service's standard output and standard error into `svlogd`.

### Service directories and the `/var/service` chain

Three paths matter on Void:

| Path | Purpose |
| --- | --- |
| `/etc/sv/` | **Available** service definitions installed by packages or by you |
| `/etc/runit/runsvdir/default/` | Services enabled in the normal `default` runlevel |
| `/etc/runit/runsvdir/current` | Symlink to the active runlevel (managed by `runsvchdir`) |
| `/var/service/` | Stable symlink to the active services directory |

On the test host the chain resolves as follows:

```bash
readlink /var/service          # ../run/runit/runsvdir/current
readlink -f /var/service       # /etc/runit/runsvdir/default
ls -la /etc/runit/runsvdir/
```

Observed result:

```text
lrwxrwxrwx 1 root root  7 Nov 18 09:08 current -> default
drwxr-xr-x 2 root root 4096 Dec 23 14:43 default
lrwxrwxrwx 1 root root  6 Nov 18 09:07 previous -> single
drwxr-xr-x 2 root root 4096 Apr 24  2025 single
```

- `/etc/sv/sshd` is the **definition** (its `run` script and optional `log/`, `check`, `finish`, `down` files).
- `/var/service/sshd -> /etc/sv/sshd` is the **enablement link**: `runsvdir` sees it and starts a `runsv` supervisor.
- Removing the link disables the service at boot without uninstalling the package or deleting the definition.
- The `single` runlevel runs `sulogin` and the steps needed to rescue the system; `runsvchdir` copies `current` to `previous` before repointing `current`. Add a different runlevel name to the kernel command line to boot into it.

### Startup ordering, dependencies, and readiness

Runit has no declarative dependency graph such as systemd's `After=` or `Requires=`. If a web application needs a database and a network connection, you coordinate that through application-level retry logic, readiness checks, or an explicit startup script. Distinguish **process startup** from **application readiness**: a database process can be running before it accepts connections. An optional `check` script in the service directory lets `sv check`, `sv start`, and `sv restart` report whether the service is actually available (exit `0` means ready).

### Users, groups, UID, and GID

Linux identifies accounts numerically:

- **UID (User Identifier)** identifies a user. UID `0` is `root`.
- **GID (Group Identifier)** identifies a group. Each account has one primary GID and can have supplementary group memberships.
- **System accounts** usually have low UIDs and a non-login shell; **normal user accounts** usually start at `UID_MIN` from `/etc/login.defs`. These ranges are distribution-dependent.

On the test host, `UID_MIN=1000`, `UID_MAX=60000`, `GID_MIN=1000`, and `GID_MAX=60000`, while `wheel` has GID `4` and `nobody` has UID `99`. Do not assume `wheel` is GID `10` or that `1000` is universal.

### Account database files

| File | Purpose |
| --- | --- |
| `/etc/passwd` | Account name, UID, primary GID, GECOS field, home directory, login shell |
| `/etc/shadow` | Password hashes and password-aging fields (root-only) |
| `/etc/group` | Group name, password placeholder, GID, supplementary members |
| `/etc/gshadow` | Protected group administration information (root-only) |
| `/etc/login.defs` | UID/GID ranges, `UMASK`, `CREATE_HOME`, and other defaults |
| `/etc/skel/` | Template files copied into a new home directory by `useradd -m` |
| `/etc/shells` | List of valid login shells shown by `chsh -l` |

A real `/etc/passwd` entry from the test host:

```text
youcef:x:1000:1000:Youcef:/home/youcef:/bin/bash
```

The seven fields are: username, password placeholder (`x` means hashes live in `/etc/shadow`), UID, primary GID, GECOS/comment, home directory, and login shell. A real `/etc/group` entry is `wheel:x:4:youcef` (name, password placeholder, GID, supplementary members). Never share `/etc/shadow` or `/etc/gshadow`.

### Permissions, umask, and ACLs

Every file has three permission classes — owner (`u`), group (`g`), and others (`o`) — and three basic bits: read (`4`), write (`2`), and execute (`1`). `chmod 755 script.sh` therefore produces `rwxr-xr-x`; `644` is typical for data files and `600` for private credentials.

`umask` **removes** bits from newly created objects. With the default `0022` seen on the test host, new files start at `666 & ~022 = 644` and directories at `777 & ~022 = 755`.

Three special bits extend the model:

| Bit | Effect |
| --- | --- |
| SUID (`chmod u+s program`) | Runs an executable with the file owner's effective UID |
| SGID (`chmod g+s dir`) | On a directory, new entries inherit its group ownership; on an executable, uses the file's group effective GID |
| Sticky (`chmod +t dir`) | In a shared writable directory, only the file owner or root may delete or rename entries |

`/tmp` uses the sticky bit — observed on the host as `drwxrwxrwt`. POSIX ACLs (`getfacl`, `setfacl`) allow per-user or per-group rules beyond owner/group/others when the filesystem and the `acl-progs` package support them.

### User environments and login sessions

A login session involves authentication, account validation, session initialization, environment variables, resource limits, and process creation — not just starting a shell. Home directories store personal configuration such as `.profile` (login shell environment), `.bash_profile`, `.bashrc` (interactive Bash), and `.zshrc` (interactive Zsh); which files are read depends on the shell and whether the session is a login or interactive shell. On Void, `agetty` provides virtual-terminal login prompts through services such as `agetty-tty1` (`sv status agetty-tty1`). Per-user runit services are covered in [Configuration examples](#configuration-examples).

### `doas`, `sudo`, and the `wheel` group

Void installs `sudo`, but it is not configured by default; `doas` is the usual privilege tool. `/etc/doas.conf` holds rules such as `permit persist :wheel`, which lets members of `wheel` run commands as root after authenticating and caches the authentication for a short time. The file should be owned by `root:root` with mode `0600`.

`wheel` is a **group**, not an account; `root` is an **account**. Joining `wheel` does not take effect in a shell opened before the change — start a new login session.

## Step-by-step implementation

The steps below use `doas` for privileged commands. Substitute `sudo` or root if that is how your machine is configured. Commands labelled **Void-specific** rely on Void's paths or packages.

### Step 1: Inspect the system (read-only)

```bash
ps -p 1 -o pid,comm,args
pstree -p | head -20
ps aux | grep '[r]unsvdir'
readlink -f /var/service
ls -la /etc/sv/ | head -30
ls -la /var/service/
```

On this host, `ps aux | grep '[r]unsvdir'` shows `runsvdir -P /run/runit/runsvdir/current` — note that it watches `/run/runit/runsvdir/current`, not `/var/service` directly. Brackets around the first letter of `runsvdir` prevent `grep` from matching its own command line.

### Step 2: Control services with `sv`

```bash
sv status sshd
doas sv status /var/service/*
```

`sv` takes a service name (looked up under `/var/service/`) or a service directory path. The most useful commands are:

| Command | Effect |
| --- | --- |
| `sv status SERVICE` | Report current state and the appendant log service, if any |
| `sv up SERVICE` | Start the service if down; restart it if it stops |
| `sv down SERVICE` | Send TERM and CONT, then keep the service down until explicitly started |
| `sv restart SERVICE` | Send `term`, `cont`, `up`, and wait up to 7 seconds (uses `./check` if present) |
| `sv once SERVICE` | Start the service if down; do **not** restart it when it stops |
| `sv start` / `sv stop` | LSB-compatible `up`/`down` with a wait and status report |
| `sv pause` / `sv cont` | Send `STOP` / `CONT` to the running process |
| `sv hup` / `sv term` / `sv kill` | Send `HUP` / `TERM` / `KILL` (also `alarm`, `interrupt`, `quit`, `1`, `2`) |
| `sv check SERVICE` | Wait up to 7 seconds for the requested state; run `./check` if present |
| `sv exit SERVICE` | Stop the service and shut down its `runsv` supervisor |

For example:

```bash
doas sv up sshd
doas sv restart sshd
doas sv down sshd
doas sv hup sshd
```

**Stopping is not disabling.** `sv down sshd` leaves the `/var/service/sshd` symlink in place, so `sv up sshd` starts it again and it normally returns after reboot. `SIGHUP` does not universally mean "reload configuration"; check the daemon's documentation before sending it.

Another permanent mechanism is a `down` file inside the service definition:

```bash
doas touch /etc/sv/myservice/down
doas rm /etc/sv/myservice/down
```

With `down` present, `runsvdir` still supervises the service but starts it in the down state. This is different from `sv down`, which is a runtime command sent to an already-running supervisor.

### Step 3: Enable and disable services permanently

Void-specific:

```bash
# Confirm the service definition exists
ls -la /etc/sv/sshd/

# Enable (starts on boot and starts now through runsvdir)
doas ln -s /etc/sv/sshd /var/service/

# Confirm the link and status
ls -l /var/service/sshd
doas sv status sshd

# Disable (removes only the link)
doas rm /var/service/sshd
```

The last command does not delete `/etc/sv/sshd` or uninstall OpenSSH. If you still need the service stopped immediately, run `doas sv down sshd` before or instead of removing the link.

### Step 4: Create a supervised test service

A service directory needs only one mandatory file: an executable `run` script that starts the program **in the foreground** and uses `exec` so `runsv` supervises the application directly.

```bash
doas mkdir -p /etc/sv/myservice
doas tee /etc/sv/myservice/run <<'EOF'
#!/bin/sh
exec /usr/bin/sleep infinity
EOF
doas chmod 755 /etc/sv/myservice/run
doas ln -s /etc/sv/myservice /var/service/
doas sv status myservice
```

The expected state is `run: myservice: (pid ...) ...`. Clean up the demonstration when finished:

```bash
doas sv down myservice
doas rm /var/service/myservice
```

Why foreground matters: a script such as `#!/bin/sh` followed by `/usr/bin/mydaemon &` backgrounds the daemon and lets the shell exit immediately. `runsv` then sees the supervised process die and repeatedly restarts it. Use the application's foreground flag (`--foreground`, `--no-daemon`, `-f`, or similar) instead.

An optional `finish` script runs when the supervised process exits; Void's `/etc/sv/agetty-tty1/finish` uses it to call `exec utmpset -w $tty` for login accounting.

### Step 5: Add `svlogd` logging

Create a `log/run` script inside the service directory. This matches the pattern used by Void's own services such as `/etc/sv/ollama/log/run`:

```bash
doas mkdir -p /etc/sv/myservice/log /var/log/myservice
doas tee /etc/sv/myservice/log/run <<'EOF'
#!/bin/sh
exec svlogd -tt /var/log/myservice
EOF
doas chmod 755 /etc/sv/myservice/log/run
```

`-tt` prefixes each line with a human-readable, sortable UTC timestamp (`YYYY-MM-DD_HH:MM:SS.xxxxx`). `svlogd` writes `current` and rotates older files to `@timestamp.s`. Set the log directory's ownership deliberately so the `log/run` process can write to it — never make `/var/log` world-writable. Void's default system logger, `socklog-unix`, uses `svlogd -ttt /var/log/socklog/*` for kernel, daemon, and message logs.

### Step 6: Run the service as a dedicated user

Running every daemon as root turns a single application bug into a full system compromise. Create a system account with a non-login shell (Void-specific path `/usr/bin/nologin`):

```bash
doas useradd -r -s /usr/bin/nologin myservice
id myservice
getent passwd myservice
```

`-r` creates a system account using the `SYS_UID_MIN`–`SYS_UID_MAX` range in `/etc/login.defs`, with no aging information, and **never** creates a home directory even when `CREATE_HOME=yes` (add `-m` explicitly if you need one).

Then drop privileges in `run` with `chpst`:

```sh
#!/bin/sh
exec chpst -u myservice:myservice \
    /usr/bin/mydaemon --foreground
```

`chpst -u user:group` sets the UID and GID from `/etc/passwd` and `/etc/group`. If the daemon needs supplementary groups, `chpst` does not look them up on its own; pass a colon-separated list generated as in Void's [per-user services documentation](https://docs.voidlinux.org/config/services/user-services.html):

```sh
#!/bin/sh
USER="myservice"
groups="$(id -Gn "$USER" | tr ' ' ':')"
exec chpst -u "$USER:$groups" /usr/bin/mydaemon --foreground
```

### Step 7: Create and administer users and groups

Create a normal user with a home directory and a password:

```bash
doas useradd -m -s /bin/bash -c "Test User" ali
doas passwd ali
id ali
ls -la /home/ali
```

Common `useradd` options:

| Option | Meaning |
| --- | --- |
| `-m` / `-M` | Create / do not create the home directory |
| `-d DIR` | Set the home directory path |
| `-s SHELL` | Set the login shell (must be listed in `/etc/shells` for normal users) |
| `-u UID` | Specify a numeric UID |
| `-g GROUP` | Set the primary group |
| `-G GROUPS` | Set supplementary groups (comma-separated) |
| `-r` | Create a system account; no home directory unless `-m` is also given |
| `-c TEXT` | Set the GECOS/comment field |

Modify accounts with `usermod`:

```bash
doas usermod -s /bin/zsh ali
doas usermod -d /home/ali-new -m ali
doas usermod -g developers ali
doas usermod -aG wheel ali
```

**Always use `-aG` to add a supplementary group.** `usermod -G wheel ali` without `-a` *replaces* the entire supplementary group list.

Lock, unlock, inspect, and remove accounts:

```bash
doas passwd -l ali
doas passwd -S ali
doas passwd -u ali
doas userdel ali          # account only
doas userdel -r ali       # account, home directory, and mail spool where applicable
```

`passwd -l` locks the password hash; it does not necessarily block SSH public-key authentication or other mechanisms. Check what authentication methods remain enabled before relying on it. Before `userdel -r`, confirm the user does not own services or data you still need.

Group administration:

```bash
doas groupadd developers
getent group developers
doas usermod -aG developers ali
groups ali
doas gpasswd -d ali developers      # if gpasswd is installed
doas groupmod -n programmers developers
doas groupdel developers
```

A group that is still a user's primary GID generally cannot be deleted. Group membership changes take effect in new login sessions.

To list or change the login shell:

```bash
chsh -l
cat /etc/shells
chsh -s /bin/bash            # your own account
doas chsh -s /bin/bash ali   # another user
```

### Step 8: Set permissions and configure `doas`

```bash
chmod u+x script.sh
chmod 755 script.sh
chmod 644 notes.txt
chmod 600 ~/.ssh/id_ed25519
ls -l script.sh
umask
```

`chmod` changes permissions; `chown` changes ownership:

```bash
doas chown ali file.txt
doas chown ali:developers file.txt
doas chown -R ali:developers /home/ali/project
```

Be cautious with recursive ownership changes on system directories — they can break services and security boundaries.

Special bits and ACLs (Void-specific: install `acl-progs` first):

```bash
chmod u+s /path/to/program
chmod g+s /path/to/shared-directory
chmod +t /path/to/shared-directory
ls -ld /tmp

doas xbps-install -S acl-progs
getfacl project/
doas setfacl -m u:ali:rwx project/
doas setfacl -x u:ali project/
```

To allow `wheel` members to use `doas` (Void-specific):

```bash
doas tee /etc/doas.conf <<'EOF'
permit persist :wheel
EOF
doas chown root:root /etc/doas.conf
doas chmod 600 /etc/doas.conf
doas doas -C /etc/doas.conf
```

`doas -C` parses and checks the configuration without executing a command. Run it with `doas` (or as root) because `/etc/doas.conf` is `0600 root:root`; an unprivileged `doas -C /etc/doas.conf` fails with `could not open config file ...: Permission denied`. Note that on this host `/etc/doas.conf` already existed; overwrite it only if you intend to replace the existing policy. See `doas.conf(5)` for `nopass`, `nolog`, `keepenv`, `as`, and `cmd` restrictions.

## Configuration examples

### Minimal foreground service with logging

`/etc/sv/myservice/run`:

```sh
#!/bin/sh
exec chpst -u myservice:myservice /usr/bin/mydaemon --foreground
```

`/etc/sv/myservice/log/run`:

```sh
#!/bin/sh
exec svlogd -tt /var/log/myservice
```

Both files need mode `755`, and `/var/log/myservice` must be writable by the identity running `log/run`. Enable with `doas ln -s /etc/sv/myservice /var/service/`.

### Supervised but not auto-started, with a readiness check

Create `/etc/sv/myservice/down` to keep the service supervised without automatic startup, and add an executable `check` script to distinguish "process running" from "application ready":

```sh
#!/bin/sh
# /etc/sv/myservice/check
exec mydaemon-cli ping >/dev/null 2>&1
```

`sv check myservice`, `sv start myservice`, and `sv restart myservice` use `./check` when it exists: exit status `0` means available. For example, a database process can be up before it accepts connections, so a readiness probe tells you more than `sv status`.

### Per-user services on Void

Void documents two approaches:

- **Turnstile** (session-based, with access to graphical and D-Bus session variables): place user services in `~/.config/service/`, for example `~/.config/service/myapp/run`. Turnstile creates `~/.config/service/turnstile-ready` on first login; list services that must start before login completes in its `conf` file (for example `core_services="dbus foo"`). To expose session environment variables, wrap the `exec` line with `exec chpst -e "$TURNSTILE_ENV_DIR" myapp`, and update the envdir with `turnstile-update-runit-env DISPLAY XAUTHORITY`.
- **A system-level `runsvdir-<username>` service** (starts at boot, without graphical session access): runs `runsvdir` as your user against `$HOME/service`, using `chpst -u "$USER:$groups"` with a colon-separated group list. Control user services with `SVDIR=~/service sv restart myapp` or `sv status ~/service/*`.

Both are documented in the [Void Handbook: Per-User Services](https://docs.voidlinux.org/config/services/user-services.html). For a concrete system service example on this site, see [Ollama as a runit service with logging](/tutorials/write-runit-scripts-for-ollama/).

### Hardening SSH safely

A common example combining service control and user administration (Void-specific `sv` command):

```bash
doas less /etc/ssh/sshd_config
# Example settings — verify they fit your environment:
# PermitRootLogin no
# PasswordAuthentication no
# PubkeyAuthentication yes
doas sshd -t
doas sv restart sshd
```

Keep your existing SSH session open and successfully test a second connection before closing the first. For desktop or Wayland setups that rely on session services, see [Install Wayland on Void Linux](/tutorials/install-wayland-void-linux/) and [Install dwm and st on Void Linux](/tutorials/install-dwm-st-void-linux/).

## Verification

### Check service and account state

```bash
doas sv status myservice
doas sv status /var/service/*
doas sv check myservice              # if a check script exists
ls -l /var/service/myservice
ps -ef --forest | grep -E '[r]unsv|[m]ydaemon'
ls -la /var/log/myservice/
tail -n 50 /var/log/myservice/current
sv status socklog-unix
ls /var/log/socklog/

id ali
groups ali
getent passwd ali
doas passwd -S ali
ls -l /etc/doas.conf
doas doas -C /etc/doas.conf
```

### What was actually tested on the host

Read-only inspection of the live Void host and an isolated `runsv` test under `/tmp/opencode` (no system users or live services modified) produced these observations:

| Check | Observed result |
| --- | --- |
| `ps -p 1 -o pid,comm,args` | `1 runit runit` |
| `readlink -f /var/service` | `/etc/runit/runsvdir/default` |
| `ps aux \| grep '[r]unsvdir'` | `runsvdir -P /run/runit/runsvdir/current ...` |
| `sv status /var/service/*` (unprivileged) | `warning: /var/service/<name>: unable to open supervise/ok: access denied` — `/run/runit/supervise.<name>` is `drwx------ root root` |
| `sv status nosuchservice-test` | `fail: nosuchservice-test: unable to change to service directory: file does not exist` (exit 1) |
| Isolated `runsv` + `log/run` | `run: /tmp/opencode/runit-demo/myservice: (pid 29176) 1s; run: log: (pid 29175) 1s`; `svlogd` created `current` and `lock` |
| `sv pause`, `sv cont` | Status gained `, paused`, then cleared it |
| `sv down` on supervised service | `down: /tmp/opencode/runit-demo/myservice: 1s, normally up; run: log: (pid 29175) 2s` |
| Service with a `down` file | `down: ...: 1s`; after `sv up`: `run: ..., normally down`; `sv check` and `sv start` returned `ok: run: ...` |
| `chpst -u youcef:youcef id` (unprivileged) | `chpst: fatal: unable to setgroups: permission denied` (exit 111) — privilege switching requires root |
| `id youcef`, `getent passwd nobody`, `getent group wheel` | `uid=1000(youcef) gid=1000(youcef) groups=1000(youcef),4(wheel),...`; `nobody:x:99:99:Unprivileged User:/dev/null:/bin/false`; `wheel:x:4:youcef` |

The `run` and `log/run` examples, user/group creation commands, and per-user service setups are documented from the Void Handbook and manual pages; their output on your machine will depend on your daemon and account names.

### Knowledge check

1. Which process is PID 1 on a standard Void Linux system?
2. What is the difference between `/etc/sv/sshd` and `/var/service/sshd`?
3. Which command stops a service without disabling it at boot?
4. What does a `down` file in `/etc/sv/myservice/` do?
5. Why must a `run` script keep its application in the foreground?
6. What does `svlogd -tt` add to log lines?
7. What is the difference between `usermod -G wheel ali` and `usermod -aG wheel ali`?
8. With `umask 0022`, what modes do new files and directories receive?
9. Why does `passwd -l ali` not guarantee that all logins are blocked?
10. What does `sv check` test when a service directory contains a `check` script?

<details>
<summary>Answers</summary>

1. `runit` (which launches `/etc/runit/1`, `/etc/runit/2`, and `/etc/runit/3`).
2. `/etc/sv/sshd` is the service definition; `/var/service/sshd` is a symlink enabling it in the active runsvdir.
3. `sv down sshd` (or `doas sv down sshd`).
4. Keeps the service supervised but starts it in the down state instead of automatically running it.
5. `runsv` supervises the direct child process; backgrounding lets the shell exit and triggers repeated restarts.
6. A human-readable, sortable UTC timestamp (`YYYY-MM-DD_HH:MM:SS.xxxxx`).
7. `-G` replaces supplementary group memberships; `-aG` appends `wheel` without removing existing groups.
8. Files `644`, directories `755`.
9. It locks the password hash only; SSH keys or other authentication methods may still work.
10. It waits for the requested state and, if `./check` exists, requires that script to exit `0` before reporting the service available.

</details>

## Troubleshooting

| Symptom | Likely cause | First check |
| --- | --- | --- |
| `unable to open supervise/ok: access denied` | Running `sv status` unprivileged; `/run/runit/supervise.<name>` is root-only (`0700`) | `doas sv status /var/service/*` |
| `unable to change to service directory: file does not exist` | Service not enabled, or wrong name/path | `ls -la /var/service/` and `ls -la /etc/sv/` |
| Service repeatedly restarts | `run` script backgrounds the daemon, exits with an error, or binary path is wrong | `cat /etc/sv/<name>/run`, `doas sv status <name>`, inspect logs |
| `command not found` inside `run` | Stage 2 uses a minimal `PATH=/usr/bin:/usr/sbin`; use absolute paths | `command -v <binary>`, `/usr/bin/...` in `run` |
| Permission denied starting daemon | Wrong `run` mode or `chpst` invoked without root | `ls -l /etc/sv/<name>/run`, `doas` required for `setgroups` |
| Logs are missing | No `log/run` script, wrong directory permissions, or `svlogd` not installed | `ls -la /etc/sv/<name>/`, `ls -ld /var/log/<name>`, `sv status socklog-unix` |
| `doas -C /etc/doas.conf`: permission denied | Config is `0600 root:root` | `doas doas -C /etc/doas.conf` |
| Group change not effective | Membership applies to new login sessions | `newgrp <group>` or log out and back in; check `id` |
| Service does not start at boot | Missing symlink in the active runsvdir, or a `down` file | `readlink -f /var/service`, `ls -l /var/service/`, `ls -l /etc/sv/<name>/down` |
| Configuration edits ignored | Daemon does not reload on `SIGHUP` | Check daemon docs; use `doas sv restart <name>` |
| `doas` denied after adding user to `wheel` | Old session or invalid `/etc/doas.conf` | `groups`, `doas doas -C /etc/doas.conf` |

A systematic failure procedure:

1. `doas sv status myservice` — is it `run`, `down`, or failing to start?
2. `ls -la /etc/sv/myservice/` and `cat /etc/sv/myservice/run` — check `run`, `log/run`, `check`, `down`, and file modes.
3. `doas sv restart myservice` then `doas sv status myservice` — watch whether it stays up.
4. `ps -ef --forest | grep '[r]unsv'` — confirm the supervisor and child exist.
5. Inspect `tail -n 50 /var/log/myservice/current` or `/var/log/socklog/` for daemon errors (Void uses `socklog`/`svlogd`, not `journalctl` by default).
6. Run the daemon manually with the same user and flags in a controlled shell to separate application errors from supervision errors.
7. Verify persistent enablement with `ls -l /var/service/` and `readlink -f /var/service`.

## Security considerations

- **Least privilege:** give each daemon a dedicated system account with `/usr/bin/nologin` and drop privileges with `chpst -u` or `chpst -U`. Avoid running network-facing daemons as root.
- **Protect privilege boundaries:** keep `/etc/doas.conf` and `/etc/sudoers` root-owned and mode `0600` / `0440`; restrict `wheel` membership to administrators; prefer explicit `cmd` rules in `doas.conf` over broad `nopass` grants.
- **Do not weaken permissions for convenience:** never chmod `/var/log` or home directories `777`. Set log directory ownership to the `log/run` identity, and use groups or ACLs for shared access.
- **Be careful with recursive changes:** `chown -R` and `chmod -R` on system paths can break setuid binaries or expose private data.
- **Audit special permissions periodically:**

  ```bash
  doas find / -xdev -type f -perm -4000 -ls 2>/dev/null
  doas find / -xdev -type d -perm -0002 -ls 2>/dev/null
  doas find / -xdev -user ali -ls 2>/dev/null
  ```

  `-xdev` confines the search to one filesystem; interpret results in context because some setuid binaries and writable directories are legitimate.
- **Monitor authentication and sessions:** `who`, `w`, `last`, `id`, `ps aux`, `pgrep -a sshd`, and `top` help you spot unexpected logins or processes.
- **Harden SSH carefully:** prefer key-based authentication and `PermitRootLogin no`, test with `sshd -t`, restart with `sv restart sshd`, and keep a fallback session open. `passwd -l` is not a complete account disable while SSH keys are accepted.
- **Disable what you do not use:** removing an unused symlink from `/var/service/` reduces attack surface without deleting package files.
- **Watch your logs:** supervision restarts a crashing daemon automatically, which can hide a persistent failure or fill the disk with repeated log lines. Check `sv status` and log rotation regularly.

## Conclusion

Void Linux service administration is built on a few composable pieces: `/etc/runit/1`, `/etc/runit/2`, and `/etc/runit/3` boot and shut the system down; `runsvdir` watches `/var/service/`; `runsv` supervises each enabled service directory; `run` scripts keep daemons in the foreground; and `svlogd` handles logging. User administration follows the same Unix fundamentals — numeric UIDs/GIDs, account files, permissions, and deliberate privilege delegation through `doas`.

Start by mastering the symlink chain (`/etc/sv/` → `/var/service/`) and the `sv` commands, then build a test service with `chpst` and `svlogd` before touching production daemons. Combine that with disciplined user and group management to keep every service running with only the privileges it needs.

## Official references

- [Void Linux Handbook — Services and Daemons](https://docs.voidlinux.org/config/services/index.html)
- [Void Linux Handbook — Per-User Services](https://docs.voidlinux.org/config/services/user-services.html)
- [Void Linux Handbook — Users and Groups](https://docs.voidlinux.org/config/users-and-groups.html)
- [`sv(8)` manual](https://man.voidlinux.org/sv.8)
- [`runsv(8)`](https://man.voidlinux.org/runsv.8), [`runsvdir(8)`](https://man.voidlinux.org/runsvdir.8), and [`runsvchdir(8)`](https://man.voidlinux.org/runsvchdir.8) manuals
- [`svlogd(8)`](https://man.voidlinux.org/svlogd.8) and [`chpst(8)`](https://man.voidlinux.org/chpst.8) manuals
- [`useradd(8)`](https://man.voidlinux.org/useradd.8) and [`doas.conf(5)`](https://man.voidlinux.org/doas.conf.5) manuals
- [`utmpset(8)` manual](https://man.voidlinux.org/utmpset.8)
- [void-linux/void-runit source repository](https://github.com/void-linux/void-runit)
