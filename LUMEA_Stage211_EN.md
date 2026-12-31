# LUMEA Stage 211 — When should AV2 cropping build a map?

January 1, 2027 · [日本語](LUMEA_Stage211_JA.md) · [216 first-use runs](LUMEA_Stage211.csv) · [276 session calls](LUMEA_Stage211_sessions.csv) · [Home](README.md)

**Stage 208 had the lowest median first-use time on both clips.** With one expected reuse, Stage 211 always selected crop-only. Its median elapsed time was 2.73% lower than stock AVM on motion and 0.62% higher on flat. Across 492 calls, the requested YUV bytes, complete NUT files containing FFV1 and re-decoded crops matched the reference. Extra AV2 bytes were zero. Pixels outside the crop are not guaranteed.

## First use

Medians of 18 runs per method in milliseconds. Positive savings indicate shorter elapsed time than stock AVM.

|Clip|Method|Elapsed|CPU|Time saved|
|---|---|---:|---:|---:|
| motion | AVM | 204.71 | 208.30 | +0.00% |
| motion | crop-only | 178.21 | 180.83 | +12.94% |
| motion | 208 | 176.76 | 178.98 | +13.66% |
| motion | 209 | 370.03 | 386.95 | -80.76% |
| motion | 210 | 183.51 | 184.50 | +10.36% |
| motion | 211 | 199.12 | 202.50 | +2.73% |
| flat | AVM | 141.88 | 145.57 | +0.00% |
| flat | crop-only | 165.13 | 166.73 | -16.39% |
| flat | 208 | 141.69 | 143.19 | +0.13% |
| flat | 209 | 263.04 | 265.85 | -85.40% |
| flat | 210 | 143.02 | 144.12 | -0.80% |
| flat | 211 | 142.75 | 144.46 | -0.62% |

Stock AVM transfers full pictures before cropping. Crop-only reconstructs full pictures and transfers selected rows. Stage 208 skips selected work in the last picture. Stage 209 runs a preliminary scan for backward dependency analysis. Stage 210 collects references during decoding for future use. Stage 211 estimates whether to build the map. Each method occupied each position three times per clip and every ordered pair of distinct methods occurred three times in adjacent positions. Stage 211 and crop-only used the same decoding path here. Variability prevents attributing the time difference solely to the selection logic.

## Repeated requests for the same region

Median total elapsed milliseconds per session. The last column counts sessions in which automatic selection built a map.

|Clip|Calls|Crop-only|Forced map|Auto|Map built|
|---|---:|---:|---:|---:|---:|
| motion | 2 | 316.37 | 444.07 | 366.14 | 0/4 |
| motion | 4 | 736.91 | 687.52 | 729.62 | 0/4 |
| motion | 11 | 2029.60 | 2109.93 | 2123.03 | 2/4 |
| flat | 2 | 304.98 | 287.20 | 293.08 | 0/12 |

On motion, automatic selection built a map for the first two of four 11-call sessions. Predicted skips fell from 127 to 110.5 to 102.25 against 94 observed. Build cost and unit time estimates also changed. The last two sessions used crop-only. Skipping map construction provides no fresh training observation. On flat, the TIP picture type disabled map creation even under the forced policy. All three used the same decoding path. A map uses 44,032 shared bytes plus separate working memory.

## Scope

Linux x86_64, four logical CPUs, one AVM v1.0.0 decoder at a time with four threads. FFmpeg 7.1.6 encoded FFV1 level 3 with four slices and four threads. Both 384 × 256, 24 fps, 10-bit 4:2:0 clips had 16 pictures. Motion was 16,011 B and flat was 207 B. The 128 × 96 crop starts at (126,70) in zero-based pictures 9–15. Timing includes input verification, startup, transfer and receipt of the encoded file in memory. CPU time sums parent and child processes. Output comparison and log storage were excluded. Energy was not measured. These results cover two fixed inputs and do not establish performance on unseen clips or 8K footage.

CSV round, position and call are zero-based. Reuses excludes the first call. Zero in crop_diff and ffv1_diff means a match. Routes cost and TIP use crop-only. ZeroPass builds on first use and applies the map on later calls. The planning_ms field includes the preliminary scan for 209 and only the backward analysis for 210 and 211.
