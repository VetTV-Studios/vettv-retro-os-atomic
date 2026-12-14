# VetTV Retro OS (Atomic)

VetTV Retro OS is VetTV Studios' retro PC gaming distro: DOS, Windows 3.x
and Windows 98/2000-era games on KDE Plasma. It is a custom
[bootc](https://github.com/bootc-dev/bootc) image based on
[ublue-os/image-template](https://github.com/ublue-os/image-template),
layered on `ghcr.io/ublue-os/bazzite-nvidia-open` (Universal Blue,
Fedora Atomic). The base digest is pinned in the `Containerfile`, so
every build starts from the same known system.

**Version 1.0.0** (image revision `-vettv.6`). Download the installer
ISO or the raw USB image from GitHub Releases, then verify the file
with `SHA256SUMS.txt` before you flash it. Flash only a release whose
digest passed VetTV QA, because test builds on the `latest` tag change
daily and carry no support promise.

- Image: `ghcr.io/vettv-studios/vettv-retro-os` (signed with cosign;
  public key `cosign.pub`). Releases use the `stable` tag.
- DOSBox-X ships as a pinned Flathub Flatpak installed at first boot,
  gated by QA's Wolf3D Floor 1 check, so the tested build is the one
  that lands on your machine.
- No games, ROMs, BIOS files or Microsoft system files are included.
  Bring your own legally owned software.

## Install

You need a 64-bit PC (x86_64) with at least 32 GB of disk, 4 GB of RAM
and any current NVIDIA, AMD or Intel graphics. One image serves all
three, because NVIDIA uses the open kernel modules from the base and
AMD and Intel use Mesa.

1. Download the `.iso`, or the `.raw.xz` if you prefer a ready-to-boot
   USB image. Files ending in `.part-00`, `.part-01` are one file
   split for download, so rejoin them first with
   `cat name.part-* > name`.
2. Check the download with `sha256sum -c SHA256SUMS.txt`.
3. Write the ISO to a USB stick with Fedora Media Writer, or with
   Rufus in dd mode. For the raw image, decompress it and write it to
   a USB stick or SSD of 32 GB or larger.
4. Boot the stick and install (ISO), or just boot it (raw). Turn
   Secure Boot off, or enroll the Universal Blue key when the firmware
   asks, because the base signs its kernel modules with that key.
5. On first boot the setup wizard creates your account (an
   administrator), and the system grows to fill the disk. Join a
   network once, so DOSBox-X can install. It retries every five
   minutes until it succeeds, so a late Wi-Fi password is fine.

Put games in the `Games` folder in your home directory, then start
DOSBox-X from the app menu. For Windows games, open the `.exe` with
Wine, or use ProtonPlus and Heroic from the software store.

## Update

The system updates as one atomic image, so a bad update can roll back.
Release installs track the `stable` channel and update with
`bootc upgrade` (or the Software app). To test daily builds, run
`sudo bootc switch ghcr.io/vettv-studios/vettv-retro-os:latest`, and
switch back to `:stable` the same way.

## Build it yourself

On a Linux machine with Podman, `just build` builds the image,
`just build-iso` builds the installer ISO, and `just build-raw`
builds the USB image. Releases are cut only through the gated process
in `docs/RELEASING.md`, because a version number must name one tested
digest. The change history is in `CHANGELOG.md`.

## Branding and trademarks

VetTV Retro OS is not affiliated with or endorsed by the Fedora
Project, Red Hat, or Universal Blue. Fedora logos are replaced with
`generic-logos` plus original VetTV art. Upstream license notices are
kept unchanged.

## License (OPEN)

- VetTV-authored code and config in this repo: Apache-2.0 by default
  (same as the template, see `LICENSE`). **OPEN: final license not yet
  decided by VetTV Studios.**
- VetTV art (wallpapers, logos, icons, Plymouth, SDDM, cursors under
  `system_files/`): (c) VetTV Studios, all rights reserved, under
  VetTV's own terms (OPEN), not covered by Apache-2.0.
- Packages in the image keep their own upstream licenses.

The original template documentation is in `README-image-template.md`.
