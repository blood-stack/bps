# bps

**A Linux system monitor written in Blood that keeps btop's keymap, defaults, panels and settings, and adds a transparent dashboard, a dedicated GPU panel and grouped process management.**

[Run](#build-and-install) · [Parity matrix](docs/parity.md) · [Measurements](docs/performance.md) · [Differential checks](docs/differential.md) · [Plan](plans/bps.md)

bps aims at full btop 1.4.8 feature parity: the same 89 keys and 75 legacy defaults, the same 41 themes and six settings tabs, and the same panels. On top of that it draws a compact dashboard with CPU and GPU percentages first, RAM on one line, network on two rates, and the rest of the space for a process list grouped by exact `comm` name and owner rather than executable path. AI agent families (`opencode`, `claude`, `codex`, `gemini`) collapse their helpers into one `◆` row, the CPU panel names the hottest group at 95%+ of one core, and every resource keeps its own color: CPU green, GPU violet, RAM amber, network cyan. `v` toggles between the dashboard and the btop-compatible layout, and a dedicated GPU panel reads the card's vendor interface directly.

Why it exists: the comparison release of btop on this machine reported `GPU_SUPPORT=false`, so its workload never sampled the GTX 1070 that bps reads live. bps keeps that work visible while staying close enough to btop that the settings, keys and help screens remain familiar.

Performance is not the whole story, and the repository says so. Three trials on a Ryzen 5 5500 measured a 72.1 ms median start against btop's 77.5 ms, but 5.79% idle CPU against 1.80% and 5,916 KiB RSS against 3,380 KiB. Against the pinned GPU-enabled build, a single trial measured 58.9 ms against 121.1 ms and 6,788 KiB against 27,476 KiB. Treat the first set as the honest baseline and the second as one sample.

## What you can do today

| Try it | What happens |
|---|---|
| `build/bps` | Opens the grouped dashboard with CPU, GPU, RAM, network and tasks. |
| `◆` rows | `opencode`, `claude`, `codex` and `gemini` rows sum their own helpers; the title shows the agent total and the CPU panel names the group at 95%+ of one core. |
| Colors | CPU graph green, GPU graph violet, RAM meter amber, download/upload cyan; hot rows are bold red. |
| `Enter` | Expands or collapses the selected task's PIDs. |
| `/` | Filters processes; `e` opens the tree view; `?` shows help; `q` quits. |
| `t` / `k` | Confirms SIGTERM or kill for the selected task with `y`. |
| `v` | Switches to classic btop-style panels and PID details. |
| `m`, `p`, `1`–`5` | Opens the menu, selects a preset, or toggles a panel. |
| `F2` | Opens six settings tabs; `Tab` changes category, arrows select or change a value, `Enter` edits, `Escape` returns. |
| `Ctrl-Z` / `Ctrl-R` | Suspends the monitor or reloads the configuration. |
| `bps --help` | Lists every flag; `bps --default-config` prints the defaults. |
| `bps -c FILE` | Reads an alternate config without saving it. |

bps reads `~/.config/bps/bps.conf`, or imports btop settings read-only, and saves changed preferences back to the bps file on exit. Mouse support and terminal-mode changes take effect on restart. The sidebar needs 68 columns when PIDs are shown.

## Tech stack

| Layer | Where it lives | Why this choice |
|---|---|---|
| Blood 0.0.25 | `workspace.blood`, `src/` | Small native binary, pinned dependencies in `package.lock`, no runtime or collector service. |
| `tui` and `regex` packages | `package.blood` dependencies | Terminal painting and filter matching are already engineered and tested upstream. |
| Linux procfs plus vendor telemetry | `src/scan.blood`, `src/nvidia.blood`, `src/amd.blood`, `src/intel.blood`, `src/sensors.blood` | CPU, memory, disk, network, mounts, sensors, ZFS and GPU counters come from the kernel or the vendor interface, not a daemon. |
| tmux harnesses | `tests/terminal`, `tests/differential`, `tests/performance` | Every layout and latency claim is measured against a pinned btop build in an isolated 120×32 or 120×36 session. |

## Build and install

Blood 0.0.25 on Linux, with the locked terminal packages fetched once:

```sh
blood pkg fetch
scripts/build          # writes build/bps
scripts/install        # replaces ~/.local/bin/bps, no sudo
```

`scripts/install` checks that `build/bps --version` prints `bps 0.1.0` before copying, and leaves btop and its configuration untouched. `BPS_INSTALL_DIR` overrides the destination.

## Verify

```sh
scripts/check
```

`scripts/check` type-checks, lints and tests the workspace, builds `build/bps`, checks `--version`, and verifies installation into a temporary home.

The heavier checks need reference material, and each states its own setup:

| Command | What it proves |
|---|---|
| `tests/terminal` | Filtering, resize, restoration and PID actions inside tmux. |
| `tests/performance .ref/btop/bin/btop` | Startup, idle CPU, RSS and filter latency against a btop build; prints one TSV row per monitor, no thresholds. |
| `scripts/parity` | Source inventory against the pinned checkout at `.ref/btop` (`cf1da590`); settings, controls and panel fixtures. |
| `scripts/reference` | Builds the GPU-enabled btop reference with Clang 19 and the extracted `libstdc++-14-dev` headers under `.ref/gcc14`. |
| `scripts/acceptance` | Runs parity, check, terminal, performance and strict differential in order. |

## Honest limits

- The [parity matrix](docs/parity.md) lists what is still short: theme gradients are pending, preset positions and styles are missing, and strict differential flags the extra `classic` setting and the legacy `--utf-force` alias that this plan requires.
- AMD and Intel devices, batteries and ZFS run on fixtures. NVIDIA and procfs were tested live. Mapped device aliases can lack disk graphs, and power sampling uses package 0.
- Process gradients need RGB, history covers visible rows only, and clock updates follow the sampling rate. Agent attribution walks up to eight parent processes, so a helper reparented to init loses its family.
- Disabling terminal sync also disables startup probes.
- PID membership is frozen at selection, with identity checks before signalling; the final syscall still has a race.
- The [differential checks](docs/differential.md) compare labels and positions, not dynamic values, graph pixels or mouse behaviour. No GPU runtime comparison or process action is performed there.

## Docs and license

[Parity matrix](docs/parity.md) · [Performance measurements](docs/performance.md) · [Differential checks](docs/differential.md) · [Implementation plan](plans/bps.md) · [Postmortems](docs/postmortem/)

No project license file is present. The bundled theme data keeps its own license in [`data/themes/LICENSE`](data/themes/LICENSE).
