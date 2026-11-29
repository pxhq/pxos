# Update model: what existing projects do

Status: stage 1 (reading and measurements, 2026-11-29). VM tests not run yet. No decision.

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

## Next: VM tests (not run)

1. A: build a ParticleOS-like Arch image, publish a version that does not boot, check the machine
   returns by itself.
2. B: same with `fedora-bootc` (1 GB base image), with whatever boot counting it supports.
3. C: suggested to drop (inference from the health table and the missing package).
