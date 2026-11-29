# pxOS specification

pxOS is a Linux system. Its desktop is [pxDE](https://github.com/pxhq/pxde).

## Principle

KISS, for the method and the product: the simplest option is the default, with as
few files, rules, tools and dependencies as possible, and nothing "just in case".

## Fixed

- Displayed as `pxOS`, written `pxos` in code. Never a binary or package named `px`.
- GitHub organization `pxhq`. CI runs there for now, later on a self-hosted Forgejo.
- Nothing is forked. License: AGPL-3.0-or-later.

## Decisions

- 2026-11-29: this spec is `SPEC.md` in its own private repository, `pxhq/pxos`.
- 2026-11-29: pxOS is image-based: the system is built ahead of time, replaced
  as a whole, and can go back to the previous version.
- 2026-11-29: pxOS is rolling for the user: no release upgrades and no special
  command to change version (unlike Ubuntu).
- 2026-11-29: Arch + bootc is dropped (see `research/update-model.md`).
- 2026-11-29: pxOS is built on Fedora and updates by A/B slots, modeled on
  [ParticleOS](https://github.com/systemd/particleos) (`mkosi`,
  `systemd-sysupdate`). This replaces the earlier choices of Arch with A/B slots
  and of Fedora with bootc.
- 2026-11-29: the system image takes its packages from the official Fedora
  repositories, plus a pxOS repository only if the Quickshell or Qt packages need
  to be kept in sync or newer.
- 2026-11-29: Secure Boot works as in ParticleOS: images are signed with pxOS's
  own keys, without shim.
- 2026-11-29: pxOS follows the latest stable Fedora release (45 today); moving to
  the next release is a normal update.
- 2026-11-29: the disk is encrypted with LUKS, unlocked by a passphrase typed at
  boot, without TPM. It covers all written data (settings and personal files).
  This differs from ParticleOS.
- 2026-11-29: pxOS is strictly single-user: one machine, one person. Multiple
  users are not supported.
- 2026-11-29: after the LUKS passphrase the session opens directly, with no login
  screen; a password is asked only by the lock screen. The account is a classic
  Linux account, not `systemd-homed`.
- 2026-11-29: the account password (lock screen) is the same as the LUKS
  passphrase, chosen once at installation. One tool changes both at once.
- 2026-11-29: no disk recovery key: a forgotten passphrase means the data is
  lost.
- 2026-11-29: the installation medium is a live OS.
- 2026-11-29: the installer is our own small interactive terminal program (shell
  and `whiptail`), opened in a terminal window of the live OS. It drives
  `systemd-repart` and `bootctl`, sets the passphrase during installation, and
  handles error cases such as a wrong disk choice.
- 2026-11-29: the installer only writes to a whole disk, which it erases. Dual
  boot is not supported for now.
