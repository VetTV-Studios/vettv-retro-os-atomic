# Changelog

## [1.0.0] - unreleased (pending QA gate)

First stable release. Image revision `-vettv.6` on the pinned Bazzite base.

- Version identity: `os-release` now reports VetTV Retro OS 1.0.0, so
  support requests can name one exact release. The version lives in
  `build_files/VERSION`.
- Release path: new manually dispatched Release workflow publishes the
  QA-passed digest as `:1.0.0` and `:stable`, then builds the installer
  ISO and the raw USB image into a GitHub Release with `SHA256SUMS.txt`.
  Installed machines track the `stable` channel, so daily `latest` builds
  never reach 1.0 users by surprise.
- CI diagnosis: daily image builds failed from 2026-12-05 because the
  GitHub account was locked for billing (jobs were never assigned a
  runner). No repo change fixes that; the org owner clears it under
  GitHub billing settings. The build now also runs on `ubuntu-24.04`
  to match the disk and QA workflows instead of the preview label.
- Desktop: VetTV icons, cursors and sounds are now the defaults for new
  accounts, because before they shipped but never switched on. New
  accounts also get a `~/Games` folder and DOSBox-X and My Games menu
  entries, so the first game is two clicks away.
- First boot: the DOSBox-X install now retries every five minutes when
  the machine is offline, so joining Wi-Fi after the setup wizard is
  enough. It also shares the correct `~/Games` folder (the old override
  used `~/games` in lower case, which never matched).
- Local builds: `just build-iso` works again. It pointed at a config
  file that does not exist, so ISO builds only worked in CI before.

Known limits in 1.0:

- x86_64 only. There is no ARM64 image, because the Bazzite NVIDIA Open
  base is x86_64 only.
- One image for all GPUs. NVIDIA cards use the open kernel modules from
  the base, and AMD and Intel cards use Mesa. A split by GPU may come
  later if support reports ask for it.
- The full VetTV widget theme is not in yet, so 1.0 uses Breeze Dark
  with VetTV wallpaper, icons, cursors, sounds, Plymouth and SDDM art.
- The ISO install path is release-tested by hand in a VM. The automated
  QA gate covers the raw image (see `docs/RELEASING.md`).

## Pre-1.0 test builds

Test revisions `-vettv.1` to `-vettv.5` proved the raw USB image in the
VM gates: first-user wizard, root growth with power cuts, bootloader
updates, and the pinned DOSBox-X Flatpak passing the Wolf3D Floor 1
check (app `a63863de`, runtime `df26daaf`). No pre-1.0 build was a
stable release.
