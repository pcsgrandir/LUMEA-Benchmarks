# LUMEA Stage 132 — Playback index benchmark

30 December 2026 · [日本語版](LUMEA_Stage132_JA.md) · [All 16 runs](LUMEA_Stage132.csv)

We recorded frame locations while encoding a lossless video and used the index to estimate upcoming input demand. On this short clip, enabling the index did not reduce median end-to-end time.

## Results

Times are in milliseconds. The first transfer and total columns show independent medians across four runs. Each total includes startup and processing of 384 frames.

| Stage | Index | First transfer | Total | Total range | Mismatches |
|---|---|---:|---:|---:|---:|
| 129 | Off | 213.914 | 3777.358 | 3366.526–7552.824 | 0 |
| 131 | Off | 212.776 | 4003.897 | 3172.671–4938.892 | 0 |
| 132 | Off | 239.138 | 3709.291 | 3351.010–4308.272 | 0 |
| 132 | On | 318.487 | 4008.790 | 2413.951–5372.880 | 0 |

Stage 132 with the index disabled had a 1.8% lower median total than Stage 129 and finished faster in two of four rounds. Run-to-run variation was substantial. These results do not establish a consistent speedup.

## Method and limits

- Linux x86_64, four logical CPUs, Mesa llvmpipe software rendering. One FFmpeg decoder requested four threads. Input and presentation used additional helper threads.
- FFV1, 640 × 360 at 60 fps, 96 frames repeated four times. All frames were independently encoded.
- Stage 129 adjusted the decoded frame queue. Stage 131 switched from direct reads to prefetching on demand. Stage 132 built on Stage 129, keeping input helpers ready and checking downstream capacity.
- All runs used the same file. Compare the two Stage 132 rows to isolate index use. The index added 3,107 bytes. Index generation took 37.252 and 47.658 ms in two encoding runs.
- Execution order varied across rounds. All 6,144 rendered frames matched the reference byte for byte. The test ran without real-time pacing. It does not establish Windows display timing, physical GPU load or real-time 8K playback performance.
- A separate Stage 52 luma ALF check matched the reference YUV byte for byte on 12 test frames at 8K. Those frames are excluded from the timing table.

In the CSV, run and order are zero-based. An index_enabled value of 1 means the index was used. Input and output waits may overlap and should not be added together.
