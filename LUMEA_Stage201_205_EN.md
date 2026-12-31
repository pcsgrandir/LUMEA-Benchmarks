# LUMEA Stages 201–205 | Temporal ZeroPass for a seven-frame edit

December 31, 2026 · Year-end research report

[日本語](LUMEA_Stage201_205_JA.md) · [English](LUMEA_Stage201_205_EN.md) · [340 runs / 全測定](LUMEA_Stage201_205.csv) · [Medians / 中央値](LUMEA_Stage201_205_summary.csv)

**How much time does it take to find the pixels an edit needs?** We cropped the same region from the last seven pictures of a 49-frame HEVC clip. In Stage 205 we recorded reference regions while extracting motion information, so the reverse pass could look up those regions directly.

In the Stage 205 comparison, the fixed address map reduced median tracing time from 67.04 ms to 18.47 ms **(72.45%)** relative to Stage 204 adaptive. Building the edit cache took 23.09% less time overall. The fixed map delivered the first edited output in 243.96 ms. The fastest method, unmodified FFmpeg with crop caching, took 163.90 ms.

## What changed over five stages

| Experiment | Findings |
|---|---|
| 201 · Reuse | We decoded all 49 pictures once and stored uniform values and offsets to decoded data. Reusing the map took 75.72 ms per request versus 212.99 ms for sequential decoding. A separate 515.70 ms build paid back in about four requests for the same region. |
| 202 · Reverse tracing | We traced prediction references backwards from the requested pictures. Protecting entire pictures once coverage reached 75% reduced build time from 259.94 to 157.72 ms versus continuing detailed tracing in series 202b. |
| 203 · Adaptive threshold | Maxwell predicted coverage growth. Joule compared tracing and reconstruction costs. Fixed and adaptive thresholds took 182.69 and 182.66 ms respectively. Each won four rounds. |
| 204 · Selective reference protection | Even when reconstructing an entire picture, we could protect only the required regions in its references. The adaptive method reconstructed 8.72% fewer luma samples than Stage 203, but tracing rose from 38.07 to 66.18 ms. |
| 205 · Build the address map during motion extraction | We merged 1,421,095 candidate region entries into 440,786, a 68.98% reduction. Keeping both full-picture sets and per-block rectangles increased temporary storage from 1,140,370 to 1,310,053 bytes. |

Each row compares methods measured in the same series. Changes across separate series should not be compounded into a single speedup.

## All ten methods in the Stage 205 comparison

Medians in milliseconds, ten runs per method. Build CPU includes the parent process and completed child processes.

| Method | Build | Build CPU | Trace | Request | First output |
|---|---:|---:|---:|---:|---:|
| 203 | 158.84 | 253.72 | 41.24 | 77.31 | 235.75 |
| 204auto | 184.90 | 281.94 | 67.04 | 88.87 | 275.11 |
| 204local | 215.86 | 319.33 | 84.75 | 80.05 | 297.41 |
| 205book | 142.20 | 239.25 | 18.47 | 84.89 | 243.96 |
| 205joule | 161.49 | 270.45 | 19.26 | 84.46 | 251.34 |
| direct | — | — | — | 239.47 | 239.47 |
| layer | 168.51 | 267.96 | 46.90 | 88.73 | 263.58 |
| reverse | 239.31 | 332.28 | 116.34 | 89.30 | 354.68 |
| stockDirect | — | — | — | 183.79 | 183.79 |
| stockROI | 73.85 | 125.22 | — | 95.27 | 163.90 |

Build covers decoding and writing the edit cache, including motion extraction and tracing where used. Request covers retrieval, editing and FFV1 output, including decoding for on-demand methods. First output is the median of paired build and request times. The column medians need not add up. Verification ran outside the timed sections.

- **Baselines.** stockDirect and stockROI use unmodified FFmpeg built with the same options as the selective decoder. They decode on demand or cache the crop. direct and systemROI are their system FFmpeg equivalents.
- **Tracing.** reverse is detailed Stage 202 tracing, layer uses the fixed 75% threshold, and 203 adapts the threshold. 204local protects only required reference regions. 204auto chooses between partial and full coverage. 205book always builds the map. 205joule can fall back to Stage 203 using up to three preceding paired rounds of Stage 203 and 205book.
- **Break-even.** Against stockDirect, 205book took about two requests to pay back its setup cost, rounding up 142.20 ÷ (183.79 − 84.89). Per-round estimates ranged from one to four requests for the same crop, including the first. Joule chose the map in all ten official runs. A separate test exercised fallback. The adaptive timings exclude the cost of collecting the comparison runs.

## Test and verification

Linux x86_64, FFmpeg 7.1.6, one decoder configured for four threads. The synthetic 768×432, 24 fps, 10-bit YUV 4:2:0 clip contained one I, 12 P and 36 B pictures. We cropped 256×128 pixels at (256,128) from display indices 42–48, inverted luma in a 64×32 rectangle within each crop, and encoded FFV1 version 3 with four slices.

Starting in Stage 202, selective decoding used a syntax pass to obtain prediction dependencies and a second pass to reconstruct required blocks. We expanded reference areas by 12 pixels on each side for interpolation and boundary processing and rounded outward to an 8×8 grid. Syntax parsing, filtering and full-frame work buffers remain.

**All 340 runs matched the reference** for the requested YUV samples before and after editing, the complete NUT output containing FFV1, and the decoded edit. Pixels outside the requested area in partially reconstructed pictures were out of scope. Stage 205 also checked 705 full-picture reconstructions across runs, with no differences.

These results cover one synthetic clip. The Stage 200 8K VVC test used a different workload. General video performance, real-time 8K playback and energy savings remain unverified. The implementation uses FFmpeg. This release includes reports and measurements only.

## Reading the CSV files

Series 201 has 8 runs, 202a has 36, 202b has 32, 203 has 64, and 204 and 205 have 100 each. Round and order are zero-based. Stage 201 alternated the two orders. Stage 202 rotated starting positions. Stages 203–205 balanced positions and ordered pairs of consecutive methods within rounds. The summary groups medians by series and method.

The motion, trace, decode_out and save fields record motion extraction, reverse tracing, decoded output and cache writing within build. map_bytes is the edit cache size. Zero mismatch flags indicate a match. Blank fields denote unavailable separate measurements. The one-time Stage 201 build was measured once and is reported above rather than repeated on each row. The separate Stage 201 8K tests are excluded.
