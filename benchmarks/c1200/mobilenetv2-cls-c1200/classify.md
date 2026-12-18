# MobileNetV2 · `mobilenetv2-cls-c1200`

Image classification · NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `mobilenetv2-cls`

## Test environment

| Item | Value |
|---|---|
| Board | Aura · NX-5 (C1200) |
| System | BST OS `V2.1.1_20261210-224245_391612`, kernel `6.1.64-rt17` |
| Runtime | libbsnnrt `0.13.0`, bstnpu `0.2.3`, firmware `master-v8.0.0`, auto engine |
| Tool | `tools/bench/bsnn_bench` (native C++17 build) |
| Method | Random input, batch 1. One untimed warm-up. Each of three rounds averages N synchronous `bsnn_run` + `bsnn_wait` calls. Report the median of the round means. Exclude input copies, explicit memory synchronization, CPU preprocessing and postprocessing. |
| Round length | A separate probe selects 50, 20, 8 or 3 calls per round at thresholds of 15, 80 and 300 ms. |
| Stability | Separate back-to-back run for at least 5 seconds after timing. |
| Date | 2026-12-18 |

## Results

| Item | Value |
|---|---|
| Timing status | Completed |
| Latency (median) | **3.684 ms** (rounds: 3.684, 3.686, 3.673 ms, 50 inferences per round) |
| Equivalent rate | **271.46 FPS** |
| Probe latency | 3.709 ms |
| NPU memory | 19.4 MiB (weights 5.6 MiB, internal 13.7 MiB, I/O 0.1 MiB) |
| Stability | 1349 inferences in 5.00 s, 0 failures |
| Model UID | `0x20d10bca` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `input` | 1x3x224x224 | INT8 | DEFAULT | WHD |
| outputs | 1 tensor | | | |

## Package

Directory `model/c1200/mobilenetv2-cls-c1200/`, compiled from [`conversion/configs/c1200/mobilenetv2-cls-c1200/classify.yaml`](../../../conversion/configs/c1200/mobilenetv2-cls-c1200/classify.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `mobilenetv2-cls.ModelGraph.bin` | 768 | `63e8d9844f1f0b4d3d1ec1badf7846f17d1cca93f5e548f828ce70eb5a758f3b` |
| `mobilenetv2-cls.ModelGraph.bin.txt` | 13,470 | `2e9b33f753a59b07b6475c98bb93ecf154a5f087128b39ca53aa91bc765a04bc` |
| `mobilenetv2-cls.meta` | 1,563 | `793b66560ff92a3cc4e3641f9542027954e565180c705e98a234893f816a562d` |
| `mobilenetv2-cls.sdag.bin` | 51,200 | `c531cdb3eca32f7702bf4771eb655209bd6b70b50789f789fb843919f79d66d6` |
| `weights.bin` | 5,864,192 | `56178eb1147336ea0aaae73b658ec7e8e9734a7d5066422448d8ea5d19758c2e` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip c1200 mobilenetv2-cls
sh tools/benchmark.sh mobilenetv2-cls --chip c1200
```
