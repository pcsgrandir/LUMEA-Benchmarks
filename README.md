# LUMEA | Multimedia Engine Research

**Experimental Video Decoding, Encoding, Playback and Memory Optimization**

映像復号・圧縮・再生・メモリー最適化の実験研究プロジェクト

Independent multimedia engine research focusing on processing
speed, memory efficiency, energy efficiency and pixel-exact output.

処理速度・メモリー効率・エネルギー効率・全画素完全一致を
追求する独立した映像処理エンジンの研究プロジェクトです。

---

## Latest Research | 最新の研究成果

### Stage 300 — LUMEA Photon Engine | 素材交代時のメモリー制御

January 1, 2027 · AV2 crops · 4 clients · FFV1

[日本語](LUMEA_Stage300_JA.md) · [English](LUMEA_Stage300_EN.md) · [Two clips / 二素材](LUMEA_Stage300.csv) · [Sessions / 100交代](LUMEA_Stage300_sessions.csv) · [Pages / ページ測定](LUMEA_Stage300_pages.csv)

**The 10 MiB target held at 100 of 100 handoffs and at 0 of 100 subsequent outputs.** Stage 300 switches between retaining and releasing decoder workspace pages. All tested crops and FFV1 outputs matched the reference. The target applies to four work areas only.

**素材交代でページを返した直後は100回すべてで10 MiBの目安を達成し、次の出力後は0回でした。** 第300段階は復号器の4作業領域で保持と解放を自動選択します。試験した切り抜き画素とFFV1出力はすべて基準と一致しました。

---

## Earlier results | 過去の研究成果

### Stage 211 — AV2 ZeroPass | 住所を作るか、切り抜くだけにするか

January 1, 2027 · Two AV2 clips · 216 first-use runs + 276 session calls

[日本語](LUMEA_Stage211_JA.md) · [English](LUMEA_Stage211_EN.md) · [First use / 初回](LUMEA_Stage211.csv) · [Sessions / 連続使用](LUMEA_Stage211_sessions.csv)

All 492 crops and FFV1 files matched the reference with no added AV2 bytes. Stage 211 chose crop-only in every first-use trial with one expected reuse. Stage 208 had the lowest median elapsed time on both clips in this comparison.

AV2への追加は0 B。全492回で切り抜き画素とFFV1ファイルが一致しました。再利用を1回と見込んだ第211段階は、初回試験の全巡で切り抜き専用を選択。今回の2試料では第208段階の通し時間の中央値が最短でした。

---

## Prior AV2 benchmark | 前回のAV2試験

### Stage 208 — AV2 ZeroPass | 住所録を追加せずに切り抜く

January 1, 2027 · AV2 → 128 × 96 crop → FFV1

[日本語](LUMEA_Stage208_JA.md) · [English](LUMEA_Stage208_EN.md) · [72 runs / 全測定](LUMEA_Stage208.csv)

The two original AV2 streams needed **0 extra bytes**. All 72 runs matched the reference crops and FFV1 files. Median end-to-end time fell 9.14% on the motion clip and rose 2.56% on the mostly uniform clip. Limiting output alone accounted for most of the gain. **Only the crop is valid when skipping work.**

元のAV2に住所録を追加せず、全72走で切り抜き画素とFFV1ファイルが一致しました。通し時間の中央値は動きありで9.14%短縮、同色主体で2.56%増加しました。動きありの短縮の大半は出力範囲を絞るだけでも得られました。**処理を省いた場合、切り抜き範囲外に差が出ます。**

---

## Temporal ZeroPass | 時間軸の研究

### Stages 201–205 — Temporal ZeroPass | 時間軸ZeroPass

December 31, 2026 · H.265 / HEVC → crop and edit → FFV1

[日本語](LUMEA_Stage201_205_JA.md) · [English](LUMEA_Stage201_205_EN.md) · [340 runs / 全測定](LUMEA_Stage201_205.csv) · [Medians / 中央値](LUMEA_Stage201_205_summary.csv)

Can an editor retrieve seven crops without reconstructing every preceding picture in full?
Across 340 runs on one 49-frame clip, every tested crop and FFV1 output matched the reference.

49枚の映像から末尾7枚の一部分を編集するために、どこまで復元が必要かを調べました。
同じ試料で実施した340走すべてで、対象画素とFFV1出力が基準に一致しました。

