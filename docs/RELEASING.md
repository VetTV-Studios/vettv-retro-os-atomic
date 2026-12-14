# Releasing VetTV Retro OS

A release ships one exact image digest. Nothing is tagged or published
until the full QA gate passes on disks built from that digest, because
users flash what QA booted, not what `latest` happens to be that day.

## Channels

The registry image is `ghcr.io/vettv-studios/vettv-retro-os`.

| Tag | Meaning |
| --- | --- |
| `latest` | Daily build of `main`. For testers only. |
| `stable` | The newest QA-passed release. Installed 1.x machines track this. |
| `1.0.0` (version) | One frozen release. Never moved after publish. |

Users can move channels with `bootc switch`, for example
`sudo bootc switch ghcr.io/vettv-studios/vettv-retro-os:stable`.

## Release steps

1. Land all release changes on `main`. Set `build_files/VERSION` to the
   new version and bump `VETTV_REV` in `.github/workflows/build.yml` if
   the image content changed, so the version label stays unique.
2. Wait for the Build container image workflow on `main` to go green.
   Record the pushed digest (`sha256:...`) from the run. This is the
   only digest that may ship.
3. Dispatch Build disk images with `platform=amd64` and
   `expected-digest` set to that digest. The run stops itself if
   `latest` moved, so a stale disk can never slip in.
4. Dispatch QA VM full gate with `mode=full`, the build-disk run id,
   both artifact ids, both raw hashes and the same expected digest.
   All three jobs must pass (wizard, online DOSBox-X, power cuts).
5. Test the ISO by hand once per release: install the `anaconda-iso`
   artifact from step 3 in a VM, finish the wizard, join the network,
   confirm DOSBox-X appears, then run `bootc status` and check the
   booted digest matches step 2. The automated gate covers the raw
   image, so this step covers the installer path it cannot see.
6. Dispatch the Release workflow with the version, the digest and the
   QA run id. It retags the digest to the version and `stable`,
   rebuilds the ISO and raw image from `stable`, writes
   `SHA256SUMS.txt`, splits any file over the 2 GiB asset limit, and
   creates the GitHub Release `v<version>`.
7. Download the release files, verify with `sha256sum -c
   SHA256SUMS.txt`, flash the ISO to USB and boot real hardware once.
   Test one NVIDIA machine and one AMD or Intel machine, because 1.x
   ships one image for all GPUs.
8. Announce with the release link and the SHA256 sums. If a bad build
   ever ships, point `stable` back at the last good digest by
   re-running step 6 retag commands by hand with `skopeo copy`, and
   say so in the release notes. Never delete a published version tag.

## Signing

Images are signed with cosign in the build workflow. Verify with the
committed public key:

```bash
cosign verify --key cosign.pub ghcr.io/vettv-studios/vettv-retro-os:stable
```

The private key stays in the `SIGNING_SECRET` repository secret. Never
commit it. The repo `.gitignore` blocks `*.key` for this reason.
