# Ostarchy

Ostarchy is a personal fork of [Omarchy](https://github.com/basecamp/omarchy), snapshotted at a point in time I liked. It is my own playground for tweaking a Hyprland-based Arch desktop without having to track upstream changes I might not agree with.

If you're looking for the original, beautifully maintained project, go to [omarchy.org](https://omarchy.org). This fork is not affiliated with Omarchy or DHH.

Forked from `basecamp/omarchy` at commit `ed93a047` (version `4.0.0.alpha`).

## How Ostarchy differs from upstream Omarchy

- Pacman pulls from official Arch mirrors (`geo.mirror.pkgbuild.com` and fallbacks). The `[omarchy]` repo and `mirror.omarchy.org` are removed.
- `omarchy update` still upgrades system packages, but no longer runs `git pull` against the source repo, so the upstream author cannot push system changes into your install.
- The bootstrap one-liner clones this fork (`DanielCoffey1/ostarchy`) by default instead of `basecamp/omarchy`.
- Fastfetch shows the Arch logo and `Arch Linux` instead of Omarchy branding.

Everything else (Hyprland setup, themes, the `omarchy` CLI for tweaks, etc.) is unchanged from the snapshot.

## Prerequisites

- A fresh **Arch Linux** base install (`pacstrap` of `base linux linux-firmware`, plus `networkmanager` and `sudo`). The official [Arch installation guide](https://wiki.archlinux.org/title/Installation_guide) covers this — stop just after creating a regular user and rebooting.
- The system should boot to a TTY login (no desktop environment yet).
- An internet connection on the target machine.
- A **regular user with sudo privileges**. Do not run the installer as root.
- **UEFI** boot is strongly recommended.
- A reasonably modern GPU that supports Wayland (Intel/AMD work out of the box; NVIDIA needs the proprietary driver — the installer handles this, but expect quirks).
- Disk space: roughly 15 GB free for packages and apps.

## Installation

Boot into your fresh Arch install, log in as your regular user, and run:

```bash
bash <(curl -sL https://raw.githubusercontent.com/DanielCoffey1/ostarchy/main/boot.sh)
```

The installer will configure pacman to use official Arch mirrors, clone this repo to `~/.local/share/omarchy`, install all packages, and set up Hyprland, themes, and login. It will reboot when finished.

### Installing from a different branch

```bash
OMARCHY_REF=some-branch bash <(curl -sL https://raw.githubusercontent.com/DanielCoffey1/ostarchy/main/boot.sh)
```

### Installing from a fork of *this* fork

```bash
OMARCHY_REPO=yourname/yourfork bash <(curl -sL https://raw.githubusercontent.com/yourname/yourfork/main/boot.sh)
```

## After install

- Run `reflector --country 'United States' --age 12 --protocol https --sort rate --save /etc/pacman.d/mirrorlist` (adjust country) to tune mirrors for your region.
- The `omarchy` CLI is still available for theme switching, keybind hooks, and so on — see `omarchy --help`.

## License

Ostarchy is released under the [MIT License](https://opensource.org/licenses/MIT), preserving the original Omarchy copyright.