| Stage 205 comparison / 第205段階で再測定 | Reverse tracing / 逆算 | First output / 初回出力 |
|---|---:|---:|
| FFmpeg + crop cache / 純正・切り抜き保存 | — | **163.90 ms** |
| Stage 204 adaptive / 自動 | 67.04 ms | 275.11 ms |
| Stage 205 address map / 住所録固定 | **18.47 ms** | 243.96 ms |

Building the map during motion extraction cut tracing time by **72.45%** against Stage 204 adaptive.
FFmpeg with crop caching delivered the first output fastest. Medians of 10 runs per method.

動きの取得と同時に住所録を作り、第204自動方式に比べて逆算時間を**72.45％短縮**しました。
初回出力は純正FFmpegで切り抜きを保存する方式が最速でした。各方式10走の中央値です。

---

## 8K Research Milestone | 8K研究の節目

### Stage 200 — LUMEA ZeroPass

**200th Research Milestone | 第200段階記念**

December 31, 2026

**8K H.266 (VVC) Decoding and FFV1 Lossless Encoding**

8K映像の復号・可逆圧縮・メモリー共有の統合実験

- [English Technical Report](LUMEA_Stage200_EN.md)
- [日本語技術報告書](LUMEA_Stage200_JA.md)
- [Benchmark Data / 全25走の測定データ](LUMEA_Stage200.csv)

#### Experimental Results | 実験結果

| Measurement / 測定項目 | Result / 結果 |
|---|---:|
| Resolution / 解像度 | 7680 × 4320 |
| Input codec / 入力形式 | H.266 (VVC) |
| Output codec / 出力形式 | FFV1 Lossless |
| Decoder instances / 復号器 | 1 |
| Decoder threads / 復号スレッド | 4 |
| Benchmark runs / 試行回数 | 25 |
| Stage 198 time reduction / 処理時間短縮 | 10.50% |
| Stage 200 time reduction / 処理時間短縮 | 5.21% |
| Pixel mismatches / 画素不一致 | 0 |
| FFV1 byte mismatches / 圧縮データ不一致 | 0 |

#### Research Focus | 研究内容

- Reference-based memory sharing / 住所方式によるメモリー共有
- Direct processing of uniform regions / 同色区画の直接処理
- Selective reconstruction / 必要な部分だけの復元
- Redundant computation reduction / 重複計算の削減
- Decoder-encoder cooperation / 復号器と圧縮器の連携
- Memory traffic reduction / メモリー転送量の削減
- Pixel-exact lossless processing / 全画素完全一致の可逆処理

#### Performance Evaluation | 性能評価

Processing time reductions are based on median elapsed
times against the FFmpeg VVC decoder baseline within
the same experimental pipeline.

Stage 198 achieved the fastest median processing time
in this comparison. Stage 200 explores alternative
memory-sharing and direct-processing techniques.

All tested configurations preserved pixel-exact
output and identical FFV1 compressed data.

処理時間の短縮率は、共通の実験工程において
FFmpegのVVC復号器を使用した基準方式との
処理時間の中央値から算出しています。

今回の比較では第198段階が最速となりました。
第200段階ではメモリー共有と直接処理の
新たな可能性を検証しました。

全比較方式で全画素・圧縮データの完全一致を確認しました。

#### Verification Policy | 検証方針

Performance improvements must preserve output accuracy.
CPU time and elapsed time are evaluated separately.
Energy savings require independent power measurements.

These results are specific to the tested samples and
experimental environment. They do not establish universal
performance improvements or real-time 8K playback capability.

高速化と同時に出力の正確性を維持します。
CPU使用時間と経過時間は分けて評価します。
消費電力量の削減については実測による検証を必要とします。

今回の結果は使用した試料および実験環境に限定されます。
あらゆる映像での性能向上や8Kリアルタイム再生能力を
保証するものではありません。

---

## LUMEA Engine Architecture | エンジン構成

The following experimental components are under development.

以下の研究用エンジンおよび制御機構を開発しています。

| Component | Research Objective / 研究目的 |
|---|---|
| LUMEA Origin Engine | Frame ownership and memory sharing / 原画・住所管理 |
| LUMEA Maxwell Engine | Workload prediction and scheduling / 仕事量予測・配属制御 |
| LUMEA Joule Engine | Processing cost and energy evaluation / 処理費用・電力効率評価 |
| LUMEA ZeroPass | Direct data access and selective reconstruction / 直接参照・部分復元 |

Development focuses on reducing unnecessary computation,
data movement and waiting time while preserving output accuracy.

不要な計算・データ移動・待機時間を削減しながら、
出力の正確性を維持することを目指しています。

