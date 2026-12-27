# bps

bps is a Linux system monitor in development. Run `build/bps` in a terminal.
Use Enter to expand a group, / to filter, e for the tree, ? for help and q to
quit. Confirm actions with y. The [parity matrix](docs/parity.md) tracks gaps.

Press v for classic panels and PID details. Use m for the menu, p for presets,
1–5 for panels and Ctrl-Z to suspend. The sidebar needs 68 columns with PIDs.

Use `bps --help` for flags and `bps --default-config` for defaults. bps reads
`~/.config/bps/bps.conf` or imports btop settings read-only. Changed preferences
save to the bps file on exit. Press Ctrl-R to reload. Mouse and terminal mode
changes take effect on restart.

F2 opens six settings tabs. Use Tab to switch categories, arrows to select or
change a value, Enter to edit, and Escape to return. The [parity matrix](docs/parity.md)
lists remaining differences. Run `scripts/acceptance` after preparing the pinned
GPU reference as described in [differential checks](docs/differential.md).

## Build and verify

Use Blood 0.0.25 on Linux. Run `blood pkg fetch` for the locked terminal packages.
From the repository root, run the full check.

```sh
scripts/check
```

This type-checks, lints and tests the workspace, builds `build/bps`, checks
that `--version` prints `bps 0.1.0` and verifies installation in a temporary
home directory.

Run `tests/terminal` with tmux to exercise filtering, resize and restoration.

## Install

Run `scripts/build` for a local build. To build and replace
`~/.local/bin/bps` for your user, run `scripts/install` without sudo.
The installer leaves btop and its configuration untouched.
