# elo-sub-combo-elo: combo tuned on the real Elo browser

`submission.tgz` (fingerprint `e38552b74c4b55dec0521aa6ae98c01e9558340f56cd9b129a5b9fe61c7e480d`, MIT, baseline `975690a`).

It is combo (`fd35cc93`, repo `elo-sub-combo`) plus two changes found by profiling on Elo 0.1.0, the Linux build the validator runs (`github.com/elobrowser/releases`, released 12-12 14:06 UTC). The two commits are in [patches/](patches/).

## What changed

1. **No re-selection of the task space before every page operation** (`5dd99ae`). The native gate called `elo.useTaskSpace` before each operation, about 23 times per run. Elo keeps the selected space per control connection (`resources/app/src/main/control.js`), and every selection this process makes goes through the SDK's wrapped `useTaskSpace`. The gate now skips the call when the recorded selection already names that space. Creating, claiming or closing a space clears the record, so the next operation selects again.
2. **`page.goto` wakes on the page's own events** (`ad0e4c7`). The commit and load waits polled every 15 and 20 ms. When a read ran just before the load event, the wait slept up to a full interval after the document was ready. `goto` now passes a sleep that ends early on the main frame's `frameNavigated`, `domContentEventFired`, `loadEventFired` or `frameStoppedLoading`. The reads still decide, so a missed event costs at most the old poll interval.

Checks:
- The official `miner.ts pack` and `check` pass (red lines and sandbox build) on subnet113 `64edf20`.
- `npm test` passes 685/685, including typecheck.

## Measurements (real Elo 0.1.0, validator-sized rounds: screen 12×1, full 12×5×5)

Both builds ran in the same round, sandboxed with Xvfb like the validator. Each seed is a new random one.

| seed | combo | combo-elo | combo time / combo-elo time |
|---|---|---|---|
| 0x3fea… | 1.6867 | **1.7034** | 1.0073 |
| 0x5d7c… | 1.6833 | **1.6986** | 1.0076 |
| 0x21a0… | 1.6672 | **1.6843** | 1.0087 |
| 0x8807… | 1.6782 | **1.6910** | 1.0076 |
| 0x2fd4… | 1.6862 | **1.7028** | 1.0073 |
| 0x6965… | 1.6874 | **1.6970** | 1.0088 |
| 0xa7f0… | 1.6994 | **1.7162** | 1.0085 |
| 0xecf6… | 1.6967 | **1.7069** | 1.0088 |
| 0x9112… | 1.6668 | **1.6803** | 1.0078 |
| 0x0768… | 1.6957 | **1.6993** | 1.0057 |
| 0x5440… | 1.6765 | **1.6964** | 1.0071 |
| 0xd60a… | 1.6659 | **1.6777** | 1.0077 |
| 0x95e0… (faster machine) | 1.8890 | **1.8916** | 1.0036 |

- The first 12 rows come from the team VPS and the last from a faster local machine. Absolute scores depend on the machine, so compare within a row.
- combo-elo scored higher in 13 of 13 rounds. In the paired comparison it was faster in 13 of 13, by +0.74% on average (t = 18.7).
- Failures were the same in both builds and always on attempts the baseline also failed (`order-return`), so they cost nothing.

## Where the time goes on Elo (profile, per run, about 640 ms)

| Part | ms | Who controls it |
|---|---|---|
| Electron start and host connection | ~90 | Elo |
| SDK bundle import | ~11 | us; mostly compile. A fully minified bundle (−56% size) imported only 0.3–2 ms faster |
| task space creation | ~39 | mostly Elo's window creation (~28) |
| site delay | ~350–400 | the task site holds the response; Chromium also holds commands to that page until the navigation commits |
| work after the delay | ~105 | mostly server response and rendering after navigations |
| exit | ~40 | the Elo host closing its DevTools WebSocket (same for the baseline) |

## Notes

- Round 1 starts at block 9,710,000 (about 12-13 01:10 UTC). The line published last before that block is the one measured.
- The archive must be downloadable from that block. Either share this repository with `elobrowser` (Settings, Collaborators) before that block, or use the new `miner.ts publish ... --upload` from subnet113 `64edf20`, which keeps the file at the project and needs no invitation.
- Raw address for `--url`: `https://raw.githubusercontent.com/chago97/elo-sub-combo-elo/<commit>/submission.tgz`.
