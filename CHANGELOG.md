# Changelog

<!-- next-version-placeholder -->

## v0.12.1 (2026-12-24)

### Fix
* **git:** create signed tags without opening an editor

## v0.12.0 (2026-12-20)

### Feature
* **build:** support reasoned warning ignores

## v0.11.0 (2026-11-21)

### Feature
* **cargo:** sync internal dependency versions on workspace bumps

## v0.10.0 (2026-10-16)

### Feature
* **release:** add project checks and support Cargo workspaces

## v0.9.0 (2026-10-16)

### Feature
* **crate:** add crates.io release support

## v0.8.0 (2026-10-07)

### Feature
* **npm:** support npm package releases

## v0.7.0 (2026-09-07)

### Feature
* **build:** add explicit fixes for build warnings

## v0.6.2 (2026-09-04)

### Fix
* **setup:** ignore uv.lock in scaffolded projects

## v0.6.1 (2026-09-03)

### Fix
* disable hooking `setup` for vommit to prevent `edwh setup` from triggering it

## v0.6.0 (2026-09-02)

### Feature
* **release:** allow releases from the (non-main) current branch via flag

## v0.5.0 (2026-08-21)

### Feature
* **build:** add build configuration checks and fixes

### Documentation
* **build:** document build checks and warning suppression

## v0.4.0 (2026-08-18)

### Feature
* support editing a changelog entry during a bump or release

## v0.3.1 (2026-08-07)

### Fix
* **config:** preserve stable pyproject trailing newlines

## v0.3.0 (2026-08-07)

### Feature
* **migrate:** use distribution names for metadata version lookups

## v0.2.2 (2026-08-07)

### Fix
* allow `bump --no-changelog`

## v0.2.1 (2026-08-07)

### Fix
* improved maturin support for repo's that use git-dependencies

## v0.2.0 (2026-08-07)

### Feature
* version sources beyond pyproject.toml (e.g. Cargo.toml for maturin) (#15)

## v0.1.2 (2026-08-03)

### Fix
* **migration:** preserve config layout and bump defaults

## v0.1.1 (2026-08-03)

### Fix
* **migrate:** preserve publishing during v7 config migration

## v0.1.0 (2026-07-30)

### Features
* `vommit init` command to setup a new (uv + vommit) project
* **release:** add release subcommand
* migrate from PSR7 (#5)
* implemented `bump` command, with `--undo`  (#2)
* improvements in interactive `setup`
* better interactive that also looks at current values
* in progress interactive setup (not stored or anything yet)
* in progress vommit config classes
* **helper:** `canonical_version` helper
* stub cli
* initial version

### Fixes
* **migrate:** preserve authors and project tables
* **release:** support configurable commit authors
* don't crash on ignored `uv.lock`, hint at `--undo` when something like that does happen
* use `__version__ = version(__package__)`

### Documentation
* **readme:** shorten info about 'release' subcommand
