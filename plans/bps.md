no commit

# bps — btop replacement in Blood

Build a Linux system monitor with full [btop 1.4.8](https://github.com/aristocratos/btop/releases/tag/v1.4.8) feature parity, a transparent dashboard, prominent GPU usage and grouped process management.

## 1. Default dashboard

```text
╭─ CPU ─────────────────────────╮╭─ GPU · GTX 1070 ─────────────╮
│  32%  ⣀⣤⣶⣄⣀⣴⣶⣦⣄⣀⣀⣤⣦⣄⣀⣀  ││  47%  ⣀⣤⣶⣷⣦⣄⣀⣤⣶⣄⣀⣀⣤⣶⣄   │
│  4.2 GHz             58°C    ││  VRAM 3.4 / 8 GB       61°C  │
╰──────────────────────────────╯╰───────────────────────────────╯
 RAM  ████████░░░░░░  18.2 / 32 GB       ↓ 2.1 MB/s   ↑ 340 KB/s
╭─ Tasks ──────────────────────────────────────────────────────╮
│   Application          Processes       CPU        Memory     │
│ ▸ chrome                      32      18.4%       4.21 GB    │
│ ▸ vesktop                     10       5.2%       1.08 GB    │
│ ▸ kitty                        6       2.1%       382 MB     │
│   bps                          1       0.3%        12 MB     │
╰──────────────────────────────────────────────────────────────╯
 / Filter   Enter Expand   t Terminate   k Kill   v View   ? Help
```

Illustrative values.

- Preserve Kitty's existing 70% opacity through terminal-default backgrounds.
- Keep CPU and GPU percentages prominent, with live graphs.
- Compress RAM into one line and network into two rates.
- Give remaining space to processes.
- `v` switches between this dashboard and the full btop-compatible layout.

### Grouped tasks

Group by exact Linux process name and owner, regardless of executable path.

| Action | Behaviour |
|---|---|
| `Enter` | Expand or collapse individual PIDs |
| `t` | Confirm SIGTERM for the selected task |
| `k` | Confirm SIGKILL |
| `s` | Choose another signal |
| `N` | Change priority |
| `e` | Switch to process tree |
| `/` | Filter applications and processes |

Sum CPU and RSS across members. Show member count and individual PID details.

Group actions freeze the selected membership, display the target count, and revalidate PID, start time, owner and name before acting. Skip disappeared or changed processes. Report partial failures. Never invoke `killall` directly.

## 2. Architecture and parity

| Component | Decision |
|---|---|
| Language | Blood 0.0.25 exclusively. No new C or FFI bindings |
| Terminal | Blood `pkg/tui` and `pkg/terminal` |
| Core | Pure sampling calculations, history, sorting, grouping and state transitions |
| Linux collectors | `/proc`, `/sys` and existing Blood system APIs |
| GPU | `nvidia-smi`, AMD sysfs and installed AMD/Intel monitoring helpers |
| Missing OS APIs | Direct executable arguments, bounded timeouts, no shell interpolation |
| Configuration | `~/.config/bps/bps.conf`, with read-only btop configuration import |
| Installation | `~/.local/bin/bps` |

Pin upstream commit `cf1da5900b1e9eaa1c20fd7148dd812b43340b8a`.

Maintain a parity matrix covering all 89 upstream configuration keys, 41 themes, CLI options, keyboard and mouse actions, panels, menus, sensors, battery, disks, ZFS, network, process details and GPU monitoring.

Support the installed 1.3.0 configuration and legacy CLI spellings. Preserve the requested dashboard defaults when importing existing settings. Keep original btop files untouched.

Unavailable hardware metrics display an unavailable state. Never substitute zero or simulated data.

**Prior art** includes [btop](https://github.com/aristocratos/btop) for behaviour, [bottom](https://github.com/ClementTsang/bottom) for sampling, [procfs](https://github.com/eminence/procfs) for process parsing, and sibling `banger` for Blood terminal lifecycle.

## 3. Implementation cards

Execute sequentially. Split each subsystem into independently testable source-and-test pairs.

| Order | Card | Acceptance |
|---|---|---|
| 1 | `bootstrap` | Pinned workspace, build, test and installation gates |
| 2 | `parity-spec` | Versioned upstream inventory and test fixtures |
| 3 | `sampling` | Accurate CPU, memory, disk and network deltas |
| 4 | `processes` | PID identity, sorting, filtering, details and trees |
| 5 | `group-actions` | Grouped tasks, confirmation and safe signalling |
| 6 | `gpu` | Live GPU utilization, VRAM, temperature and supported vendor metrics |
| 7 | `dashboard` | Transparent compact layout and current user preferences |
| 8 | `classic` | Full btop panels, graphs, presets and navigation |
| 9 | `configuration` | Themes, options, persistence and legacy compatibility |
| 10 | `parity-gate` | Differential tests, performance measurements and terminal recovery |
| 11 | `cutover` | Verified installation and i3 shortcut with fallback |

Each card specifies owned files, signatures, dependencies, RED/GREEN tests, deterministic completion command and Conventional Commit subject.

## 4. Worker metaprompt

Create `plans/bps.md` and `prompts/bps.md` together when write access is enabled. Initialize Git in the existing directory, preserving `idea.md`. Commit both before launching workers.

Target model is `1214-eco` (`opendesign/deepseek-v4.1-flash-eco`).

```prompt
Implement only card {{CARD}} from plans/bps.md.

Read its contract, dependencies, parity requirements, upstream
references and owned files. Preserve all existing user work.

Use Blood 0.0.25 exclusively. Look up unfamiliar APIs in the
pinned Blood source. Add no C, new native bindings, shell-based
runtime logic or substitute implementations in other languages.

Write the defining tests first. Confirm the expected failure.
Implement the smallest change that passes. Preserve established
interfaces and never weaken tests or parity requirements.

Use synthetic fixtures and disposable child processes.
Never signal real user applications or modify btop configuration.
Keep slow collectors outside the terminal event loop.

Run the card's exact completion check. Report any unsupported
behaviour honestly. Stop after three failed attempts at one step.

Report status, changed files, commands with exit codes, passing
test evidence, parity gaps and risks. Do not begin another card.
```

The saved plan includes the eight-section prompt evaluation report, exact per-card launch commands and approval boundaries.

## 5. Verification and cutover

- Test counter resets, malformed procfs data, PID reuse, process churn, truncated names, permission failures and missing GPU tools.
- Reproduce ten same-name disposable processes. Verify one grouped row, expansion, cancellation, group termination and single-PID termination.
- Compare CLI behaviour, configuration, controls and classic terminal frames against pinned btop.
- Test resizing, mouse input, suspend/resume, transparent backgrounds and terminal restoration.
- Measure startup, idle CPU, RSS and input latency against btop at identical refresh intervals.
- Require clean Blood checks, lint, tests and release build.
- Switch `$mod+F11` on workspace 11 to `bps` after acceptance. Fall back to `/usr/bin/btop` when `bps` is unavailable. Apply and verify the managed i3 configuration.

**Verified locally:** Blood 0.0.25, GTX 1070 utilization reporting, ten Vesktop processes, Kitty transparency configuration and the existing i3 shortcut.

**Risks:** Other GPU vendors require hardware validation. Linux process names can truncate. Existing Blood PID signalling leaves a small PID-reuse race despite identity checks.


## Execution ledger

Use GPT-6.3 Astra medium per latest instruction. Work in isolated branches. Integrate and verify each card before starting the next. Each module owns its matching _tests.blood file. RED means missing API or failing acceptance assertion. GREEN requires the card check and full regression suite. Keep idea.md untouched.

| Done | Card | Owner and contract | Check | Subject |
|---|---|---|---|---|
| [x] | bootstrap | workspace, scripts, main → version | scripts/check | feat: bootstrap bps release build and version CLI |
| [x] | parity-spec | docs/parity.md, fixtures → pinned inventory | scripts/parity | test: verify pinned parity inventory |
| [x] | sampling | src/cpu, memory, io → counter deltas and snapshots | scripts/check | feat: implement sampling |
| [x] | processes | processes → PID snapshots and trees | scripts/check | feat: implement processes |
| [x] | group-actions | groups → frozen targets and outcomes | scripts/check | feat: implement group-actions |
| [x] | gpu | gpu → optional device readings | scripts/check | feat: implement gpu |
| [x] | dashboard | dashboard → compact frame and keys | scripts/check | feat: implement dashboard |
| [x] | classic | classic → full frame and navigation | scripts/check | feat: implement classic |
| [x] | configuration | config → settings and CLI | scripts/check | feat: implement configuration |
| [x] | agent-insight | src/agents, state, dashboard, runtime → agent families, hot groups, resource colors | scripts/check | feat: surface agent families and hot CPU groups |
| [ ] | parity-gate | tests → differential and performance gates | scripts/acceptance | feat: implement parity-gate |
| [ ] | cutover | install and managed i3 → verified fallback | scripts/install | feat: implement cutover |

Approval covers local implementation and disposable fixtures. Only switch i3 after acceptance. Record gaps and evidence here.

## Verification

- Bootstrap passed `scripts/check` with one test, zero lint findings, release build and disposable install. The version-only binary remains in build until the monitor is usable.
- Pinned btop reference lives in ignored `.ref/btop`. Blood source lives in sibling `../official/blood-code` at tag v0.0.25.
- `scripts/parity` passed against the pinned checkout. Runtime coverage tracked in [matrix](../docs/parity.md).
- 14 tests passed, including live procfs. Six unwired exports await dashboard and classic integration. Full lint required for acceptance.
- 26 tests passed. Linux ELF64 little-endian auxv, literal filters, numeric UID and total-tick ranking. Regex, usernames and lifetime CPU remain open.
- 35 tests passed. Ten disposable children survived cancellation, then one PID and the remaining group received SIGTERM. Identity rechecked before action. PID reuse race remains.
- 43 tests passed. GTX 1070 matched live driver. AMD sysfs and Intel helper fixtures only. Missing vendor metrics remain unavailable.
- 57 tests, zero lint findings, release and installation passed. tests/terminal passed after build completion. Mouse, classic and configuration pending.
- 71 tests, clean lint, release and install passed. Verified suspend and resume in tmux. Classic is partial. See matrix for limitations.
- 83 tests, clean lint, build, install, PTY passed. All settings parse. Runtime subset and five foreground roles. Pinned build failed on GCC 13, release comparison uses 1.4.8+87bb161.
- Strict acceptance failed on classic geometry, F2 ordering, legacy help alias and extra defaults. Keep required aliases and GPU settings. Match layout and menu, then rerun. Cutover blocked.
- Rerun passed 94 tests and matched classic heading geometry and F2 selection. Strict comparison still flags the required extra settings and alias. The full runtime matrix and pinned GPU comparison remain incomplete.
- Pinned GPU reference built with Clang 19 and GCC 14 headers. 109 tests passed with clean lint, release and PTY checks. All 89 defaults match. Strict comparison still reports classic and the legacy help alias. Cutover remains blocked.
- Integrated 131 tests, clean lint, release, byte-verified install, settings UI, expanded NVIDIA and sensor metrics, PID histories and disk graphs. The strict gate remains open. See docs/parity.md for incomplete features. F11 still launches btop.
- Final acceptance passed PTY action and terminal recovery checks. Strict comparison exited 1 for classic and --utf-force. Need an explicit acceptance decision on intentional differences and remaining gaps before cutover.
- 140 tests, clean lint, release and install under load. The dashboard now merges agent helpers by nearest agent ancestor, colors CPU/GPU/RAM/network separately, names the hottest 95%+ group on the CPU panel, and pins the top rows instead of chasing a cooled selection. Live 120×36 tmux capture showed `◆ opencode`, hot rows in bold red and the selected slot staying at the top.
