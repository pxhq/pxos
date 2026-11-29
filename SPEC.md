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
- Open: the update mechanism, likely bootc (as in Fedora Kinoite) or A/B (as in
  ParticleOS).
- 2026-11-29: Arch + bootc is dropped (see `research/update-model.md`). The two
  remaining options, Arch + A/B and Fedora + bootc, are tested for automatic
  rollback before choosing.
