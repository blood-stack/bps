# btop 1.4.8 parity matrix

Run `scripts/parity` with the pinned checkout at `.ref/btop`. Each fixture row defines a comparison target. Source checks verify the inventory. Runtime status below tracks implementation.

| Surface | Fixture | Runtime |
|---|---|---|
| 89 keys, 75 legacy defaults | [Settings](../fixtures/settings/) | Round trip, read-only import and atomic save. Runtime subset includes interval, panels, sorting, tree, CPU, memory, disk, theme and terminal modes |
| 41 themes | [Digests](../fixtures/settings/themes.sha256) | Five foreground roles. Gradients pending |
| CLI and legacy aliases | [Flags](../fixtures/controls/cli.tsv), [aliases](../fixtures/controls/legacy.tsv) | Parsed. Presets select panels only. Build details on interactive --version |
| Keyboard, mouse and menus | [Controls](../fixtures/controls/) | Selection, wheel, drag, Vim, help, 11 options, panel presets, suspend, scaling and reset. Missing preset positions and styles |
| Linux panels and collectors | [Features](../fixtures/panels/linux.tsv) | Compact and classic panels, current PID details, sensors, mounts and ZFS counters. One GPU visible, limited history. Regex filters and local usernames supported |

The [comparison](differential.md) and [performance measurements](performance.md) cover the pinned GPU-enabled build and the GPU-disabled release. Strict acceptance remains open.
