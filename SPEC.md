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

- 2026-11-29: this spec is `SPEC.md` in its own repository, `pxhq/pxos`.
- 2026-11-29: pxOS is image-based: the system is built ahead of time, replaced
  as a whole, and can go back to the previous version.
- 2026-11-29: pxOS is rolling for the user: no release upgrades and no special
  command to change version (unlike Ubuntu).
- 2026-11-29: Arch + bootc is dropped (see `research/update-model.md`).
- 2026-11-29: pxOS is built on Arch Linux and updates by A/B slots, modeled on
  [ParticleOS](https://github.com/systemd/particleos) (`mkosi`,
  `systemd-sysupdate`, `systemd-boot` boot counting). A Fedora base (bootc, then
  A/B) was considered the same day and dropped.
- 2026-11-29: the system image takes its packages from the official Arch
  repositories, plus a pxOS repository only if a package is missing. Never the AUR
  or a third-party repository.
- 2026-11-29: Secure Boot is supported but optional. It works as in ParticleOS:
  images are signed with pxOS's own keys, without shim.
- 2026-11-29: only pxOS keys are enrolled, never Microsoft certificates.
- 2026-11-29: the download page asks to either disable Secure Boot or put the
  firmware in setup mode before starting the live OS. The installer offers to
  enroll the pxOS keys only when it detects setup mode.
- 2026-11-29: if the installer detects a dedicated graphics card, it strongly
  advises against enrolling the keys, with a red, alarming warning, but leaves the
  choice to the user. For other components that need a Microsoft signature at boot
  (such as disk controller or network cards), and when detection is impossible, it
  warns gently that they may stop working. The download page asks to disable
  Secure Boot on computers with a dedicated graphics card (any brand), or for users
  who do not want to use setup mode.
- 2026-11-29: boot hardening against physical tampering (to be tested):
  - users are asked to set a firmware (BIOS) password;
  - the only signed boot binaries are `systemd-boot`, complete boot files (UKI),
    the keyboard addons and `fwupdx64.efi`; never a bare kernel;
  - without Secure Boot, nothing protects the boot files against tampering;
  - unauthenticated boot credentials are refused
    (`systemd.credentials_boot_policy=strict`);
  - `/usr` must be signed and the root partition encrypted;
  - the boot menu editor is disabled (`editor no`);
  - old vulnerable signed versions are revoked (method to be designed before the
    definitive signing key is created).
- 2026-11-29: for now pxOS is built and signed by GitHub Actions, with the signing
  key stored as a secret; this moves to a self-hosted Forgejo once that is stable.
  A copy of the keys is kept in the maintainer's password manager.
- 2026-11-29: the signing key on GitHub is kept in an environment usable only from
  the protected main branch, and third-party actions are pinned. Signing needs no
  manual approval; revisit this before the definitive key.
- 2026-11-29: the kernel runs in lockdown, `lockdown=integrity` in the signed
  boot file (to be tested, suspend included).
- 2026-11-29: firmware updates are offered through `fwupd`, whose EFI binary
  (`fwupdx64.efi`) is signed with the pxOS key (to be tested).
- 2026-11-29: the download page provides a signed checksum of the installation
  image, with the command to verify it.
- 2026-11-29: the key on GitHub is a development key, acceptable only while nobody
  uses pxOS as a daily driver. A definitive key, never stored on GitHub, is
  created with the move to Forgejo, and in any case before anyone does.
- 2026-11-29: test computers move to the definitive key by clearing the old keys
  in the firmware and reinstalling; no in-place migration.
- 2026-11-29: development happens in public: the `pxos` repository is public
  (replacing the private one), and update images are published as GitHub releases,
  marked as development builds that are not meant to be used.
- 2026-11-29: boot has a graphical screen, and the keyboard layout used to type
  the LUKS passphrase can be set.
- 2026-11-29: every keyboard layout is offered. The build generates one signed
  kernel command line addon per layout (`vconsole.keymap=`), and the installer
  copies only the chosen one to `/loader/addons/` (to be tested).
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
- 2026-11-29: users add applications with Flatpak, from Flathub.
- 2026-11-29: swap is zram only (`zram-generator`), with no swap on disk.
  Suspend to RAM is used; there is no hibernation (to be tested).
- 2026-11-29: the encrypted partition uses btrfs, with no snapshots and no extra
  tuning.
- 2026-11-29: all written data (settings, applications and personal files) shares
  one encrypted partition; there is no separate `/home`.
- 2026-11-29: system updates are downloaded and installed automatically, and take
  effect at the next boot.
- 2026-11-29: there is no automatic reboot; the user decides when to reboot.
- 2026-11-29: at the passphrase prompt, the computer powers off after 5 minutes
  without a passphrase (to be tested).
- 2026-11-29: Flatpak applications are updated automatically in the background.
- 2026-11-30: the network (Wi-Fi and wired) is managed by NetworkManager. On hold
  with pxDE (2026-12-03): it was chosen because Quickshell supports it.
- 2026-11-30: only system applications (such as the file manager or the terminal)
  are installed as native packages. All others, the web browser
  included, are Flatpaks.
- 2026-11-30: Firefox and VLC are not preinstalled. On both the live and the
  installed system, a shortcut runs a script that installs the application from
  Flathub when the user asks for it, and applies all of the pxOS customization. On
  the live system the application goes into memory, and the script warns about
  memory only there (to be tested).
- 2026-12-03: pxOS targets x86-64 PCs with UEFI and Intel or AMD graphics, whose
  drivers are part of the Arch kernel. NVIDIA graphics are not supported. The
  download page lists the computers it was tested on.
- 2026-12-03: pxDE is on hold while other approaches are explored. pxOS decisions
  stand, except those marked as on hold with pxDE.
- 2026-12-06: whatever the base, an installed system keeps only two versions: the
  current one and the previous one, kept only in case a broken update gets through.
  The ISO ships a single version.
