# LUMEA Stage 208 — Cropping AV2 without an added index

January 1, 2027 · [日本語](LUMEA_Stage208_JA.md) · [72 runs](LUMEA_Stage208.csv) · [Home](README.md)

We extracted a crop from the last seven pictures of two unmodified AV2 streams with **0 extra bytes**. All 72 runs matched the reference crop byte for byte in raw YUV, the complete NUT file containing FFV1, and the pixels decoded from that file.

**The match applies to the crop.** With skipping enabled, 61,113 bytes outside the crop differed in the final motion picture. Disable skipping for full-frame output. With skipping disabled, all 32 full pictures matched.

## Where did the time go?

Medians of 12 runs per configuration, in milliseconds. Savings compare median total time with stock AVM. Negative savings indicate a slowdown.

| Clip | Method | Decode and crop | Total | CPU total | Time saved |
|---|---|---:|---:|---:|---:|
| motion | AVM | 135.99 | 212.42 | 217.76 | +0.00% |
| motion | crop-only | 102.75 | 194.74 | 196.87 | +8.32% |
| motion | 208 | 103.17 | 193.01 | 194.89 | +9.14% |
| flat | AVM | 102.57 | 186.93 | 184.49 | +0.00% |
| flat | crop-only | 74.57 | 156.80 | 157.61 | +16.12% |
| flat | 208 | 86.40 | 191.71 | 192.97 | -2.56% |

- **AVM** writes all 16 pictures (4,718,592 B) before Python crops the output.
- **crop-only** reconstructs every picture and writes only the requested rows (258,048 B) directly from the output buffers.
- **208** also skips selected work far outside the crop in the last picture. It skipped 14 inter predictions and six inverse transforms on motion and none on flat.

Stage 208 beat stock AVM in 7 of 12 motion rounds. Restricting output alone saved 8.32%. Stage 208 took 0.42 ms longer than crop-only for decode and crop. On flat, Stage 208 won six rounds but had a higher median total time. The tests do not establish a consistent speed benefit from skipping work.

## Method and limits

The motion clip (16,011 B) and mostly uniform flat clip (207 B) each contain 16 pictures at 384 × 256, 10-bit 4:2:0, 24 fps. We selected a 128 × 96 region at (126, 70) in display indices 9–15, counting from zero. The experiment accepts only these two inputs. No external index, UUID insertion or offline index build was needed. Runtime syntax parsing and reference management remain. All pictures had temporal ID 0 and refreshed references. No entire picture was skipped.

Linux x86_64, four logical CPUs, one AVM v1.0.0 decoder with four threads. Both experimental variants modify that same version. FFmpeg 7.1.6 encoded FFV1 level 3 with four slices and four threads. After warm-up, each clip ran in all six method orders twice. Decode and crop includes input verification, process startup and output transfer. Total time ends when the NUT file reaches memory. CPU time includes parent and child processes. Verification and tracing ran outside the timed path. Energy was not measured.

CSV round and order are zero-based. The ms suffix denotes milliseconds. Zero in either diff column indicates a match. The nut_sha256 column identifies the complete output file.
