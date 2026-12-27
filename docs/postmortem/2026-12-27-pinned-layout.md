# GPU-enabled reference geometry

The pinned source built with Clang 19 and locally extracted GCC 14 headers. It reports 1.4.8+cf1da59 with GPU support. All 89 defaults matched. The 120×32 comparison failed because the process heading was on row 13 in btop and row 12 in bps. Lookup for btop GPU heading row returned unrelated guidance. The pinned renderer adds a row for each inline GPU in Auto mode. Verify both reference variants after adjusting the layout.

The renderer now reserves space for inline GPUs. Both references passed the heading check. The pinned GPU build showed row 13 and the GPU-disabled release showed row 12 with GPU sampling disabled in bps. The 109-test suite and terminal checks passed. The strict run still flags the extra settings and help alias.
