## What a distribution is

A distribution packages the following into one product:

- A kernel build (usually patched and backported)
- A `C library`, `core utilities`, `shell`, and `init system`
- A package manager and one or more repositories
- An installer and default configuration
- A **release policy** and a **support policy**

## Families

Most distributions descend from a small number or parents. Package format and tooling are the main practical dividing line.

```mermaid
flowchart LR
	Debian --> Ubuntu --> Mint["Linux Mint"]
	Fedora --> Stream["CentOS Stream"] --> RHEL["Red Hat Enterprise Linux"]
	RHEL -.-> Rocky["Rocky Linux"]
	RHEL -.-> Alma["AlmaLinux"]
	RHEL -.-> Oracle["Oracle Linux"]
```

Solid arrows show derivation. Dotted arrows show RHEL-compatible distributions.

| Family  | Packages and tools           | Examples                                                                  | Typical use                  |
| ------- | ---------------------------- | ------------------------------------------------------------------------- | ---------------------------- |
| Debian  | `.deb`, `dpkg`, `apt`        | Debian, Ubuntu, Linux Mint                                                | Servers, cloud, desktops     |
| Red Hat | `.rpm`, `rpm`, `dnf`         | RHEL, Rocky, AlmaLinux, Fedora, CentOS Stream, Oracle Linux, Amazon Linux | Enterprise servers           |
| SUSE    | `.rpm`, `rpm`, `zypper`      | SUSE Linux Enterprise, openSUSE                                           | Enterprise, SAP workloads    |
| Arch    | `.pacman`                    | Arch Linux, Manjaro                                                       | Desktops, enthusiasts        |
| Alpine  | `apk`, `musl lib`, `BusyBox` | Alpine Linux                                                              | Minimal and embedded systems |

> [!TIP]
> Distributions inside one family are close enough that skills transfer almost completely. The jump between families (Debian versus Red Hat) is where most day-to-day differences appear.

## Release models

| Model         | How it works                                      | Example             | Trade-off                            |
| ------------- | ------------------------------------------------- | ------------------- | ------------------------------------ |
| Point release | Fixed versions with defined support windows       | Debian stable, RHEL | Predictable, but software ages       |
| LTS           | Point release with a long support promise         | Ubuntu LTS          | Best fit for production              |
| Rolling       | Continuous updates, no versions                   | Arch Linux          | Always current, higher breakage risk |
| Stream        | Continuous delivery of the upcoming minor release | CentOS Stream       | Preview of RHEL, not a stable base   |

## Current enterprise relevant releases

| Distribution                        | Release       | Kernel | Support (free unless noted)                                                                              |
| ----------------------------------- | ------------- | ------ | -------------------------------------------------------------------------------------------------------- |
| Ubuntu 26.04 LTS "Resolute Raccoon" | 23 April 2026 | 7.0    | 5 years standard, until April 2031; Ubuntu Pro extends to 10 years, then up to 15 with the Legacy add-on |
| Debian 13 "Trixie"                  | 9 August 2025 | 6.12   | Full support until 9 August 2028, then LTS until 30 June 2030                                            |
| RHEL 10                             | May 2025      | 6.12   | 10 years; subscription required (a free developer subscription exists for individual use)                |
| Rocky Linux 10                      | June 2025     | 6.12   | Follows the RHEL 10 lifecycle                                                                            |
| AlmaLinux 10                        | May 2025     | 6.12   | Active support until 31 May 2030, security fixes until 31 May 2035                                       |

The kernel column shows the upstream base version. Vendor kernels contain many backported changes, so the running version string differs (for example it carries `el10` on the Red Hat family).

> [!NOTE]
> The previous generation is still widely deployed: RHEL, Rocky, and AlmaLinux 9, Ubuntu 24.04 LTS, and Debian 12. Expect to meet them in real jobs, so do not treat older releases as irrelevant.

## The CentOS story

CentOS Linux was a free rebuild of RHEL and a common server choice for years. In December 2020 Red Hat announced it would end CentOS Linux in favor of **CentOS Stream**, which sits upstream of RHEL rather than behind it. This left a gap for people who wanted a free, stable, RHEL-compatible system, and two community projects filled it: **Rocky Linux** and **AlmaLinux**.

This is why you will see "RHEL-compatible" in job descriptions and documentation, and why older tutorials that say "install CentOS" need translating to Rocky or Alma.

## What differs between families

Most concepts are identical. These are the practical differences to watch for:

| Area                          | Debian family (Ubuntu)  | Red Hat family                                |
| ----------------------------- | ----------------------- | --------------------------------------------- |
| Package tool                  | `apt`                   | `dnf`                                         |
| Package format                | `.deb`                  | `.rpm`                                        |
| Mandatory access control      | AppArmor                | SELinux                                       |
| Firewall front end            | `ufw`                   | `firewalld`                                   |
| Network configuration         | Netplan (Ubuntu)        | NetworkManager                                |
| Default filesystem on servers | ext4                    | XFS                                           |
| Admin account model           | Normal user with `sudo` | Normal user with `sudo` (root login possible) |

These are defaults, not rules. Each is covered in detail in its own section later in this repo, and each section should note both families.

## Choosing a distribution

| Goal                                          | Reasonable choice                               |
| --------------------------------------------- | ----------------------------------------------- |
| Enterprise job market, RHCSA-style skills     | Rocky Linux or AlmaLinux (free RHEL-compatible) |
| Cloud, startups, wide community documentation | Ubuntu Server LTS                               |
| Stability and a small, clean base             | Debian stable                                   |
| Free and long-lived without a subscription    | AlmaLinux 10 (10 years)                         |
| Application certified for RHEL                | RHEL itself                                     |
| Latest software for learning or desktop       | Fedora                                          |

Guidance:

- **Pick one primary distribution** and learn it deeply. Hopping between distributions slows learning.
- **Always use an LTS or point release** for anything that resembles production. Avoid interim and rolling releases for server practice.
- **Learn the second family later**, once the first feels natural. Employers often run both.
- DistroWatch rankings measure page visits, not installations or job demand. Do not choose from them.

**Primary distribution for this repo:** Ubuntu 26.04 LTS

## Support lifecycle terms

| Term                   | Meaning                                                             |
| ---------------------- | ------------------------------------------------------------------- |
| Standard support       | Bug and security fixes, usually plus hardware enablement            |
| Maintenance support    | Security and critical fixes only                                    |
| ESM / extended support | Paid or extended security fixes after standard support ends         |
| EOL (end of life)      | No more fixes; do not run in production                             |
| Backporting            | Applying a fix to an older software version instead of upgrading it |
| ABI stability          | Promise that compiled software keeps working across minor releases  |

The `/etc/os-release` file on many systems includes a `SUPPORT_END` field that states this date.

## References

- Ubuntu release cycle: [ubuntu.com/about/release-cycle](https://ubuntu.com/about/release-cycle)
- Ubuntu 26.04 LTS release notes: [documentation.ubuntu.com/release-notes/26.04](https://documentation.ubuntu.com/release-notes/26.04/)
- Debian releases: [debian.org/releases](https://www.debian.org/releases/)
- Red Hat lifecycle: [access.redhat.com/support/policy/updates/errata](https://access.redhat.com/support/policy/updates/errata)
- AlmaLinux: [almalinux.org](https://almalinux.org/)
- Rocky Linux: [rockylinux.org](https://rockylinux.org/)
- Kernel releases: [kernel.org/releases.html](https://kernel.org/releases.html)
