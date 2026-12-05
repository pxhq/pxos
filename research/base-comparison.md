# Base comparison: Arch, Fedora and NixOS

Status: tests run in VMs on the night of 2026-12-05 to 2026-12-06. No decision yet; `SPEC.md` is unchanged.
Earlier study of the update model: `research/update-model.md` (2026-11-29).

| Code | Base | Updates |
|---|---|---|
| **A** | Arch + mkosi | A/B with `systemd-sysupdate` (ParticleOS model) |
| **B** | Fedora 45 + bootc | OCI image (not re-tested, see `update-model.md`) |
| **F** | Fedora 45 + mkosi | A/B, same recipe as A |
| **N1** | NixOS unstable, classic | generations, `systemd-boot` boot counting |
| **N2** | NixOS unstable as an image | A/B, `/nix/store` protected by dm-verity (`image/repart-verity-store.nix`) |

Method: the same minimal content everywhere (kernel, firmware, mesa, NetworkManager, flatpak, SSH for tests;
no desktop), built in a Fedora 45 VM, tested in fresh KVM VMs (UEFI, 3 GB, 4 vCPU), one VM per test.
Pins: Arch packages of 2026-12-05 (systemd 262.2, kernel 7.3.6), Fedora 45 with updates of 2026-12-05,
nixos-unstable `c555305` (channel of 2026-12-02). Recipes, scripts and serial logs are kept outside git
(`vm/bases/`). Items marked † are inferences.

## Versions on 2026-12-05 (desk check)

| Package | Arch | Fedora 45 | nixos-unstable |
|---|---|---|---|
| kernel | 7.3.6 | 7.3.6 | 7.3.7 (`linuxPackages_latest`; default `linux` is 6.18.66) |
| systemd | 262.2 | 262.2 | 262.2 |
| mesa | 26.3.1 | 26.2.8 | 26.3.1 |
| niri | 26.04 | 26.04 | 26.04 |
| Quickshell | 0.3.2 | 0.2.1 (git of 2026-02-09) | 0.3.2 |
| Hyprland | 0.57.2 | not in the official repositories | 0.57.2 |
| flatpak, NetworkManager | 1.18.6, 1.58.1 | same | same |

## Results

### Automatic rollback (v2 installed, reboot, nothing touched, 400 s budget)

Faults: **early crash** = PID 1 of the new system exits at once (`panic=10`); **broken service** = an
essential service fails and `boot-complete.target` requires it (`FailureAction=reboot`). Boot counting: 3 tries.

| Setup | Broken service | Early crash |
|---|---|---|
| A | back on v1, 195 s | back on v1, 195 s (3 panics) |
| F | back on v1, 122 s | back on v1, 130 s (3 panics) |
| N1 | back on v1, 74 s | back on v1, 90 s (3 panics) |
| N2 | back on v1, 90 s | back on v1, 98 s (3 panics) |
| B (2026-11-29, stock Fedora 45) | stays on broken v2 | panic loop |

