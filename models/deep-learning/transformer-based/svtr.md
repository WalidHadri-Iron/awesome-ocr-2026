# SVTR

> Scene Visual Transformer for text Recognition — a single-stage architecture with local and global mixing for efficient text recognition.

| | |
|---|---|
| **Developer** | Baidu Research / FVL Lab |
| **Paper** | "SVTR: Scene Text Recognition with a Single Visual Model" (IJCAI 2022) |
| **License** | Apache 2.0 |
| **Framework** | PaddlePaddle / PyTorch |
| **Published** | 2022 |

---

## Overview

SVTR (Scene Visual Transformer for Recognition) introduces a single-stage vision transformer architecture for text recognition that avoids the need for separate encoder-decoder stages. Instead of using a CNN encoder followed by an RNN or transformer decoder, SVTR processes text images through a series of mixing blocks that progressively capture character-level and word-level features, then directly outputs characters via a simple CTC or linear head.

The key innovation is the distinction between **local mixing** (for character-level features) and **global mixing** (for inter-character context), which achieves strong accuracy with reduced computational cost compared to full self-attention at every layer.

---

## Architecture

```
Input Image (3 × 32 × 128)
      ↓
┌──────────────────────────┐
│  Patch Embedding          │
│  (overlapping Conv)       │
│  → H/4 × W/4 tokens      │
└──────────────────────────┘
      ↓
┌──────────────────────────┐
│  Stage 1: Mixing Blocks   │
│  ┌──────────────────────┐│
│  │ Component Mixing     ││
│  │ (within character)   ││
│  │ Window attention:    ││
│  │ [7×11] window size   ││
│  └──────────────────────┘│
│  × N₁ layers             │
└──────────────────────────┘
      ↓ Merging (downsample H)
┌──────────────────────────┐
│  Stage 2: Mixing Blocks   │
│  ┌──────────────────────┐│
│  │ Component Mixing     ││
│  │ (character features)  ││
│  └──────────────────────┘│
│  × N₂ layers             │
└──────────────────────────┘
      ↓ Merging (collapse H to 1)
┌──────────────────────────┐
│  Stage 3: Mixing Blocks   │
│  ┌──────────────────────┐│
│  │ Global Mixing        ││
│  │ (full self-attention) ││
│  │ (inter-character     ││
│  │  context)            ││
│  └──────────────────────┘│
│  × N₃ layers             │
└──────────────────────────┘
      ↓
┌──────────────────────────┐
│  CTC Head / Linear Head   │
└──────────────────────────┘
      ↓
Text Output
```

### Local vs Global Mixing

```
Local Mixing (Character):        Global Mixing (Word):
┌──────────────────────┐       ┌──────────────────────┐
│ ┌───┐ ┌───┐ ┌───┐  │       │ ←────────────────────→│
│ │ H │ │ e │ │ l │  │       │  H   e   l   l   o   │
│ │   │ │   │ │   │  │       │ ←────────────────────→│
│ └───┘ └───┘ └───┘  │       └──────────────────────┘
│ Each character      │       Full sequence context
│ processes locally   │       across all characters
└──────────────────────┘
```

---

## Model Variants

| Variant | Dims | Depths | Heads | Params | Speed |
|---------|------|--------|-------|--------|-------|
| **SVTR-T** | [64,128,256] | [3,6,3] | [2,4,8] | 7.1M | Fast |
| **SVTR-S** | [96,192,256] | [3,6,6] | [3,6,8] | 11.3M | Medium |
| **SVTR-B** | [128,256,384] | [3,6,9] | [4,8,12] | 24.6M | Slower |
| **SVTR-L** | [192,256,512] | [3,9,9] | [6,8,16] | 42.6M | Slowest |

---

## Key Innovations

### 1. Mixing Blocks

Each mixing block contains:

```
Input tokens
      ↓
┌───────────────────┐
│ Mixing operation: │
│ • Local window    │  (Stages 1-2)
│   OR              │
│ • Global self-attn│  (Stage 3)
└───────────────────┘
      ↓
┌───────────────────┐
│ Feed-Forward Net  │
│ (two linear + GeLU)│
└───────────────────┘
      ↓
Output tokens
```

