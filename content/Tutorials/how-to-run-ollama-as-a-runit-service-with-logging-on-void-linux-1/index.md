---
title: "Ollama on Void Linux: runit Service Setup & Troubleshooting"
slug: write-runit-scripts-for-ollama
description: Learn how to run Ollama on Void Linux with runit. Step-by-step
  service setup, svlogd logging, troubleshooting `supervise/ok` errors, and
  migrating models.
date: 2026-12-09T19:55:00.000+00:00
tags:
  - Service-Management
  - Configuration
  - Local-Server
  - Self-Hosted
  - Sysadmin
  - Ollama
categories:
  - Void Linux
draft: false
featured: ollama-runit.webp
---
## How to Run Ollama on Void Linux Using runit

To run **Ollama on Void Linux** as a background service under **runit**, create a dedicated `ollama` system user, define your `run` and `log/run` scripts inside `/etc/sv/ollama/`, and enable the service by symlinking it to `/var/service/ollama`. Runit requires processes to run in the foreground, ensuring reliable supervision and automatic restarts.



### Step-by-Step Service Setup

Void Linux uses **runit** instead of systemd to manage services. Service definitions live in `/etc/sv/`, and enabled services are activated via symbolic links inside `/var/service/`.

#### 1. Create a Dedicated System User

For security, run Ollama as a non-interactive system user with a dedicated home directory at `/usr/share/ollama`.

```bash
sudo useradd -r -s /bin/false -U -m -d /usr/share/ollama ollama

```

*(Optional for GPU acceleration)* If you use an AMD, Intel, or NVIDIA GPU, add the `ollama` user to the `video` and `render` groups:

```bash
sudo usermod -aG video,render ollama

```

#### 2. Verify the Ollama Binary Path

Before writing your service script, confirm where the `ollama` binary is installed:

```bash
which ollama
ls -l /usr/bin/ollama /usr/local/bin/ollama 2>/dev/null

```

Manual installations usually place the binary at `/usr/local/bin/ollama`, while package manager installations often use `/usr/bin/ollama`. Adjust the path in your `run` script accordingly.

#### 3. Create the Service Directory

Create the service definition folder inside `/etc/sv/`:

```bash
sudo mkdir -p /etc/sv/ollama

```

#### 4. Write the `run` Script

Runit expects the managed process to **stay in the foreground**—do not daemonize Ollama. The script below uses `chpst` to drop privileges to the `ollama` user and sets `HOME` to avoid permission errors.

Create `/etc/sv/ollama/run`:

```sh
#!/bin/sh
exec 2>&1
export HOME="/usr/share/ollama"
# Optional: Uncomment to expose Ollama on your local network
# export OLLAMA_HOST="0.0.0.0:11434"
exec chpst -u ollama:ollama /usr/local/bin/ollama serve

```

#### 5. Create a `finish` Script (Optional)

A `finish` script runs automatically whenever the service stops, making it useful for brief logging or cleanup.

Create `/etc/sv/ollama/finish`:

```sh
#!/bin/sh
echo "Ollama service stopped"
sleep 3
exit 0

```

#### 6. Set Up Automatic Logging with `svlogd`

Runit manages service logs automatically using `svlogd`. Create a `log` subdirectory inside `/etc/sv/ollama/`:

```bash
sudo mkdir -p /etc/sv/ollama/log

```

Create `/etc/sv/ollama/log/run`:

```sh
#!/bin/sh
exec svlogd -tt /var/log/ollama

```

Create the target log directory where `svlogd` will store output:

```bash
sudo mkdir -p /var/log/ollama

```

#### 7. Make All Scripts Executable

Runit will fail to start the service or logger if the scripts lack execute permissions:

```bash
sudo chmod +x /etc/sv/ollama/run /etc/sv/ollama/finish /etc/sv/ollama/log/run

```

*(If you skipped the optional `finish` script, omit `/etc/sv/ollama/finish` from the command above.)*

#### 8. Enable and Verify the Service

Activate the service by symlinking `/etc/sv/ollama` into Void Linux's active service directory (`/var/service/`):

```bash
sudo ln -s /etc/sv/ollama /var/service/

```

*(Note: On non-Void runit distributions like Debian/Devuan or Artix, use `/etc/service/` instead of `/var/service/`.)*

Verify that both Ollama and its logger are running under runit supervision:

```bash
sudo sv status ollama

```

You should see output showing both `ollama` and `ollama/log` in a `run` state. To monitor logs in real time:

```bash
sudo tail -f /var/log/ollama/current

```

Once enabled, manage the service using standard runit commands: `sudo sv up ollama`, `sudo sv down ollama`, or `sudo sv restart ollama`.

---

### Migrating Existing Ollama Models to the Service Account

When you run Ollama manually as a regular user, models are stored in `~/.ollama/models`. Because the runit service runs as the `ollama` user with `HOME=/usr/share/ollama`, it looks in `/usr/share/ollama/.ollama/models` instead. Rather than re-downloading gigabytes of data, migrate your existing models.

#### 1. Stop the Ollama Service

Stop the service before copying files to prevent data corruption:

```bash
sudo sv down ollama
sudo sv status ollama

```

#### 2. Check Existing Models and Free Disk Space

Inspect the size and structure (`blobs/` and `manifests/`) of your current models, and verify that `/usr/share/ollama` has enough space:

```bash
du -sh ~/.ollama/models
ls -la ~/.ollama/models
df -h /usr/share/ollama

```

