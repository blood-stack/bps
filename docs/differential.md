# btop differential checks

Run the comparison from the bps root after building bps. The harness checks CLI behavior and default settings, then drives both programs in separate 120×32 sessions on a private tmux server. It uses temporary HOME and XDG directories and sends only navigation and quit keys.

```sh
tests/differential .ref/btop/bin/btop
tests/differential .ref/btop/bin/btop --strict
```

The default run accepts this documented baseline and fails on unexpected results. Strict mode also fails for reported differences. Set `BPS_BIN` to compare another build. The check requires Bash, GNU coreutils, tmux and the Linux x86-64 btop 1.4.8+87bb161 release with SHA-256 `13ef2031016ba7600021797c391e1bd6c114874f2443e19064544b48767e515d`. This binary reports GPU support disabled. The pinned source inventory is checked separately by `scripts/parity`.

## Observed results

The normal run exited 0 and the strict run exited 1. All 13 CLI exit checks matched. Both help screens list all 13 reference long options. The 77 shared default settings matched exactly. Both programs showed CPU, memory, disk, network and process information with the startup filter. Keys 2 and 3 hid and restored the memory and network panels. Right switched CPU lazy sorting to PID. Help and options opened with h and F2 and closed with Escape.

| Difference | btop release | bps |
|---|---|---|
| Help aliases | `--force-utf` | Also advertises legacy `--utf-force` |
| Defaults | 77 settings | 12 additional GPU keys and `classic` |

The GPU-disabled comparison uses an empty shown_gpus list for bps. Both headings start on row 12 at 120×32. For the pinned GPU build, both start on row 13. Both F2 menus start on Color theme. The strict run still flags extra keys and aliases required by the plan. The comparison does not establish full runtime parity.

Run `scripts/reference` using Clang 19 and the Ubuntu libstdc++-14-dev headers extracted under .ref/gcc14. The build uses the pinned source and enables GPU support. Run `tests/differential .ref/btop/bin14/btop` to compare all 89 defaults. The only extra setting in this comparison is classic.

Frame checks compare selected labels and positions. They omit dynamic values, process names, terminal colors, graph pixels and mouse behavior. The CPU panel height can vary with hardware. This baseline came from a 12-logical-CPU host. No GPU runtime comparison or process action is performed.
