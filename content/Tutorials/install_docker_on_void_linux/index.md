---
description: Learn how to install Docker on Void Linux step by step, enable the
  Docker service, and run Docker commands as a non-root user.
categories:
  - Linux
  - Containers
draft: false
summary: How to Install Docker on Void Linux
robots: index, follow
keywords:
  - docker
  - void-linux
title: How to Install Docker on Void Linux Step by Step
slug: install-docker-on-void-linux
date: 2026-05-28T11:27:08+01:00
tags:
  - docker
  - Service-Management
---

## How to Install Docker on Void Linux Step by Step

Docker makes it easy to build, deploy, and manage containerized applications. In this guide, you will learn how to install Docker on Void Linux, enable the Docker service, and configure Docker for non-root users.

### Prerequisites

Before installing Docker, make sure you:

* Have a working Void Linux system
* Have `doas` privileges (Void's default privilege tool; `sudo` works too if you installed and configured it — the commands below show `doas` with `sudo` noted where helpful)
* Have an internet connection

### Update Your System

First, update your package database and upgrade installed packages.

```bash
doas xbps-install -Su     # or: sudo xbps-install -Su
```

If updates are available, confirm the installation and wait for the process to finish.

## Install Docker on Void Linux

Install Docker using the XBPS package manager.

```bash
doas xbps-install -S docker     # or: sudo xbps-install -S docker
```

This command installs the Docker Engine and required dependencies.

## Enable the Docker Service

Void Linux uses `runit` instead of `systemd`. To enable the Docker service, create a symbolic link to the service directory.

```bash
doas ln -s /etc/sv/docker /var/service/     # or: sudo ln -s ...
```

## Start and Check Docker Status

Verify that the Docker service is running.

```bash
doas sv status docker     # or: sudo sv status docker
```

You should see output similar to:

```text
run: docker: (pid 1234) 10s
```

## Run Docker Without `doas`/`sudo`

By default, the Docker daemon's Unix socket is owned by `root`, so Docker commands require `doas` or `sudo`. Add your user to the `docker` group to run Docker commands without elevation:

```bash
doas usermod -aG docker "$USER"     # or: sudo usermod -aG docker "$USER"
```

Log out and back in so the group membership applies to your whole session. `newgrp docker` activates it only in the current shell:

```bash
newgrp docker
```

> **Security warning:** According to the [official Docker post-installation documentation](https://docs.docker.com/engine/install/linux-postinstall/), the `docker` group grants **root-level privileges** — any process running as a member can access the Docker socket and, for example, mount the host filesystem into a container. Only add trusted users, and consider [Docker rootless mode](https://docs.docker.com/engine/security/rootless/) if you need stronger isolation.

## Verify Docker Installation

Run the following command to verify Docker is working correctly.

```bash
docker run hello-world
```

If Docker is installed correctly, you will see a confirmation message from the Docker container.

## Why Use Docker on Void Linux?

Docker allows you to:

* Run isolated applications
* Simplify development environments
* Deploy applications consistently
* Manage containers efficiently

Void Linux is lightweight and fast, making it a good choice for containerized workloads.

## Troubleshooting

### Docker Command Not Found

Check that the `docker` package is installed (`command -v docker`) and that `/usr/bin` is in your `PATH`. Group membership affects socket permissions, not command lookup; if you get `permission denied while trying to connect to the Docker daemon socket`, log out and back in after `usermod -aG docker` or run `newgrp docker`.

### Docker Service Not Running

Check whether the service link exists.

```bash
ls -l /var/service/docker
```

Restart the service if needed.

```bash
doas sv restart docker     # or: sudo sv restart docker
```

## Conclusion

You have successfully installed Docker on Void Linux and configured it for everyday use. You can now start running containers and building containerized applications on your system.

For more advanced configuration and usage, visit the official Docker documentation.

* [Docker Documentation](https://docs.docker.com/)

