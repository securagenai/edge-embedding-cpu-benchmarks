# CPU embedding micro-benchmarks on a Raspberry Pi 5

CPU measurements accompanying the paper *Exact Embedding Verification on an Edge NPU: Measurements and Deployment Constraints* by Georgios Feretzakis and Alexandros Papaspyridis (securagen.ai). The manuscript's arXiv identifier will be added when available.

This repository contains one data file with CPU micro-benchmarks of a sentence-embedding model. It contains no code.

## Contents

| File | Description |
|---|---|
| `data/e3_cpu_minilm.json` | 84 rows: all-MiniLM-L6-v2 on the Raspberry Pi 5 CPU, ONNX Runtime, 12 configurations × 7 batch sizes |
| `SHA256SUMS` | SHA-256 checksum of the data file |
| `LICENSE` | Creative Commons Attribution 4.0 International |
| `CITATION.cff` | Citation metadata |

## Setup

- Device: Raspberry Pi 5 (16 GB), Debian GNU/Linux 13 (trixie), kernel 6.18.34+rpt-rpi-2712, Python 3.13.5, ONNX Runtime 1.31.1. The version was not logged by the benchmark; it was read afterwards from the package installed in the benchmark environment, which was installed on 2026-10-31 at 10:12 UTC, before the benchmark file was last written (15:44 UTC the same day). This is retrospective environment evidence, not a runtime version captured in the measurement records.
- Model: `sentence-transformers/all-MiniLM-L6-v2`, revision `1110a243fdf4706b3f48f1d95db1a4f5529b4d41`, exported to ONNX; the INT8 model was produced with ONNX Runtime dynamic quantisation (`quantize_dynamic`) with QInt8 weights.
- Inputs: the 1,745 windows of up to 128 tokens of the SQuAD 2.0 corpus used in the paper. Consecutive calls take consecutive windows and wrap around to the start of the corpus, so every call processes a full batch.
- Procedure: for each configuration and batch size, 5 warm-up calls followed by 30 measured calls of the encoder on one batch each.
- The board reported no throttling (`throttled=0x0`) for every row.

## Fields

Each row of `rows` has the following fields.

| Field | Meaning |
|---|---|
| `config` | `ort-<precision>:t<threads>:<padding>`. Precision `fp32` or `int8` (dynamic INT8); thread setting 1, 2 or 4; padding `longest` (each batch padded to its longest window) or `max` (padded to 128 tokens) |
| `batch` | Windows per encoder call: 1, 2, 4, 8, 16, 32 or 64 |
| `p50_ms`, `p95_ms` | Median and 95th percentile of the wall-clock time of one encoder call (one batch), in milliseconds, over the 30 measured calls (`time.perf_counter`) |
| `items_per_s` | Windows per second: batch × 30 divided by the sum of the 30 call times, i.e. batch size divided by the mean call time |
| `cores_used` | User plus system CPU time of the benchmark process during the 30 measured calls, divided by the wall-clock time of that interval (`psutil`); 1.0 means one fully used core |
| `cores_per_100_items_s` | 100 × `cores_used` / `items_per_s` |

`p50_ms` is based on the median and `items_per_s` on the mean call time, so at batch 1 they are not exact reciprocals.

## Figures in the paper

Section 3.1 of the paper reports a median batch-1 latency of 14.3 ms for the fastest CPU configuration and a CPU throughput of at most 74 windows/s. Both come from the row `config = ort-int8:t4:longest`, `batch = 1` (`p50_ms` 14.28, `items_per_s` 74.12), which is also the maximum of `items_per_s` over all 84 rows.

## Not included

The paper also reports measurements on a Hailo-8L accelerator. Those measurements are not part of this repository. The data and code of the earlier study *Signed but Steerable* are at https://github.com/securagenai/signed-but-steerable (doi:10.5281/zenodo.23948839).

## Verification

```
sha256sum -c SHA256SUMS
```

## Licence

The data and documentation in this repository are licensed under CC BY 4.0 (see `LICENSE`). Please cite the paper (see `CITATION.cff`).
