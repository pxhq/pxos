# Update model: what existing projects do

Status: stage 1 (reading and measurements) and stage 2 (rollback tests in VMs), 2026-11-29. Decision: see `SPEC.md` (first Arch + A/B, then replaced by Fedora + bootc the same day).

Options: **A** Arch + mkosi + systemd-sysupdate A/B; **B** Fedora + bootc; **C** Arch + bootc.

Method: shallow clones, nothing executed from them. Files were read by Vibe (GLM and Mistral Large,
read-only) and by Claude. Rows marked † rest on the Vibe reading and were not re-checked by hand.

## Findings

| Project (commit) | Option | Automatic rollback | Human approves a diff | Own Secure Boot keys, verified system | CI tests |
|---|---|---|---|---|---|
| particleos (`d58b79c`) | A | yes, `TriesLeft=3` | no† | yes, signed `/usr` verity | none found† |
| swarf-image-mkosi (`97054ec`) | A | specified, not implemented† | planned† | yes, with tamper tests† | boot, tamper† |
| astros (`673800e`) | A | yes, `TriesLeft=3` | no, cron publishes† | yes; installer unsigned, hardcoded root password | none in pipeline |
| kde-linux (`6f38add`) | A | yes, `TriesLeft=2` + own blessing units† | no, gated by openQA† | not found (UKI built without a signing key†) | openQA, includes upgrade |
| swarf-image (`9fa7c62`) | B | no (manual) | **yes**, manifest drift pull request | no, Fedora keys; no signature policy on the machine found | boot† |
| zirconium (`491bb8d`) | B | only in its experimental sysupdate profile | no, weekly publish† | no, `SecureBoot=no`; signed images checked on the machine† | lint only† |
| image-template (`e9c6420`) | B | not found | no, daily publish† | no† | none† |
| bootcrew (`5f048fa`) | C | not found | no† | no† | boot† |

- None of the bootc projects read (swarf, zirconium, zirconium-hawaii, bootcrew, dakota,
  image-template) uses bootc sealed images (no `ukify`/composefs digest in their files).
- The "approve a diff" gate is swarf's own scripts (`tools/manifest-check.sh`, `drift-pr.sh`,
  `promote.sh`), not a bootc feature. Inference: it can be ported to any option.
- KDE Linux gets partial downloads with its own daemon, `kde-linux-sysupdated` (`6ebd3e2`), on top
  of systemd-sysupdate, using chunk indexes made with desync.

## Download per update (compressed, no image downloaded)

| System | Sample | Full size | Per update |
|---|---|---|---|
| swarf-image, bootc, not rechunked | 13 daily updates, 11-15 to 11-28 | 2.6 GB | median 1.75 GB (1.7 to 2.3) |
| zirconium, bootc, rechunked (chunkah) | 11 updates, 1 to 7 days apart, 10-27 to 11-28 | 3.1 GB | median 0.59 GB (0.42 to 2.4) |
| bootcrew Arch, bootc, console only | 7 daily updates, 08-26 to 09-02 | 0.9 GB | median 0.17 GB (0.16 to 0.32) |
| KDE Linux, sysupdate + chunks | 3 updates, 11-27 to 11-29 | 7.9 GB root image | 1.8 to 2.3 GB of new chunks, plus 0.25 GB UKI |
| AstrOS, sysupdate | files of 11-29 | | 2.4 GB `/usr` + 0.12 GB UKI |
| ParticleOS Arch (stable), sysupdate | version 29.56 | | about 2.1 GB |

Method: layers absent from the previous tag (registry manifests); chunks absent from the previous
`.caibx` index; announced file sizes. The images differ in content, so rows compare mechanisms only
roughly. Not verified: whether bootc fetches less than whole new layers.

## Health (build runs)

| Repository | Runs looked at | Failed |
|---|---|---|
| swarf-os/image | 30 (push, schedule), 11-08 to 11-28 | 0 |
| zirconium | 31, 11-03 to 11-28 | 9 |
| kde-linux (master pipelines) | 100, 10-08 to 11-29 | 38 (40 succeeded, 22 canceled or skipped) |
| bootcrew, Arch workflow | 40, 10-21 to 11-29 | 40 |

bootcrew builds bootc from its unpinned upstream branch (`shared/build.sh`); the latest failure
looked at was in that build. `bootc` is not in the official Arch repositories (checked 2026-11-29).

## Packages, desktop, size

- Official repositories only: swarf-image, particleos (an optional OBS repository for systemd).
- Third party: zirconium (COPR, Terra, negativo17). Unpinned git builds: kde-linux, bootcrew.
- niri and Quickshell: only zirconium (COPR) and zirconium-hawaii (built from source).
- Recipe size, lines without docs, translations and locks: swarf-image-mkosi 818, bootcrew 1009,
  particleos 2786, zirconium 4150, astros 2120, swarf-image 5632, kde-linux 14908 (plus 2108 for
  its update daemon).

## Security notes (Mistral Large review, main points re-checked)

- Debug or default credentials in recipes: ParticleOS live profile (root autologin), Zirconium
  sysupdate profile (serial debug shells), AstrOS installer (`RootPassword=AstrOS`).
- Review's judgement†: A is the simplest to make sound with own keys, because the signed UKI pins
  the `/usr` hash; B and C would need sealed images and a strict signature policy to be written.

## Alternatives†

- Rugix, RAUC: aimed at embedded devices.
- KIWI: not judged (only its README was read).
- Dakota, zirconium-hawaii: bootc built from source with BuildStream. Inference: building a whole
  distribution is far from KISS.

## Stage 2: rollback tests in VMs

Option C was dropped after stage 1. For A and B: install v1, publish a broken v2, apply it, reboot,
touch nothing, and wait about 400 s for v1 to come back. Evidence: serial console of each test VM.

