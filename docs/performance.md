# Linux monitor performance

Run `scripts/build`, then `tests/performance .ref/btop/bin/btop` from the project root.
The optional second argument selects another bps release binary. The harness needs
Bash, tmux, GNU date, awk, getconf and Linux procfs. It prints one TSV row per
monitor and fails if a process never draws its task list, opens no filter or fails
to quit. It sets no performance thresholds.

## Method

Each monitor runs alone in a new 120 × 36 tmux session with an empty temporary
home and config directory. Both use `-u 1000`. The harness starts bps first.
It verifies the pane PID against the requested executable before sampling.

- Startup runs from immediately before exec to the first captured process row.
- After a two-second warm-up, idle CPU is the change in user and system ticks
  over five seconds, including reaped helpers. One logical CPU equals 100%.
  The denominator uses the measured wall time and `getconf CLK_TCK`.
- RSS is the monitor's `VmRSS` in KiB at the end of that window. It excludes
  helper memory and tmux.
- Input latency runs from sending `/` to seeing the filter prompt. The harness
  cancels with Escape, then quits with q. It never signals monitored tasks.

Startup and input timings include tmux capture, shell scheduling and a 5 ms
poll delay between unsuccessful reads. They measure visible pane changes,
not a physical display. A busy host and changing process counts affect results.

## Local measurements

Three consecutive trials on 2026-12-27 used a Ryzen 5 5500 and Linux
6.8.0-155-generic. bps 0.1.0 at c9fdd01 sampled an NVIDIA GTX 1070.
The btop 1.4.8+87bb161 release reports `GPU_SUPPORT=false`. Its workload
omits GPU collection. The difference cannot be attributed to one cause.

| Monitor | Trial | Startup ms | Idle CPU % | RSS KiB | Filter ms |
|---|---|---:|---:|---:|---:|
| bps | 1 | 72.1 | 5.59 | 5880 | 13.5 |
| bps | 2 | 91.4 | 5.99 | 5916 | 7.7 |
| bps | 3 | 71.9 | 5.79 | 6012 | 12.0 |
| **bps** | **Median** | **72.1** | **5.79** | **5916** | **12.0** |
| btop | 1 | 77.5 | 1.40 | 3380 | 8.8 |
| btop | 2 | 64.1 | 1.80 | 3380 | 12.1 |
| btop | 3 | 79.5 | 1.80 | 3396 | 13.5 |
| **btop** | **Median** | **77.5** | **1.80** | **3380** | **12.1** |

bps used 3.99 percentage points more CPU and 2536 KiB more RSS at the median.
The input latency difference is smaller than the sampling interval.

| Release | SHA-256 |
|---|---|
| bps | `6a5daa0b70a6b0b5ed4f1d903157a60af57aaddd2994df1df2d85f8105388368` |
| btop | `13ef2031016ba7600021797c391e1bd6c114874f2443e19064544b48767e515d` |

The subsequent acceptance run used the pinned GPU-enabled 1.4.8+cf1da59 build and bps at 44b2697. One trial measured bps at 58.9 ms startup, 4.79% idle CPU, 6788 KiB RSS and 8.1 ms filter latency. btop measured 121.1 ms, 2.00%, 27476 KiB and 13.3 ms respectively. These are individual measurements.

The final single trial with PCIe sampling enabled measured bps at 136.2 ms startup, 6.99% idle CPU, 6996 KiB RSS and 8.0 ms filter latency. The pinned btop measured 125.5 ms, 1.80%, 27496 KiB and 19.6 ms respectively.
