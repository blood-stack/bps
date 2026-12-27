# Pinned btop reference build

GCC 13 failed to build btop 1.4.8 because its standard library lacks std::ranges::to. This blocks comparison with a locally compiled reference. Lookup for std::ranges::to btop g++-13 returned unrelated X11 guidance and no registered fix. Use the official release binary and verify its version.

The downloaded archive matched GitHub's SHA-256. Its executable is at .ref/btop/bin/btop after extracting the archive's leading ./ component. It reports 1.4.8+87bb161 and GPU_SUPPORT=false. Use it only for release comparisons. Exact pinned-commit binary and GPU comparison remain open.