Two faults, same definition for both options:

- **early crash**: PID 1 of the new system exits at once (`Kernel panic - not syncing: Attempted to
  kill init!`); `panic=10` is on the kernel command line.
- **broken service**: v2 boots, but an essential service fails and a boot health check depends on it.

### Setups

- Test VMs: KVM, UEFI, Secure Boot off, one fresh VM per test.
- **A**: our own minimal mkosi recipe modeled on particleos (`d58b79c`): mkosi 26 (Fedora 45), Arch
  packages of the day (systemd 262.2-1, kernel 7.3.6-arch1-1), systemd-boot, two `/usr` slots with
  verity (unsigned), `systemd-sysupdate` with `TriesLeft=3` from a local directory, unencrypted ext4
  root. Health check: one unit, `RequiredBy=boot-complete.target`, `FailureAction=reboot`.
- **B**: `quay.io/fedora/fedora-bootc:45` of 2026-11-29 (bootc 1.17.1, greenboot 0.16.6, grub2
  2.12-83, systemd 262.1), installed with `bootc install to-disk`, updated with `bootc switch` from
  a local OCI archive. Health check: a greenboot `required.d` script.
  - **B1**: adds the two unit lines of the upstream fix (`Conflicts=final.target`,
    `Before=final.target` on `greenboot-set-rollback-trigger.service`).
  - **B2**: B1 plus a local workaround (a 6-line script that sets `boot_counter=3 boot_success=0`
    at shutdown when an update is staged).

### Results

| Setup | Broken service | Early crash |
|---|---|---|
| A | **back on v1**, 123 s | **back on v1**, 131 s (3 panics) |
| B, root on btrfs | not tested | stuck in a panic loop |
| B, root on ext4, stock packages | stays on broken v2 (`degraded`) | stuck in a panic loop |
| B1 | **back on v1**, 142 s | stuck in a panic loop (16 panics) |
| B2 | **back on v1**, 106 s | **back on v1**, 114 s (3 panics) |

Both A tests were run twice with the same outcome (first run not timed); every other cell was run once.
The btrfs and ext4 stock rows use the same image and `bootc install` command, without the B1/B2 files,
and differ only by `--filesystem`.

### Why stock B fails

- bootc alone does not configure automatic rollback; the composefs backend has no boot counting yet
  ([bootc docs](https://bootc.dev/bootc/bootc-boot-failure-detection.7.html)). greenboot does it
  through a GRUB counter.
- btrfs (cause not isolated: not retried with B1/B2): GRUB cannot write its counter, every boot prints `error: ...loadenv.c:check_blocklists:216:
  sparse file not allowed`. The [GRUB 2.16 manual](https://www.gnu.org/software/grub/manual/grub/html_node/Environment-block.html)
  mentions a reserved btrfs area for it; inference: Fedora's 2.12 does not have it.
- greenboot 0.16.6: the trigger service is never stopped at shutdown, so it never runs
  ([#218](https://github.com/fedora-iot/greenboot-rs/issues/218), checked in the test disk's
  journal). Broken service then ends with `Boot counter exhausted but no rollback trigger set ...
  manual intervention required` (seen on the running test VM). Fixed by [#230](https://github.com/fedora-iot/greenboot-rs/pull/230),
  released in 0.16.7 on 11-24; the Fedora 45 repositories checked on 11-29 stop at 0.16.6
  (updates-testing included).
- Early crash: the counter is only set from userspace
  ([#232](https://github.com/fedora-iot/greenboot-rs/issues/232), open). With B1 the machine loops.

### Log excerpts

```
A, early crash:     Kernel panic - not syncing: Attempted to kill init! exitcode=0x00000100   (x3)
                    afterwards: px_2_x86-64+0-3.efi, booted usrhash is v1's
A, broken service:  Dependency failed for Mark the Current Boot Loader Entry as Good.
                    Rebooting: unit px-critical.service failed                                (x3)
B stock, broken service: Boot counter exhausted but no rollback trigger set ... manual intervention required
B2, early crash:    greenboot: GRUB kernel fallback detected - new deployment failed to boot
                    greenboot: Rollback to previous deployment completed successfully
```

### Friction met

- A: `systemd-firstboot` blocked the first boot with a prompt (`systemd.firstboot=off`); mkosi 26 on
  a Fedora host needed an empty pacman cache directory created by hand. Rollback itself worked on the
  first test.
- B: three causes of no rollback (above), met while testing.
- Test-only lines: A about 120 lines of config (partitions, transfers, faults); B about 40 on top of
  the base image.
- Build time per version in the VM (6 vCPU): A about 2.5 min, B about 40 s.

### Not tested

- A hang without panic (needs a watchdog or a manual reset); power cuts during an update.
- Secure Boot, signed verity, signed update downloads, disk encryption.
- What happens at the next update after a rollback (is the bad version offered again?).
- Real download size of an update (stage 1 estimates still stand).
- A when v1 itself fails its health check. Inference: `FailureAction=reboot` loops without limit.

## Reading of the results (inference)

- For A: the rollback is part of systemd and systemd-boot and worked on current packages for both
  faults. We wrote the health check, `FailureAction=reboot`, `TriesLeft=3` and `panic=10` (B got
  `panic=10` too).
- Against B today: rollback depends on greenboot and GRUB. The first fix is already released
  upstream and only missing from Fedora (likely temporary); the second bug is open and needs a local
  workaround. Once both are applied, B2 came back a bit faster than A (single runs).
- Against A: we own more (partition layout, fixed slot sizes, publishing and signing), and a full
  update is about 2.1 GB against a 0.59 GB median for a rechunked bootc image (stage 1, different
  image contents; neither size was measured on our test images). Partial downloads would need extra tooling, as in KDE Linux.
