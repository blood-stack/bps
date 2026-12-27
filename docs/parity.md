# btop 1.4.8 parity matrix

Run `scripts/parity` with the pinned checkout at `.ref/btop`. Each fixture row defines a comparison target. Source checks verify the inventory. Runtime status below tracks implementation.

| Surface | Fixture | Runtime |
|---|---|---|
| 89 keys, 75 legacy defaults | [Settings](../fixtures/settings/) | Pending |
| 41 themes | [Digests](../fixtures/settings/themes.sha256) | Pending |
| CLI and legacy aliases | [Flags](../fixtures/controls/cli.tsv), [aliases](../fixtures/controls/legacy.tsv) | Version only |
| Keyboard, mouse and menus | [Controls](../fixtures/controls/) | Selection, wheel, help, menu, presets, suspend. Missing drag, Vim bindings, network scaling and reset |
| Linux panels and collectors | [Features](../fixtures/panels/linux.tsv) | Compact and classic panels, current PID details, sensors and mounts. One GPU visible, limited core rows, no full history or ZFS display |
