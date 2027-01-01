# Stage 300 interim report — How long does reclaimed memory stay free?

January 1, 2027 · LUMEA Photon Engine

[日本語](LUMEA_Stage300_JA.md) · [English](LUMEA_Stage300_EN.md) · [Two clips / 二素材](LUMEA_Stage300.csv) · [Sessions / 100交代](LUMEA_Stage300_sessions.csv) · [Pages / ページ測定](LUMEA_Stage300_pages.csv)

**The controller met the 10 MiB workspace target at all 100 handoffs and at none of the 100 subsequent outputs.** We sampled private pages in four decoder work areas before release, immediately after release and after producing the next crop.

## Memory policy

The default path retains virtual addresses and resets selected ranges. At a source change the controller releases retired pages up to the shortfall if OS available memory falls below 128 MiB or a requested workspace target is exceeded. No host shortage occurred. We set a 10 MiB target at switches 21–45 and 66–90. Each page is 4 KiB. Across two passes of the automatic budget condition, median usage went from 14,116 KiB to 10,240 KiB and back to 14,116 KiB. Of 96,848 page releases, 96,620 became private again by output. Counts include repeated releases. These figures cover four areas and cannot establish sustained process-wide or system-wide savings.

## Two clips, seven methods

| Method | Elapsed ms | CPU ms |
|---|---:|---:|
| 272 | 115.576 | 110.931 |
| 297 | 68.431 | 69.681 |
| 298 | 68.827 | 70.491 |
| 299 | 67.630 | 69.413 |
| 300 | 70.370 | 71.788 |
| AVM | 1518.920 | 1587.185 |
| Resident | 249.145 | 254.859 |

Linux x86_64, AVM 1.0.0, one decoder configured for four threads, FFV1. We cropped frames 10–16 at (126,70), size 128×96, from two 384×256 clips with motion and uniform content. Each method occupied every position once over seven rounds. Values are medians. AVM starts per request. Resident processes four requests sequentially per clip. The numbered versions merge four simultaneous identical requests and share one result. Startup and sharing contribute to elapsed time. Stage 299 had the lowest median here. These are pipeline timings, not standalone decoder rates.

## 100 switches, eight conditions

| Method | Elapsed ms | CPU ms |
|---|---:|---:|
| 297 | 480.671 | 460.209 |
| 298 | 411.208 | 412.814 |
| 298-budget | 451.605 | 463.131 |
| 299 | 434.622 | 439.439 |
| 299-budget | 413.692 | 424.570 |
| 300 | 410.746 | 416.232 |
| 300-255-budget | 489.898 | 502.431 |
| 300-budget | 490.681 | 505.147 |

Five inputs repeated in order. Each session produced 101 first-frame crops of 80×60 pixels, shifting right by two pixels every five steps. Medians cover two passes in opposite orders. The budget suffix indicates the two target windows. The 255 suffix fixes the reread policy to Stage 255. The pages CSV covers only Stage 300 budget windows. Group the two policies separately. Elapsed time includes startup, sharing, monitoring and shutdown, excluding subsequent verification. CPU time sums parent and completed child times. Order and round indices start at zero. Concurrent tests and limited repetition make small differences uncertain.

## Verification and limits

All 49 two-clip runs and 1,616 outputs across 16 sessions matched the stock AVM reference crops encoded as FFV1 in NUT byte for byte. Reference files were decoded for full pixel checks. Source additions and new secondary-candidate copies were zero. Primary storage and output still involve copies. A separate backward-seek test recorded zero rereads in automatic mode and 12 with Stage 255 fixed. The Stage 52 8K luma ALF check used H.266 independently. We did not test real-time 8K AV2 playback or measure energy. The CSVs support recalculation. This release excludes source code and video clips.
