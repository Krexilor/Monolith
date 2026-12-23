# What is Linux

> [!NOTE]
> Strictly, **Linux is a kernel**. In everyday use the word means a whole operating system built around that kernel, which is properly called a **distribution**. Both meanings matter for administration, so keep them apart.

## Kernel versus operating system

A usable Linux system is the kernel plus a large set of components from other projects.

| Component                 | Role                                             | Typical examples                 |
| ------------------------- | ------------------------------------------------ | -------------------------------- |
| Kernel                    | Controls hardware and shares it between programs | Linux                            |
| C library                 | Gives programs a standard way to call the kernel | `glibc`, `musl`                  |
| Core utilities            | Basic commands such as `ls`, `cp`, `cat`         | GNU coreutils, BusyBox           |
| Shell                     | Command interpreter                              | `bash`, `zsh`, `dash`            |
| Package manager           | Installs, updates, and removes software          | `apt`, `dnf`, `zypper`, `pacman` |
| Applications and services | The software you actually run                    | `OpenSSH`, `nginx`, `PostgreSQL` |

The combination, packages with defaults, a release policy, and support, is a **distribution** (see [02 Distributions](02%20Distributions.md)).

```mermaid
flowchart LR
	subgraph US["User space"]
		A["Applications and services"]
		B["Shell, core utilities, systemd"]
		C["C library (glibc or musl)"]
	end
	D["System call interface"]
	subgraph KS["Kernel space"]
		E["Linux kernel"]
	end
	F["Hardware: CPU, RAM, disks, network cards"]
	A --> C
	B --> C
	C --> D
	D --> E
	E --> F
```

> [!NOTE]
> Some people insist on the name **GNU/Linux**, because much of the user space comes from the GNU project. You will see both names. This repo uses "Linux" for the kernel and the systems built on it.

## What the kernel does

- **Process management:** create processes, schedules CPU time, delivers signals.
- **Memory management:** virtual memory, paging, swap, protection between processes.
- **Filesystems:** A common layer (the VFS) over `ext4`, `XFS`, `Btrfs`, `NFS`, and others.
- **Device drivers:** the interface to disks, network cards, USB, GPUs.
- **Networking:** the `TCP`/`IP` stack, routing, packet filtering (`netfilter`, `nftables`).
- **Security and isolation:** users and permissions, capabilities, namespaces, cgroups, and security modules (`SELinux`, `AppArmor`).

Programs never touch hardware directly. They request services from the kernel through **system calls**. A sysadmin rarely writes system calls, but nearly every tool used later in this repo is a wrapper around them.

## Design philosophy

Linux inherits its habits from Unix.

- **Small tools that do one thing well**, combined with pipes (`|`).
- **Plain text** for configuration, logs, and data streams, so ordinary tools can read and edit them.
- **Everything is a file** (or file-like): regular files, directories, devices, and many kernel interfaces, such as `/proc` and `/sys`, are accessed through the filesystem.
- **Multi-user by design:** every file and process has an owner, and access is controlled by permissions.

These ideas are why the command line is so effective on Linux, and why scripting (Bash, later in this repo) is a core skill.

## Short history

| Year         | Event                                                                                                                                              |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1969         | Unix is created at Bell Labs (`Ken Thompson`, `Dennis Ritchie`).                                                                                   |
| 1989         | `Richard Stallman` announces the GNU project, aiming at a free Unix-like system. By the 1990s it has nearly everything except a production kernel. |
| 1991         | `Linus Torvalds` announces a hobby kernel on 25 August; version 0.01 follows in September.                                                         |
| 1992         | The kernel is released under the GNU GPL.                                                                                                          |
| 1993         | Debian and Slackware appear, among the first distributions.                                                                                        |
| 1994         | Kernel 1.0 is released.                                                                                                                            |
| 1995         | Red Hat Linux is released.                                                                                                                         |
| 2004         | Ubuntu 4.10 is released, based on Debian.                                                                                                          |
| 2005         | `Torvalds` creates Git to manage kernel development.                                                                                               |
| 2007         | The Linux Foundation is formed.                                                                                                                    |
| 2008         | The first commercial Android phone ships; Android uses the Linux kernel.                                                                           |
| 2020 to 2021 | Red Hat replaces `CentOS Linux` with `CentOS Stream`, and `Rocky Linux` and `AlmaLinux` emerge as `RHEL-compatible replacements`.                  |
| 2026         | The kernel is in the `7.x` series.                                                                                                                 |

## Licensing

The kernel is licensed under **GPL version 2** (GPL-2.0-only). In practical terms, anyone may use, study, modify, and redistribute it, but a distributed modified version must remain available under the same license, source included.

The rest of the distribution is a mix of licenses (`GPL`, `LGPL`, `MIT`, `BSD`, `Apache`). This is why enterprise vendors sell **support and certification** rather than the software itself.

> [!NOTE]
> "Free software" (a freedom-focused term) and "open source" (a development-focused term) overlap almost completely for Linux. "Free" refers to freedom, not price.

## Kernel release model

Kernel development is public and follows a regular cadence.

```mermaid
flowchart LR
    A["Merge window<br/>about 2 weeks"] --> B["Release candidates<br/>rc1, rc2, ... weekly"]
    B --> C["Mainline release<br/>every 9 to 10 weeks"]
    C --> D["Stable updates<br/>x.y.1, x.y.2, ..."]
    D -.-> E["Selected releases become<br/>longterm (LTS) kernels"]
```

| Branch   | Meaning                                                                  |
| -------- | ------------------------------------------------------------------------ |
| Mainline | Where new features land; maintained by `Linus Torvalds`.                 |
| Stable   | Bug and security fixes for a released version, backported from mainline. |
| Longterm | Stable branches maintained for several years.                            |

Two points that are often misunderstood:

- **The version number carries no meaning.** The major number increasing when the minor number "looks too big", nothing more.
- **Your distribution's kernel is not the kernel.org kernel.** Distributions ship their own builds and often backport fixes into an older version. Run `uname -a` to see what you actually have. Only the kernel you compile yourself from kernel.org is a pure upstream kernel.

Current releases: [kernel.org/releases.html](https://kernel.org/releases.html)

## Where Linux runs

- **Servers and cloud infrastructure:** the dominant platform, and the main job market for sysadmins.
- **Supercomputers:** every system on the TOP500 list runs Linux.
- **Mobile and embedded:** Android, routers, TVs, Vehicles, industrial controllers.
- **Network and storage appliances:** many run Linux underneath a vendor interface.
- **Desktops and laptops:** a minority, but used heavily by developers and administrators.

## Glossary

| Terms                 | Meaning                                                                |
| --------------------- | ---------------------------------------------------------------------- |
| Kernel                | Core of the OS; talks to hardware, manages resources.                  |
| Distribution (distro) | Kernel plus user space, package manager, defaults, and support policy. |
| User space            | Everything outside the kernel.                                         |
| System call           | Request from a program to the kernel.                                  |
| Shell                 | Program that interprets commands (bash).                               |
| Terminal              | The window or device that hosts a shell dependencies.                  |
| Package               | Bundled software with metadata and dependencies.                       |
| Repository            | Server holding packages for a package manager.                         |
| Daemon / service      | Background process, such as `sshd`.                                    |
| root                  | The superuser account (UID 0).                                         |
