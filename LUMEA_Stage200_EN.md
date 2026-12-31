# LUMEA Stage 200 | ZeroPass and contiguous ranges

31 December 2026

Stage 200 grouped adjacent runs when reading edited luma for FFV1. Its median elapsed time was close to Stage 199. Stage 198 had the lowest median and remains the default.

|Stage|Wall ms|Min ms|Max ms|CPU ms|Edit/export ms|Wall reduction %|Faster rounds vs control|
|---|---|---|---|---|---|---|---|
|FFmpeg VVC|9265.069|8403.404|9513.907|26629.827|137.831|0.000|—|
|197|8951.644|8220.127|9383.806|27141.745|136.356|3.383|4|
|198|8292.509|8103.160|8975.892|26637.677|128.907|10.497|5|
|199|8774.560|8383.670|9683.818|26869.909|129.325|5.294|1|
|200|8781.925|8037.366|11690.794|26985.846|150.937|5.215|3|

## Method

Linux x86_64 with four logical CPUs available to the application. One H.266 decoder used four threads. Four compression workers and auxiliary threads shared those CPUs. The control used the stock FFmpeg 7.1.6 VVC decoder in a common pipeline. These results do not compare entire FFmpeg command lines. LUMEA retained the Stage 52 luma ALF.

Each run processed the same twelve 7680×4320 10-bit 4:2:0 frames. Timing included display-buffer verification, a moving 64×32 luma inversion and FFV1 output. Of 192 bands, 14 were re-encoded and 178 reused compressed data. All decoded samples matched. Both original and edited FFV1 sequences matched their respective references byte for byte. Final output decoding, verification and logging were outside the timed region.

Stage 197 starts processing completed bands early. Stage 198 skips unnecessary inverse-transform work. Stage 199 shares the edited window. Stage 200 groups contiguous ranges. After two calibration runs, all five methods ran once per round for five rounds. Each occupied every position once. No other benchmark tasks ran concurrently. External host activity was uncontrolled.

## Interpretation

Wall, CPU and edit/export times are medians. Reduction is 100 × (1 − median wall time / control median wall time). Wins compare wall times within a round. Stage 200 beat the control in three rounds, Stage 198 in all five. The control had the lowest median CPU time. One sample and five rounds do not establish general performance, real-time playback or energy savings. No measured joules were available.

[All 25 timed runs](LUMEA_Stage200.csv)