---

## Research Goals | 研究目標

| Objective | 研究目標 |
|---|---|
| High Performance | 高速処理 |
| Low Memory Usage | 省メモリー |
| Energy Efficiency | 省電力 |
| Pixel-Exact Output | 全画素完全一致 |

**Process only what is necessary. Reuse what already exists.**

必要な部分だけを処理し、すでに存在するものを再利用する。

---

## Research Archive | 過去の実験記録

### Stage 132 — Adaptive Prefetching and Playback Indexing

December 30, 2026

- [English Technical Report](LUMEA_Stage132_EN.md)
- [日本語技術報告書](LUMEA_Stage132_JA.md)
- [Benchmark Data / 全測定データ](LUMEA_Stage132.csv)

#### Experimental Results | 実験結果

| Measurement / 測定項目 | Result / 結果 |
|---|---:|
| Decoder instances / 復号器 | 1 |
| Decoder threads / 復号スレッド | 4 |
| Benchmark runs / 試行回数 | 16 |
| Verified frames / 照合枚数 | 6,144 |
| Pixel mismatches / 画素不一致 | 0 |

#### Stage 132 Performance Comparison

Median processing time across four runs per configuration.

| Stage | Playback Index | First Transfer | Total Time |
|---|---|---:|---:|
| 129 | OFF | 213.914 ms | 3777.358 ms |
| 131 | OFF | 212.776 ms | 4003.897 ms |
| 132 | OFF | 239.138 ms | 3709.291 ms |
| 132 | ON | 318.487 ms | 4008.790 ms |

The playback index did not demonstrate a consistent
performance improvement in this experiment.

今回の試験では、再生用位置表による安定した
処理時間の短縮は確認できませんでした。

Test environment: Linux x86_64, FFV1, 640×360,
60 fps source, 384 frames per run, software rendering.
Input and presentation helpers were used separately.

These results do not establish real-time 8K playback
performance or physical GPU performance.

本測定は8Kリアルタイム再生性能や
実機GPU性能を示すものではありません。

---

## Research Areas | 研究領域

- Video decoding optimization / 映像復号の高速化
- Lossless encoding optimization / 可逆圧縮の高速化
- Adaptive prefetching / 自動先読み制御
- Memory reuse / メモリー再利用
- Reference-based frame sharing / 画像の住所共有
- Multi-layer frame processing / 多層フレーム処理
- CPU and GPU workload distribution / CPU・GPU負荷分散
- Playback latency reduction / 再生待ち時間の削減
- Pixel-exact verification / 全画素完全一致の検証
- Encoder-decoder cooperation / 圧縮・復号の連携
- Adaptive scheduling / 適応型配属制御
- Energy-aware processing / 電力効率を考慮した処理
- Zero-copy data access / ゼロコピーによるデータ参照
- Selective reconstruction / 選択的復元
- Memory bandwidth optimization / メモリー帯域の最適化

---

## Research Principles | 研究方針

- Preserve decoded image quality.
- Maintain pixel-exact output.
- Verify compressed data consistency where applicable.
- Measure processing and waiting time separately.
- Account for memory usage and data movement.
- Evaluate CPU time and elapsed time independently.
- Distinguish measured energy from estimated energy.
- Publish both successful and unsuccessful experiments.

画質と全画素完全一致を維持しながら、
処理時間と待機時間を分離し、
メモリー使用量やデータ転送費用も含めて評価します。

CPU使用時間と経過時間を個別に測定し、
消費電力量の実測値と推定値を明確に区別します。

高速化に成功した実験と、期待した効果が得られなかった
実験の両方を公開します。

---

## Publication Policy | 公開方針

This repository publishes selected experimental results,
benchmark data and technical reports.

Implementation source code and private development
materials are maintained separately.

Benchmark results are provided for research purposes.
Performance may vary depending on hardware, software,
input material and operating conditions.

本リポジトリでは、選定した実験結果、測定データ、
技術報告書を公開しています。

実装ソースコードおよび非公開の開発資料は
別途管理しています。

測定結果は研究目的で公開しています。
ハードウェア・ソフトウェア・入力映像・動作環境により
性能は変化します。

---

## Contact | 研究に関するお問い合わせ

**Email / 研究窓口**　[pcs.grandir@proton.me](mailto:pcs.grandir@proton.me)  
**Languages / 対応言語**　English / 日本語

We welcome technical questions, independent verification of our results,
feedback on the benchmarks and proposals for research collaboration.

