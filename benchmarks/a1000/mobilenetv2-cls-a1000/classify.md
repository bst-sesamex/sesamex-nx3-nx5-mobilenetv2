# MobileNetV2 · `mobilenetv2-cls-a1000`

Image classification · NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `mobilenetv2-cls`

## Test environment

| Item | Value |
|---|---|
| Board | Kalos · NX-3 (A1000) |
| System | BST OS `2.1.0_20261117-001338_371859`, kernel `5.10.59+2.0.0-rt52` |
| Runtime | libbsnnrt `0.13.0`, bstnpu `0.1.5`, firmware `master-v8.0.0`, auto engine |
| Tool | `tools/bench/bsnn_bench` (native C++17 build) |
| Method | Random input, batch 1. One untimed warm-up. Each of three rounds averages N synchronous `bsnn_run` + `bsnn_wait` calls. Report the median of the round means. Exclude input copies, explicit memory synchronization, CPU preprocessing and postprocessing. |
| Round length | A separate probe selects 50, 20, 8 or 3 calls per round at thresholds of 15, 80 and 300 ms. |
| Stability | Separate back-to-back run for at least 5 seconds after timing. |
| Date | 2026-12-18 |

## Results

| Item | Value |
|---|---|
| Timing status | Completed |
| Latency (median) | **5.801 ms** (rounds: 5.801, 5.805, 5.797 ms, 50 inferences per round) |
| Equivalent rate | **172.39 FPS** |
| Probe latency | 5.802 ms |
| NPU memory | 18.2 MiB (weights 5.6 MiB, internal 12.5 MiB, I/O 0.1 MiB) |
| Stability | 856 inferences in 5.00 s, 0 failures |
| Model UID | `0x7668e86a` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `input` | 1x3x224x224 | INT8 | DEFAULT | WHD |
| outputs | 1 tensor | | | |

## Package

Directory `model/a1000/mobilenetv2-cls-a1000/`, compiled from [`conversion/configs/a1000/mobilenetv2-cls-a1000/classify.yaml`](../../../conversion/configs/a1000/mobilenetv2-cls-a1000/classify.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `mobilenetv2-cls.ModelGraph.bin` | 768 | `63e8d9844f1f0b4d3d1ec1badf7846f17d1cca93f5e548f828ce70eb5a758f3b` |
| `mobilenetv2-cls.ModelGraph.bin.txt` | 13,470 | `2e9b33f753a59b07b6475c98bb93ecf154a5f087128b39ca53aa91bc765a04bc` |
| `mobilenetv2-cls.meta` | 1,566 | `ecd0be6268c2ae4f074494869d8568865f8b031737e30e7f8a22cee9c3612d19` |
| `mobilenetv2-cls.sdag.bin` | 51,200 | `6d2b2d02300bf66e457e0ee0cc3dfcf478bb5956f127b752160d744bc01351c4` |
| `weights.bin` | 5,857,280 | `3871c1dee6416ef9652bef4dda5fbd495e92e18272691ffdff5c948ca056b18d` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip a1000 mobilenetv2-cls
sh tools/benchmark.sh mobilenetv2-cls --chip a1000
```
