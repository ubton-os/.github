# Ubton OS

A lean Ubuntu 24.04 LTS derivative for 1 GB machines and spinning disks.
IceWM desktop, tuned Firefox, Calamares installer, no snapd.

**[Download](https://github.com/ubton-os/ubton/releases/latest)** ·
**[Documentation](https://github.com/ubton-os/ubton#readme)** ·
**[Architecture](https://github.com/ubton-os/ubton/blob/main/docs/ARCHITECTURE.md)** ·
**[Report a bug](https://github.com/ubton-os/ubton/issues)**

## Repositories

| Repository | What it is |
| --- | --- |
| [ubton](https://github.com/ubton-os/ubton) | Docs, submodules, releases |
| [ubton-build](https://github.com/ubton-os/ubton-build) | debootstrap → squashfs → hybrid ISO |
| [ubton-desktop](https://github.com/ubton-os/ubton-desktop) | Session, theme, artwork |
| [ubton-firefox](https://github.com/ubton-os/ubton-firefox) | Policies, low-memory prefs, uBlock Origin |
| [ubton-installer](https://github.com/ubton-os/ubton-installer) | Calamares settings and branding |
| [ubton-packages](https://github.com/ubton-os/ubton-packages) | Identity, tuning, metapackages |
| [ubton-website](https://github.com/ubton-os/ubton-website) | Project site |

## Build it

```sh
git clone --recurse-submodules https://github.com/ubton-os/ubton.git
cd ubton
make build
```

Everything runs in Docker; the host needs about 15 GB of free disk.

## At a glance

- **Base:** Ubuntu 24.04 LTS (`noble`), GA kernel 6.8, amd64
- **Desktop:** IceWM + tint2 + PCManFM + rofi + LightDM
- **Browser:** Mozilla `.deb` Firefox, two content processes, uBlock Origin
- **Memory:** zram swap, earlyoom, tuned sysctls
- **Disk:** BFQ for HDDs, `noatime`, small journal
- **Installer:** Calamares, live-only

Code is MIT, artwork is CC BY-SA 4.0, third-party packages keep their own
licenses.
