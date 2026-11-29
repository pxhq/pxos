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
