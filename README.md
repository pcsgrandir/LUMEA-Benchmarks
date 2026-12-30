# LUMEA | Multimedia Engine Research

**Experimental Video Decoding, Playback and Memory Optimization**

映像復号・再生・メモリー最適化の実験研究プロジェクト

---

## Latest Research | 最新の研究成果

### Stage 132 — Adaptive Prefetching and Playback Indexing

December 30, 2026

- [English Technical Report](LUMEA_Stage132_EN.md)
- [日本語技術報告書](LUMEA_Stage132_JA.md)
- [Benchmark Data / 全測定データ](LUMEA_Stage132.csv)

### Experimental Results | 実験結果

| Measurement / 測定項目 | Result / 結果 |
|---|---:|
| Decoder instances / 復号器 | 1 |
| Decoder threads / 復号スレッド | 4 |
| Benchmark runs / 試行回数 | 16 |
| Verified frames / 照合枚数 | 6,144 |
| Pixel mismatches / 画素不一致 | 0 |

### Stage 132 Performance Comparison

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
- Adaptive prefetching / 自動先読み制御
- Memory reuse / メモリー再利用
- Reference-based frame sharing / 画像の住所共有
- Multi-layer frame processing / 多層フレーム処理
- CPU and GPU workload distribution / CPU・GPU負荷分散
- Playback latency reduction / 再生待ち時間の削減
- Pixel-exact verification / 全画素完全一致の検証
- Encoder-decoder cooperation / 圧縮・復号の連携

## Research Principles | 研究方針

- Preserve decoded image quality.
- Measure processing and waiting time separately.
- Account for memory usage and data movement.
- Publish both successful and unsuccessful experiments.

画質を維持しながら処理時間と待機時間を分離し、
メモリー使用量やデータ転送費用も含めて評価します。

高速化に成功した実験と、期待した効果が得られなかった
実験の両方を公開します。

## Publication Policy | 公開方針

This repository publishes selected experimental results,
benchmark data and technical reports.

Implementation source code and private development
materials are maintained separately.

本リポジトリでは、選定した実験結果、測定データ、
技術報告書を公開しています。

実装ソースコードおよび非公開の開発資料は
別途管理しています。

---

## Previous Research | 過去の研究成果

[PE7 Benchmark Data / 全30試行](PE7-trials.csv)

The following AV2 playback tests were conducted under
different conditions and cannot be directly compared
with Stage 132.

以下のAV2再生試験は第132段階と測定条件が異なるため、
直接の速度比較はできません。

---

# LUMEA PE7 | AV2 playback test

Windows • 30 trials • 96 frames per trial • target 30 fps

All trials reached the end. None reached 30 fps. The 25%, 50% and 75% settings describe GPU row packing only. Each fixed split was verified for all 96 frames in each of six trials. Auto used GPU operations inside AVM but packed zero frames on the GPU. The test uses repeated keyframes and a silent PCM clock. Display rate is estimated from counters. No physical display or speaker timing was measured.

[All trials / 全30試行](PE7-trials.csv)

## 測定条件と結果

フルHD・4Kは8枚、8Kは2枚の独立画像を繰り返し、各96枚（30fps換算3.2秒）を処理した。各方式を正順・逆順で1回ずつ実行。表示落ちと復号落ちを96から引いた推定表示枚数を、初回映像動作の観測から終了までの時間で割った。起動込みfpsは同じ枚数を読み込み開始からの総時間で割った。同期差は無音音声と映像の内部時計の差。機種詳細は匿名化のため省略した。

各行は1巡目 / 2巡目。落ちと同期差は2回中の最大値。固定比率は画素詰め替えの行数に対する指定値。全試行の復号落ちは0枚。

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

## 読み取り方

CPU単独より最大コマ落ちまたは最大同期差が増えた方式を除外し、2回のうち低い推定fpsで比較。最速の98％以上の候補ではコマ落ちと同期差を優先する。起動時間は主要な選択基準に入らない。

4Kの25％併用は再生開始後の推定fpsが両回ともCPUを上回ったが、初回動作まで約7.1〜7.2秒かかり、総時間は両回ともCPUより長かった。8Kの50％併用は低い方のfpsと最大コマ落ち・同期差でCPUを上回る結果だったが、総時間は両回とも長かった。各条件2回の短時間試験であり、一般動画や長時間の性能への一般化はできない。