### 2. Progressive Height Reduction

```
Stage 1: H/4 × W/4   (8 × 32 for 32×128 input)
         ↓ merge
Stage 2: H/8 × W/4   (4 × 32)
         ↓ merge
Stage 3: 1 × W/4     (1 × 32) ← sequence ready for CTC
```

### 3. Patch Merging

```
Token grid    →    Merge 2×1    →    Reduced grid
[t₁₁ t₁₂]        [concat]         [t'₁]
[t₂₁ t₂₂]        [linear]         [t'₂]
                   [LayerNorm]
```

---

## Installation

SVTR is available through PaddleOCR and OpenOCR:

```bash
# Via PaddleOCR
pip install paddleocr

# Via OpenOCR (PyTorch)
git clone https://github.com/Topdu/OpenOCR.git
pip install -r requirements.txt
```

---

## Quick Start

### PaddleOCR

```python
from paddleocr import PaddleOCR

# PP-OCRv3+ uses SVTR-LCNet for recognition
ocr = PaddleOCR(use_angle_cls=True, lang='en')
results = ocr.ocr('document.png')
```

### OpenOCR

```bash
# Train SVTR
python tools/train_rec.py --config configs/rec/svtr/svtr_base.yml

# Evaluate
python tools/eval_rec.py --config configs/rec/svtr/svtr_base.yml \
    --rec_model_dir pretrained/svtr_base.pth
```

---

## Performance

### Standard Benchmarks (word accuracy %)

| Model | IIIT5K | SVT | IC13 | IC15 | SVTP | CUTE | Avg |
|-------|--------|-----|------|------|------|------|-----|
| CRNN | 80.5 | 81.5 | 89.4 | 63.9 | 66.8 | 68.4 | 75.1 |
| ABINet | 96.2 | 93.5 | 97.4 | 86.0 | 89.3 | 89.2 | 91.9 |
| **SVTR-T** | 94.2 | 91.3 | 95.2 | 82.7 | 84.8 | 81.3 | 88.2 |
| **SVTR-B** | 95.7 | 91.6 | 97.1 | 85.2 | 87.6 | 92.7 | 91.7 |
| **SVTR-L** | 96.3 | 91.7 | 97.2 | 86.6 | 88.4 | 95.1 | 92.6 |

### Speed Comparison

| Model | Params | FLOPs | Latency (ms) |
|-------|--------|-------|--------------|
| CRNN | 8.3M | 1.2G | 3.2 |
| ABINet | 36.7M | 8.5G | 18.2 |
| **SVTR-T** | 7.1M | 0.8G | 4.1 |
| **SVTR-B** | 24.6M | 4.3G | 10.5 |
| **SVTR-L** | 42.6M | 8.1G | 16.8 |

*Single image inference on GPU*

---

## Strengths

1. **Efficient** — Local mixing reduces compute vs full attention
2. **Single-stage** — No separate encoder-decoder overhead
3. **Scalable** — Tiny to Large variants
4. **CTC compatible** — Works with CTC head (non-autoregressive)
5. **State-of-the-art** — Competitive with much larger models
6. **Practical** — Integrated into PaddleOCR

---

## Weaknesses

1. **Recognition only** — No detection capability
2. **Scene text focus** — Less tested on documents
3. **CTC limitations** — Inherits CTC's duplicate character issue
4. **Fixed input** — Requires height normalization
5. **Pre-training** — Benefits from large synthetic data

---

## Best For

- **Production recognition** — Efficient and accurate
- **PaddleOCR integration** — Part of PP-OCRv3/v4 pipeline
- **Resource-constrained** — SVTR-Tiny for edge devices
- **Scene text** — Strong on irregular/curved text
- **Benchmarking** — Well-documented comparison baseline

---

## See Also

- [Transformer-Based Overview](overview.md) — Architecture context
- [TrOCR](trocr.md) — Pre-trained transformer alternative
- [MGP-STR](mgp-str.md) — Multi-granularity approach
- [PaddleOCR](../cnn-attention/paddleocr.md) — Uses SVTR in production
- [OpenOCR](../cnn-attention/openocr.md) — SVTRv2 improvements
