# elo-sub: combo-elo plus edge-click and exit fixes

`submission.tgz`: fingerprint `1268d05931e623b51262060528e56ff15688f9ccc72fc6e03915a9e21ad04ca7`, MIT, baseline `975690a`.

This is combo-elo (`e38552b7`, the previous commit of this repository, `d1b9b8e`) plus two fixes. All five commits on top of combo are in [patches/](patches/): 0001–0002 are combo-elo, 0003–0005 are new.

## What changed since combo-elo

1. **Press the element's center when only a sliver of it shows at the viewport edge** (0003, 6 lines in `src/driver/action-target.ts`). When less than 4 px of an element showed at the viewport edge, the press point was the middle of that sliver. On Elo 0.1.0 the press then missed the element. This is why `order-return` failed on some instances, for the baseline, combo and combo-elo alike. The press point is now the element's center, which makes the driver scroll it into view first. The five instances that failed in every build now pass. The change is the same as the one in c2s.
2. **An unanswered CDP command no longer holds the host process open** (0004). `taskSpace()` returns before the tab attach answers. If a script opened its task space and did nothing else, the host closed the connection with the attach still pending. That command's 15 s response timer then kept the process alive: the run took 15.2 s instead of 0.2 s. The timers are now unref'd, and the open connection still keeps the process alive while an answer can come. Scripted tasks always call `goto` first, so they never hit this. A model agent's script could. c2s, combo, union4 and union5 all have this delay.
3. A unit test for the press point (0005).

Checks:
- The official `miner.ts pack` and `check` pass on subnet113 `64edf20`.
- `npm test` passes 686/686, including typecheck.
- No red-line findings.

## Measurements (real Elo 0.1.0, validator-sized rounds: screen 12×1, full 12×5×5)

The candidates in each row ran in the same round, sandboxed with Xvfb like the validator. Absolute scores depend on the machine, so compare within a row.

Team VPS, against the other entries:

| seed | this | combo | union5 | c2s |
|---|---|---|---|---|
| 0xffd16c… | **1.7339** | 1.7129 | 1.7128 | 1.7180 |
| 0x5e2c67… | **1.6783** | 1.6728 | 1.6616 | 1.6586 |
| 0xc8faa1… | **1.7042** | 1.6871 | 1.6917 | 1.6839 |
| 0x31fde6… | **1.7120** | 1.6942 | 1.6878 | 1.6817 |
| 0xef2c13… | **1.7168** | 1.6949 | 1.6970 | 1.6885 |
| 0xc81194… | **1.7192** | 1.7035 | 1.6988 | 1.6984 |

On the same attempts, this build was faster than combo by about 0.7%, than union5 by about 1.2% and than c2s by about 1.3%. It had no failed runs. combo failed the attempts the baseline failed.

Team VPS, against combo-elo (same runtime code as this build, before the test commit):

| seed | this | combo-elo | union5 |
|---|---|---|---|
| 0x9885de… | **1.7007** | 1.6936 | 1.6812 |
| 0x438ba1… | 1.7058 | **1.7078** | 1.6768 |
| 0xafbec9… | **1.7263** | 1.7216 | 1.7074 |
| 0x352ecb… | 1.7308 | **1.7324** | 1.7197 |
| 0xf6ef0b… | **1.7102** | 1.7008 | 1.6858 |
| 0xecb660… | **1.7136** | 1.7053 | 1.6923 |

On the same attempts this build and combo-elo are equally fast (within ±0.5 ms). The difference is the failures: combo-elo failed the same 1–3 `order-return` attempts as the baseline in every round, and this build failed none. Over the six rounds the average is 1.7146 against 1.7103.

Faster local machine:

| seed | this | other builds in the same round |
|---|---|---|
| 0x5c3c74… | 1.9276 | combo-elo 1.9360 (equal on the same attempts) |
| 0x474e1a… | **1.8853** | union5 1.8798, combo-elo 1.8743 |
| 0x38630f… | **1.9194** | combo 1.9050, c2s 1.8988 |
| 0x73b8bf… | 1.8546 | union5 1.8546 (this build 0.7% faster on the same attempts) |

## Notes

- Round 1 starts at block 9,710,000 (about 12-13 01:11 UTC). The line published last before that block is the one measured.
- To replace an uploaded entry, publish this archive again with `--upload` from the same hotkey. The new line overwrites the old one.
- For `--url`, use the raw address with this commit's hash: `https://raw.githubusercontent.com/datacenter43/elo-sub/<commit>/submission.tgz`. Only validators that can read the file measure it. An upload or a private repository shared with `elobrowser` reaches the project's validator only. A public address reaches every validator.