技術的なご質問、第三者による検証結果のご報告、
ベンチマークに関するご意見、共同研究のご提案を歓迎します。

Implementation source code and private research materials are not publicly distributed.

実装ソースコードおよび非公開の研究資料は一般公開していません。

---

## Previous Research | 過去の研究成果

### LUMEA PE7 | AV2 Playback Test

[PE7 Benchmark Data / 全30試行](PE7-trials.csv)

The following AV2 playback tests were conducted under
different conditions and cannot be directly compared
with Stage 132 or Stage 200.

以下のAV2再生試験は第132段階および第200段階と
測定条件が異なるため、直接の速度比較はできません。

---

Windows • 30 trials • 96 frames per trial • target 30 fps

All trials reached the end. None reached 30 fps.
The 25%, 50% and 75% settings describe GPU row packing only.
Each fixed split was verified for all 96 frames in each of six trials.
Auto used GPU operations inside AVM but packed zero frames on the GPU.
The test uses repeated keyframes and a silent PCM clock.
Display rate is estimated from counters.
No physical display or speaker timing was measured.

[All trials / 全30試行](PE7-trials.csv)

#### 測定条件と結果

フルHD・4Kは8枚、8Kは2枚の独立画像を繰り返し、
各96枚（30fps換算3.2秒）を処理した。
各方式を正順・逆順で1回ずつ実行。
表示落ちと復号落ちを96から引いた推定表示枚数を、
初回映像動作の観測から終了までの時間で割った。
起動込みfpsは同じ枚数を読み込み開始からの総時間で割った。
同期差は無音音声の内部時計と映像の内部時計の差。
機種詳細は匿名化のため省略した。

各行は1巡目 / 2巡目。
落ちと同期差は2回中の最大値。
固定比率は画素詰め替えの行数に対する指定値。
全試行の復号落ちは0枚。

|幅|方式|推定fps|起動込みfps|総時間（秒）|表示落ち（枚）|同期差（ms）|保存|
|---|---|---|---|---|---|---|---|
|1920|CPU|19.366 / 14.784|11.038 / 13.266|8.607 / 7.237|1|36.56|✓|
|1920|25%|14.001 / 12.829|11.760 / 11.380|8.078 / 8.260|2|67.01||
|1920|50%|13.714 / 13.390|11.716 / 11.835|8.108 / 8.027|1|75.94||
|1920|75%|13.249 / 13.377|11.741 / 11.620|8.177 / 8.175|1|33.08||
|1920|Auto|15.792 / 17.342|13.590 / 14.204|7.064 / 6.688|1|79.59||
|3840|CPU|3.325 / 3.407|3.129 / 3.202|22.688 / 22.488|25|130.7|✓|
|3840|25%|4.543 / 4.615|3.164 / 3.179|23.387 / 23.276|22|136.61||
|3840|50%|3.285 / 4.417|3.056 / 3.059|23.235 / 23.867|25|140.83||
|3840|75%|3.227 / 4.232|3.017 / 2.897|23.536 / 23.822|27|183.71||
|3840|Auto|3.404 / 3.547|3.178 / 3.296|22.658 / 22.149|24|153.75||
|7680|CPU|0.439 / 0.348|0.389 / 0.308|84.768 / 87.663|69|371.96||
|7680|25%|0.397 / 0.341|0.349 / 0.300|88.760 / 89.937|69|311.11||
|7680|50%|0.378 / 0.375|0.333 / 0.329|90.145 / 91.277|66|331.27|✓|
|7680|75%|0.334 / 0.384|0.294 / 0.339|91.751 / 91.331|69|380.53||
|7680|Auto|0.367 / 0.442|0.348 / 0.389|86.126 / 84.755|66|366.08||

#### 読み取り方

CPU単独より最大コマ落ちまたは最大同期差が増えた方式を除外し、
2回のうち低い推定fpsで比較。
最速の98％以上の候補ではコマ落ちと同期差を優先する。
起動時間は主要な選択基準に入らない。

4Kの25％併用は再生開始後の推定fpsが両回ともCPUを上回ったが、
初回動作まで約7.1〜7.2秒かかり、総時間は両回ともCPUより長かった。
8Kの50％併用は低い方のfpsと最大コマ落ち・同期差でCPUを上回る結果だったが、
総時間は両回とも長かった。
各条件2回の短時間試験であり、一般動画や長時間の性能への一般化はできない。

---

**LUMEA | Independent Multimedia Engine Research**

Research in progress since 2026.

Last updated: January 1, 2027
