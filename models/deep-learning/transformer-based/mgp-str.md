# MGP-STR

> Multi-Granularity Prediction for Scene Text Recognition using a Vision Transformer with character, subword, and word-level outputs.

| | |
|---|---|
| **Developer** | Alibaba DAMO Academy |
| **Paper** | "Multi-Granularity Prediction for Scene Text Recognition" (ECCV 2022) |
| **GitHub** | [AlibabaResearch/AdvancedLiterateMachinery](https://github.com/AlibabaResearch/AdvancedLiterateMachinery) |
| **License** | Apache 2.0 |
| **Framework** | PyTorch |
| **Published** | ECCV 2022 |

---

## Overview

MGP-STR (Multi-Granularity Prediction for Scene Text Recognition) applies the Vision Transformer (ViT) architecture to OCR with a novel multi-granularity prediction strategy. Instead of predicting text at only one granularity (characters), MGP-STR simultaneously predicts at character level, subword (BPE) level, and word level, then fuses these predictions for more robust results.

The intuition is that different granularities capture complementary information: character-level is precise for each glyph, subword-level captures morphological patterns, and word-level leverages vocabulary knowledge.

---

## Architecture

```
Input Image (3 × 224 × 224)
      ↓
┌──────────────────────────────┐
│  ViT Encoder                  │
│  ┌────────────────────────┐  │
│  │ Patch Embedding        │  │
│  │ (16×16 patches)        │  │
│  ├────────────────────────┤  │
│  │ Transformer Encoder    │  │
│  │ × 12 layers            │  │
│  │ (multi-head self-attn) │  │
│  └────────────────────────┘  │
└──────────────────────────────┘
      ↓
Feature Tokens
      ↓
┌──────────────────────────────────────┐
│  Multi-Granularity Prediction Heads   │
│                                       │
│  ┌─────────┐ ┌──────────┐ ┌───────┐ │
│  │ Char    │ │ Subword  │ │ Word  │ │
│  │ Head    │ │ Head     │ │ Head  │ │
│  │ (A→Z)  │ │ (BPE tok)│ │ (dict)│ │
│  │ 37 cls │ │ 30K cls  │ │ 50K cl│ │
│  └─────────┘ └──────────┘ └───────┘ │
│       ↓           ↓           ↓      │
│  "h-e-l-l-o" "hel-lo"    "hello"    │
│       ↓           ↓           ↓      │
│  ┌──────────────────────────────┐    │
│  │     Confidence Fusion        │    │
│  │  (select best granularity)   │    │
│  └──────────────────────────────┘    │
└──────────────────────────────────────┘
      ↓
Final Prediction: "hello"
```

---

## Key Innovation: Multi-Granularity

### Three Prediction Levels

| Granularity | Vocabulary | Example | Strength |
|-------------|-----------|---------|----------|
| **Character** | 37 (a-z, 0-9, special) | h-e-l-l-o | Precise per glyph |
| **Subword (BPE)** | ~30K tokens | hel-lo | Morphological patterns |
| **Word** | ~50K words | hello | Full word knowledge |

### Why Multi-Granularity Works

```
Scenario 1: Clear text "hello"
  Character: h-e-l-l-o  ✓ (confident)
  Subword:   hel-lo     ✓ (confident)
  Word:      hello      ✓ (confident)
  → All agree → high confidence

Scenario 2: Partially occluded "hel_o"
  Character: h-e-l-?-o  ✗ (uncertain at position 4)
  Subword:   hel-lo     ✓ (BPE knows "hel" + "lo")
  Word:      hello      ✓ (word prior)
  → Subword/word save the prediction

Scenario 3: Rare word "xylophone"
  Character: x-y-l-o-p-h-o-n-e  ✓ (each char clear)
  Subword:   xy-lo-phone         ✓ (subword patterns)
  Word:      xylophone           ✗ (out of vocabulary)
  → Character/subword preferred
```

### A-Fuse (Attention Fusion)

```
P_char    → [confidence: 0.85]  ─┐
P_subword → [confidence: 0.92]  ─┤─→ Weighted fusion → Final
P_word    → [confidence: 0.88]  ─┘
```

---

## ViT Backbone

MGP-STR uses a standard ViT encoder:

```
Image: 224 × 224 × 3
      ↓
Patch embed: 14 × 14 = 196 patches + 1 [CLS]
      ↓
197 tokens × 768 dimensions (ViT-Base)
      ↓
12 Transformer layers:
  • Multi-head self-attention (12 heads)
  • Feed-forward network
  • Layer normalization
      ↓
197 × 768 feature tokens
```

| ViT Variant | Layers | Dim | Heads | Params |
|-------------|--------|-----|-------|--------|
| ViT-Small | 12 | 384 | 6 | 22M |
| ViT-Base | 12 | 768 | 12 | 86M |
| ViT-Large | 24 | 1024 | 16 | 304M |

---

## Installation

```bash
git clone https://github.com/AlibabaResearch/AdvancedLiterateMachinery.git
cd AdvancedLiterateMachinery/OCR/MGP-STR
pip install -r requirements.txt
```

---

## Quick Start

### Inference

```bash
python test.py \
    --checkpoint pretrained/mgp_str_base.pth \
    --image_dir test_images/ \
    --output_dir results/
```

### Training

```bash
python train.py \
    --config configs/mgp_str_base.yml \
    --train_data data/MJSynth/train \
    --val_data data/IIIT5K/test
```

---

## Performance

### Standard Benchmarks (word accuracy %)

| Model | IIIT5K | SVT | IC13 | IC15 | SVTP | CUTE | Avg |
|-------|--------|-----|------|------|------|------|-----|
| ABINet | 96.2 | 93.5 | 97.4 | 86.0 | 89.3 | 89.2 | 91.9 |
| PARSeq | 97.0 | 93.6 | 96.2 | 86.5 | 88.9 | 92.0 | 92.4 |
| **MGP-STR-S** | 95.7 | 92.9 | 96.3 | 85.6 | 89.5 | 88.5 | 91.4 |
| **MGP-STR-B** | 96.4 | 94.7 | 97.3 | 87.2 | 91.0 | 90.3 | 92.8 |

### Ablation: Granularity Impact

| Heads Used | IIIT5K | IC15 | SVTP |
|-----------|--------|------|------|
| Char only | 95.1 | 84.8 | 87.2 |
| Char + Subword | 96.0 | 86.3 | 89.8 |
| **Char + Subword + Word** | **96.4** | **87.2** | **91.0** |

---

## Strengths

1. **Multi-granularity** — Three complementary prediction levels
2. **Robust** — Handles partial occlusion and noise via fusion
3. **ViT-based** — Benefits from pre-trained ViT weights
4. **State-of-the-art** — Top performance on scene text
5. **Novel approach** — First to use BPE and word-level predictions in OCR
6. **Ablation** — Well-documented contribution of each component

---

## Weaknesses

1. **Model size** — ViT-Base is 86M parameters
2. **Speed** — Larger than CTC-based models
3. **Vocabulary dependency** — Word-level head limited to training vocab
4. **English-centric** — BPE/word heads designed for English
5. **Recognition only** — No text detection
6. **Complex training** — Three heads require careful balancing

---

## Best For

- **Scene text** — Strong on irregular and occluded text
- **English text** — BPE/word heads optimized for English
- **High accuracy** — When accuracy is more important than speed
- **Research** — Novel multi-granularity concept
- **Robust OCR** — Handles difficult/noisy inputs

---

## See Also

- [Transformer-Based Overview](overview.md) — Architecture context
- [TrOCR](trocr.md) — Pre-trained transformer alternative
- [SVTR](svtr.md) — Faster single-stage approach
- [PARSeq](../cnn-attention/openocr.md) — Permuted autoregressive (in OpenOCR)
