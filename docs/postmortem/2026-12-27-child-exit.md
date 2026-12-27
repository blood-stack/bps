# Disposable child exit race

The ten-child fixture passed alone and failed in the full suite with 34 of 35 tests passing. Group termination coverage is blocked. Investigate child exit timing and verify uncached runs.

Lookup for `spawn_stdin SIGTERM` returned an unrelated launch namespace incident and no registered fix. This test owns its children and reads their exit statuses directly.

Run eight reproduced the grouping failure. Immediate snapshots can precede exec completion. The transient name was not captured. Wait up to 100 ms for each owned cat to sleep, then wait for zombie state before closing stdin so EOF cannot compete with SIGTERM. Twelve uncached repetitions and the integrated 35-test suite passed. This is a fixture-specific fix.
