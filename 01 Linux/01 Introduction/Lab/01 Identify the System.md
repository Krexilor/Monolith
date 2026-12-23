Goal: identify what you are running, using only commands, and build the habit of recording it.

You need any Linux system. A virtual machine, a live ISO session, or WSL is enough. Installing a system properly is the next topic, so use whatever is available now.

## Tasks

### 1. Identify the distribution

```bash
cat /etc/os-release
hostnamectl
```

### 2. Identify the kernel and architecture

```bash
uname -r
uname -m
uname -a
cat /proc/version
```

### 3. Identify the user space basics

```bash
ps -p 1 -o comm=
ldd --version | head -n 1
bash --version | head -n 1
command -v apt dnf zypper pacman apk
```

### 4. Find the kernel on disk

```bash
ls /boot
ls /lib/modules
```

### 5. Check support information and virtualization

```bash
grep SUPPORT_END /etc/os-release
systemd-detect-virt
```

### 6. Read the documentation

```bash
man os-release
```

## What to look for

| Command                  | What it tells you                                                                                                            |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| `cat /etc/os-release`    | Distribution name and version. `ID` is the distro, `ID_LIKE` is the family it derives from (for example `debian` or `rhel`). |
| `hostnamectl`            | OS, kernel, architecture, and whether the system is virtualized.                                                             |
| `uname -r`               | Running kernel release string. Compare it to the distribution version; they are unrelated numbers.                           |
| `uname -m`               | Architecture, such as `x86_64` or `aarch64`.                                                                                 |
| `ps -p 1 -o comm=`       | The init process (PID 1). `systemd` on most mainstream distributions.                                                        |
| `ldd --version`          | The C library in use (glibc here). Alpine uses musl and prints differently.                                                  |
| `command -v apt dnf ...` | Only the installed package manager prints a path. This reveals the family.                                                   |
| `ls /boot`               | Kernel image (`vmlinuz-*`) and initial RAM filesystem (`initrd.img-*` or `initramfs-*.img`).                                 |
| `ls /lib/modules`        | One directory per installed kernel version.                                                                                  |
| `SUPPORT_END`            | Support end date, where the distribution provides it. Nothing printed means the field is absent.                             |
| `systemd-detect-virt`    | Virtualization type (`kvm`, `oracle`, `vmware`, ...) or `none` on bare metal.                                                |

> [!NOTE]
> Inside WSL the kernel and boot output differ from a normal install, because WSL runs a Microsoft-provided kernel. That is expected from this lab.

## Record your findings

Fill this in for every system you inspect. Doing it on two distributions from different families makes the differences obvious.

| Item                     | System 1 | System 2 |
| ------------------------ | -------- | -------- |
| Distribution and version |          |          |
| `ID` / `ID_LIKE`         |          |          |
| Kernel release           |          |          |
| Architecture             |          |          |
| Init system              |          |          |
| C library                |          |          |
| Package manager          |          |          |
| Virtualization           |          |          |

## Check yourself

- Which family does your system belongs to, and which line of output proves it?
- Why does `uname -r` not match your distribution version?
- Which file would you read to find the exact distribution version in a script?
- How would you tell, from the shell alone, whether a machine is a VM?
