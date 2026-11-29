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
- 2026-11-29: pxOS is built on Fedora and updates with bootc. This replaces the
  earlier choice of Arch with A/B slots (`research/update-model.md`).
- 2026-11-29: the system image takes its packages from the official Fedora
  repositories, plus a pxOS repository only if the Quickshell or Qt packages need
  to be kept in sync or newer.
- 2026-11-29: Secure Boot relies on Fedora's signed boot chain; pxOS has no keys
  of its own.