Each cell was run once, with Secure Boot off. B was not re-tested; both causes found on 2026-11-29 are still there:
Fedora 45 ships greenboot 0.16.6 (0.16.7 only in `updates-testing`), and
[#232](https://github.com/fedora-iot/greenboot-rs/issues/232) is still open.
N1 uses `boot.loader.systemd-boot.bootCounting` (in the nixos-unstable release notes for 26.11).

### Secure Boot with our own key only (OVMF, PK = KEK = db = one test certificate, no Microsoft keys)

| Setup | Signed v1 | One byte changed in the UKI | System content altered |
|---|---|---|---|
| A, F, N2 | boots, `Secure Boot: enabled (user)` | refused at boot: `Error loading EFI binary ... Access denied` | slot A `/usr` (store for N2) replaced by another version's: dm-verity errors, does not boot |
| N1 + [lanzaboote](https://github.com/nix-community/lanzaboote) v1.2.0 | boots, same | refused at boot, same message | one file in `/nix/store` changed: **boots and uses it** |
| B | not tested | | |

- A, F, N2: the signed UKI carries `usrhash=`, which pins `/usr` (or the store). Only that partition is
  verified: `/etc`, `/var` and the rest of the root partition are not (in `SPEC.md` they are encrypted by LUKS).
- N1: Secure Boot protects only the boot files. The lanzaboote README says that "the booted system must have
  some form of integrity protection"; classic NixOS has none for its store.
- B: with our own keys, bootc needs "sealed images" (composefs digest in a signed UKI, systemd-boot). The bootc
  documentation says that "the composefs backend does not configure boot entry counting". Inference†: today
  B gives either our own keys or automatic rollback, not both.
- Signing was done after the build with `sbsign` (A, F, N2) or by lanzaboote at install time (N1).

### Size of one update (compressed)

| Setup | What is downloaded | Size |
|---|---|---|
| A | whole UKI + `/usr` + verity | 1534 MB (UKI 455, `/usr` 1069) |
| F | same, with the firmware subpackages (see below) | 795 MB (UKI 125, `/usr` 664); 520 MB without them |
| N2 | whole UKI + store + verity | 2106 MB (UKI 43, store 1916, verity 146) |
| N1 | only the changed store paths, from `cache.nixos.org` | 1074 MB for the channel update `58d0d3e` (2026-11-24) to `c555305` (2026-12-01) |
| B | layers (2026-11-29, other images) | median 1.75 GB, or 0.59 GB when rechunked |

- A/B sizes: `zstd -3` of the files `systemd-sysupdate` reads, rounded per file; the images differ in content, so they compare
  only roughly. The cause of the large Arch UKI was not investigated.
- N1: 865 MB of the 1074 MB are a new `linux-firmware` (package version 20261124), so a week without firmware or kernel
  change would be much smaller†. 26 paths (35 MB) are specific to this system and absent from the public cache:
  the machine would build them†, unless we publish our own cache.
- N2 closure: 3.6 GB unpacked (firmware 881 MB, LLVM for mesa 577 MB, mesa 285 MB).

### Building

| Setup | Recipe (lines, no comments) | Rebuild after a change |
|---|---|---|
| A | 143 | about 3 to 6 min |
| F | 159 | about 2.5 min |
| N2 | 123 (Nix) | about 6 to 8 min (store image built twice: without, then with the UKI) |
| N1 | 96 (Nix, with the lanzaboote variant) | under 1 min for an update; about 6 min for a disk image |

Times come from a single 6-vCPU VM with several builds running at once; they are indicative only.

## Friction met

- **F**: with mkosi's default tools tree (Fedora Rawhide), Rawhide repositories leaked into the Fedora 45 image:
  kernel 7.4-rc5, an ARM `systemd-boot`, no UKI. Fixed with `ToolsTreeRelease=45`. ParticleOS itself builds
  Fedora from Rawhide (`mkosi.conf.d/fedora/mkosi.conf`), which is rolling but a development branch; a stable
  release means a version change by us about every 6 months.
- **F**: `systemd-sysupdate` needs `systemd-import`, in the `systemd-container` package; firmware for GPUs and
  Wi-Fi is only recommended by `linux-firmware`, and mkosi does not install recommendations.
- **A**: mkosi 26 on a Fedora host needs an empty `pkg` folder in its pacman metadata cache; one mirror stalled.
- **N1, N2**: the NixOS initrd holds only declared drivers (virtio had to be added for VMs, real hardware needs
  its own list); after switch-root, PID 1 is `$toplevel/systemd/lib/systemd/systemd`, not `$toplevel/init`.
- **N2**: no ready-made A/B example in nixpkgs; the partitions, slots and transfers were written by hand from
  the verity-store module and the Arch recipe. The UKI must be signed outside Nix so that the key never enters
  the store.
- **N1**: `nix copy` needs `--extra-experimental-features nix-command` on a stock system.
- Incident: a first store-tamper attempt followed an absolute symlink and changed the build VM's own store; it
  was repaired with `nix-store --repair-path` and the test redone inside the mounted disk.

## Not tested

LUKS, keyboard, installer, power cuts during an update, a hang without panic, a desktop session, real hardware,
signed update downloads, rollback with Secure Boot on, booting an older still-signed version (downgrade;
see the revocation point in `SPEC.md`), signing at build time (mkosi `SecureBoot=`), rebuild reproducibility,
B again.

## Reading of the results (inference)

- Rollback: A, F, N1 and N2 all came back by themselves in both faults; B still does not.
- Own keys and a verified `/usr`: A, F and N2 can meet the `SPEC.md` hardening (signed UKI pinning a verified
  `/usr` or store), tested separately from rollback; N1 cannot, unless the store gets integrity protection that
  does not exist today.
- Downloads: N1 downloads only what changed, but needs our own cache for system-specific paths; A/B setups
  download the whole system every time (2106 MB for N2, the largest).
- Desktop packages: Fedora lags for Quickshell and lacks Hyprland; Arch and nixos-unstable are equal.
- Work: A and F share one recipe; N2 needs the Nix language and hand-written A/B plumbing; F needs either
  Rawhide or a release bump every 6 months.
