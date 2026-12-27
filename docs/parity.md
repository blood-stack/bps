# btop 1.4.8 parity matrix

Run `scripts/parity` with the pinned checkout at `.ref/btop`. Each fixture row defines a comparison target. Source checks verify the inventory. Runtime status below tracks implementation.

| Surface | Fixture | Runtime |
|---|---|---|
| 89 keys, 75 legacy defaults | [Settings](../fixtures/settings/) | Six tabs, round trip, read-only import and atomic save. Stored only because of missing support or transparency requirements include theme_background, rsmi_measure_pcie_speeds and log_level |
| 41 themes | [Digests](../fixtures/settings/themes.sha256) | Five foreground roles. Gradients pending |
| CLI and legacy aliases | [Flags](../fixtures/controls/cli.tsv), [aliases](../fixtures/controls/legacy.tsv) | Parsed. Presets select panels only. Build details on interactive --version |
| Keyboard, mouse and menus | [Controls](../fixtures/controls/) | Selection, wheel, drag, Vim, help, all 90 settings, panel presets, suspend, scaling and reset. Missing preset positions and styles |
| Linux panels and collectors | [Features](../fixtures/panels/linux.tsv) | Compact and classic panels, PID histories, sensors, mounts, ZFS and GPU counters. Local mounts, one dedicated GPU panel, inline GPUs, regex filters and local usernames |

The [comparison](differential.md) and [performance measurements](performance.md) cover the pinned GPU-enabled build and the GPU-disabled release. Strict acceptance remains open.

## Limits

- AMD and Intel devices, batteries and ZFS use fixtures. NVIDIA and Linux procfs were tested live. Mapped device aliases can lack disk graphs. Power sampling uses package 0.
- Process gradients require RGB. History covers visible rows. Clock updates follow sampling. Disabling terminal sync disables startup probes. Terminal mode changes need a restart.
- PID membership is frozen at selection. Identity checks reduce the risk of PID reuse between lookup and signalling. The final syscall still has a race.
- Strict comparison flags `classic` and `--utf-force`. The approved plan requires both features. The comparison checks representative frames and controls, with remaining differences in layout, colors, themes and settings behavior.