#### 3. Copy the Model Files

Create the destination directory and copy your models using `rsync` to preserve permissions and timestamps. (The trailing slash on the source path ensures the contents of `models/` are copied directly into the destination.)

```bash
sudo mkdir -p /usr/share/ollama/.ollama/models
sudo rsync -a --info=progress2 ~/.ollama/models/ /usr/share/ollama/.ollama/models/

```

Alternatively, use `cp`:

```bash
sudo cp -a ~/.ollama/models/. /usr/share/ollama/.ollama/models/

```

#### 4. Fix File Ownership

Grant the dedicated `ollama` user ownership of the migrated model directory:

```bash
sudo chown -R ollama:ollama /usr/share/ollama/.ollama

```

#### 5. Verify the Migration

Compare the file counts between both directories, restart the service, and confirm Ollama detects your models:

```bash
find ~/.ollama/models -type f | wc -l
sudo find /usr/share/ollama/.ollama/models -type f | wc -l

sudo sv up ollama
sudo sv status ollama
sudo -u ollama HOME=/usr/share/ollama /usr/local/bin/ollama list

```

Keep your original `~/.ollama/models` directory as a backup until you verify every model loads properly.

#### Alternative: Using the `OLLAMA_MODELS` Environment Variable

If you prefer not to duplicate files—or want to store models on a separate mounted drive—you can point Ollama to a custom model path directly inside `/etc/sv/ollama/run`:

```sh
#!/bin/sh
exec 2>&1
export HOME="/usr/share/ollama"
export OLLAMA_MODELS="/path/to/your/models"
exec chpst -u ollama:ollama /usr/local/bin/ollama serve

```

Make sure the `ollama` user has read/write permissions for the target directory (`sudo chown -R ollama:ollama /path/to/your/models`), then run `sudo sv restart ollama`.

---

### Troubleshooting runit & Ollama Issues on Void Linux

#### Fixing `warning: ollama/log: unable to open supervise/ok`

If `sudo sv status ollama` returns:

```text
finish: ollama: (pid 10586) 2s; warning: ollama/log: unable to open supervise/ok: file does not exist
finish: log: (pid 10586) 2s

```

This happens because the `log` subdirectory was created outside `/etc/sv/ollama/` or the service symlink was misconfigured. Runit's core layout rule is: **define everything in `/etc/sv/ollama/`, activate via symlink in `/var/service/ollama`**.

A properly structured service directory looks like this:

```text
/etc/sv/ollama/
├── run
├── finish
├── log/
│   ├── run
│   └── supervise/
└── supervise/

```

To fix the error:

1. **Remove the broken service symlink** from `/var/service/` (do **not** delete `/etc/sv/ollama`):
```bash
sudo rm /var/service/ollama

```


2. **Verify your directory structure** so that both `/etc/sv/ollama/run` and `/etc/sv/ollama/log/run` exist inside `/etc/sv/ollama/`.
3. **Ensure execute permissions and the log folder exist:**
```bash
sudo chmod +x /etc/sv/ollama/run /etc/sv/ollama/log/run
sudo mkdir -p /var/log/ollama

```


4. **Re-link and verify the service:**
```bash
sudo ln -s /etc/sv/ollama /var/service/
sudo sv status ollama

```



#### Investigating Missing Log Files

If `sudo cat /var/log/ollama/current` reports that the file does not exist, check whether:

* `/var/log/ollama` exists and is writable by root (the user running `svlogd`).
* `/etc/sv/ollama/log/run` is executable.
* `/usr/share/ollama` exists and is writable by `ollama`.

Run:

```bash
sudo ls -ld /var/log/ollama /usr/share/ollama
ls -l /etc/sv/ollama/supervise/ /etc/sv/ollama/log/supervise/

```

#### Testing Ollama Independently & Port 11434 Conflicts

Before editing runit scripts further, run Ollama directly as the service user to observe startup errors in real time:

```bash
sudo -u ollama HOME=/usr/share/ollama /usr/local/bin/ollama serve

```

If it fails to bind, check whether another process is already occupying Ollama's default port (`11434`), and verify the service account exists:

```bash
sudo ss -tlnp | grep 11434
id ollama

```

---

### Quick Troubleshooting Checklist

| Component | Diagnostic Command |
| --- | --- |
| **Ollama binary** | `which ollama` |
| **Service status** | `sudo sv status ollama` |
| **Service account** | `id ollama` |
| **Home directory** | `sudo ls -ld /usr/share/ollama` |
| **Log directory** | `sudo ls -ld /var/log/ollama` |
| **Listening port** | `sudo ss -tlnp grep 11434` |
| **Main script** | `cat /etc/sv/ollama/run` |
| **Logging script** | `cat /etc/sv/ollama/log/run` |
| **Service logs** | `sudo cat /var/log/ollama/current` |

---

### Conclusion

Running Ollama reliably on Void Linux comes down to respecting runit's directory structure: keep your `run`, `finish`, and `log/run` scripts together inside `/etc/sv/ollama/`, and activate them via a symlink in `/var/service/`. Whenever something goes wrong—whether it is a missing log file or a `supervise/ok` warning—testing Ollama independently as the `ollama` user and checking permissions will pinpoint the cause quickly.

**Useful References:**

* [Void Linux Handbook](https://docs.voidlinux.org/)
* [runit Documentation](http://smarden.org/runit/)
