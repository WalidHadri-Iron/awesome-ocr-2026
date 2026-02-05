# OpenOCR

> Open-source benchmark for text recognition with reproducible implementations of state-of-the-art methods.

| | |
|---|---|
| **Developer** | FVL Lab (Fudan University) |
| **GitHub** | [Topdu/OpenOCR](https://github.com/Topdu/OpenOCR) |
| **License** | Apache 2.0 |
| **Framework** | PyTorch |
| **First Release** | 2024 |
| **Key Paper** | "OpenOCR: A General OCR System with Accuracy and Efficiency" |

---

## Overview

OpenOCR is a research-oriented OCR benchmark and toolkit that aims to provide fair, reproducible comparisons of text recognition methods under identical training conditions. Many OCR papers report results with different training data, augmentation strategies, and hyperparameters, making direct comparison unreliable. OpenOCR addresses this by retraining all methods with the same data pipeline.

The project also introduces SVTRv2, an improved version of the SVTR architecture that achieves state-of-the-art results on standard scene text benchmarks.

---

## Architecture

### SVTRv2 (Featured Model)

```
Input Image (3 × 32 × 128)
      ↓
┌──────────────────────────┐
│  Patch Embedding          │
│  Conv 3×3 → Flatten      │
└──────────────────────────┘
      ↓
┌──────────────────────────┐
│  Stage 1: Local Mixing    │
│  • Window attention       │
│  • Depth-wise conv        │
│  (Character-level)        │
└──────────────────────────┘
      ↓
┌──────────────────────────┐
│  Stage 2: Global Mixing   │
│  • Full self-attention    │
│  • Cross-attention        │
│  (Context-level)          │
└──────────────────────────┘
      ↓
┌──────────────────────────┐
│  Multi-Head Decode        │
│  • CTC Head              │
│  • Attention Head         │
│  (Dual supervision)      │
└──────────────────────────┘
      ↓
Text Output
```

### Key Innovations in SVTRv2

| Feature | Description |
|---------|-------------|
| **Multi-Size Resizing** | Handle variable aspect ratios |
| **Semantic Guidance** | Language model regularization |
| **Dual decode** | CTC + attention heads |
| **Feature rearrangement** | Better spatial modeling |

---

## Implemented Methods

### Recognition Models

| Method | Year | Architecture | OpenOCR Accuracy |
|--------|------|-------------|-----------------|
| **CRNN** | 2015 | CNN-LSTM-CTC | 79.0% |
| **SVTR-T** | 2022 | Visual Transformer | 88.2% |
| **SVTR-B** | 2022 | Visual Transformer | 90.3% |
| **PARSeq** | 2022 | Permuted AR | 91.0% |
| **MAERec-B** | 2023 | MAE + Seq2Seq | 91.1% |
| **LISTER** | 2023 | Internal Language Model | 90.8% |
| **CDistNet** | 2023 | Character Distribution | 90.4% |
| **IGTR** | 2024 | Iterative Generation | 91.4% |
| **SVTRv2** | 2024 | Improved SVTR | **92.3%** |

*Average accuracy across 6 standard benchmarks (Union14M-Benchmark)*

---

## Installation

```bash
git clone https://github.com/Topdu/OpenOCR.git
cd OpenOCR
pip install -r requirements.txt
```

---

## Quick Start

### Inference

```python
# Using pre-trained SVTRv2
python tools/infer_rec.py \
    --config configs/rec/svtrv2/svtrv2.yml \
    --img_path test_images/ \
    --rec_model_dir pretrained/svtrv2.pth
```

### Training

```bash
# Train SVTRv2
python tools/train_rec.py \
    --config configs/rec/svtrv2/svtrv2.yml

# Train CRNN baseline
python tools/train_rec.py \
    --config configs/rec/crnn/crnn.yml

# Train PARSeq
python tools/train_rec.py \
    --config configs/rec/parseq/parseq.yml
```

### Evaluation

```bash
# Evaluate on standard benchmarks
python tools/eval_rec.py \
    --config configs/rec/svtrv2/svtrv2.yml \
    --rec_model_dir pretrained/svtrv2.pth
```

---

## Training Data

### Unified Training Protocol

OpenOCR standardizes training data:

| Dataset | Type | Size |
|---------|------|------|
| **MJSynth** | Synthetic | 8.9M images |
| **SynthText** | Synthetic | 5.5M images |
| **Union14M-L** | Mixed | 14M images |
| **Real datasets** | Real | Variable |

### Standard Evaluation

| Benchmark | Type | Size |
|-----------|------|------|
| **IIIT5K** | Scene | 3,000 |
| **SVT** | Street view | 647 |
| **IC13** | Scene | 1,015 |
| **IC15** | Incidental | 2,077 |
| **SVTP** | Perspective | 645 |
| **CUTE80** | Curved | 288 |

---

## Benchmark Results

### Standard Benchmarks (word accuracy %)

| Method | IIIT5K | SVT | IC13 | IC15 | SVTP | CUTE | Avg |
|--------|--------|-----|------|------|------|------|-----|
| CRNN | 88.9 | 82.4 | 91.7 | 68.2 | 69.0 | 74.7 | 79.0 |
| SVTR-T | 94.2 | 91.3 | 95.2 | 82.7 | 84.8 | 81.3 | 88.2 |
| PARSeq | 97.0 | 93.6 | 96.2 | 86.5 | 88.9 | 92.0 | 91.0 |
| MAERec-B | 96.7 | 93.4 | 96.4 | 86.6 | 90.4 | 93.1 | 91.1 |
| **SVTRv2** | **97.5** | **94.0** | **97.5** | **87.9** | **90.2** | **95.1** | **92.3** |

### Union14M-Benchmark

| Method | Artistic | Multi-Oriented | General | Avg |
|--------|----------|----------------|---------|-----|
| SVTR-B | 53.7 | 35.2 | 74.8 | 54.6 |
| PARSeq | 56.1 | 43.8 | 76.5 | 58.8 |
| **SVTRv2** | **63.4** | **54.2** | **80.1** | **65.9** |

---

## Configuration

### Config Structure

```yaml
# configs/rec/svtrv2/svtrv2.yml
Global:
  epoch_num: 20
  batch_size: 256
  model_name: SVTRv2

Architecture:
  model_type: rec
  Backbone:
    name: SVTRv2LNConvTwo
    dims: [128, 256, 384]
    depths: [6, 6, 6]
    num_heads: [4, 8, 12]
  Head:
    name: MultiHead
    head_list:
      - CTCHead
      - NRTRHead

Train:
  dataset:
    name: LMDBDataSet
    data_dir: data/Union14M-L-LMDB/
```

---

## Strengths

1. **Fair comparison** — All methods trained identically
2. **Reproducibility** — Complete training configs and data pipelines
3. **SVTRv2** — State-of-the-art recognition accuracy
4. **Method coverage** — 10+ methods implemented
5. **Well-documented** — Clear benchmark methodology
6. **Research-ready** — Easy to add new methods for comparison

---

## Weaknesses

1. **Recognition only** — No text detection module
2. **Research tool** — Not designed for production deployment
3. **Young project** — Smaller community
4. **Scene text focus** — Limited document OCR evaluation
5. **Single framework** — PyTorch only

---

## Best For

- **Method benchmarking** — Fair comparison of recognition models
- **Research** — Reproducing published results
- **New method development** — Consistent baseline
- **Understanding SOTA** — See what works best under identical conditions
- **SVTRv2 usage** — Access to current best recognition model

---

## See Also

- [CNN-Attention Overview](overview.md) — Architecture concepts
- [MMOCR](mmocr.md) — Broader method coverage
- [SVTR](../transformer-based/svtr.md) — Original SVTR architecture
- [PaddleOCR](paddleocr.md) — Production deployment
