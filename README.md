# bps

bps is a Linux system monitor in development. The bootstrap release reports
its version. The [implementation plan](plans/bps.md) tracks dashboard and
process-management features.

## Build and verify

Use Blood 0.0.25 on Linux. From the repository root, run the full check.

```sh
scripts/check
```

This type-checks, lints and tests the workspace, builds `build/bps`, checks
that `--version` prints `bps 0.1.0` and verifies installation in a temporary
home directory.

## Install

Run `scripts/build` for a local build. To build and replace
`~/.local/bin/bps` for your user, run `scripts/install` without sudo.
The installer leaves btop and its configuration untouched.
