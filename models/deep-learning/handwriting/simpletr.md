# SimPLeTR

> Simple Pre-trained Language-enhanced Transformer for Handwritten Text Recognition.

| | |
|---|---|
| **Developer** | Research community |
| **Paper** | "Simple Pre-trained Language-enhanced Transformer for HTR" |
| **License** | Apache 2.0 |
| **Framework** | PyTorch |
| **Published** | 2024 |

---

## Overview

SimPLeTR applies the same insight as TrOCR — combining a pre-trained vision encoder with a pre-trained language decoder — but focuses specifically on handwritten text recognition with a simplified architecture. The "Simple" in the name reflects the design philosophy: use standard pre-trained components without complex additions, and let the pre-trained knowledge do the heavy lifting.

The model demonstrates that a straightforward application of pre-trained transformers to HTR can match or exceed more complex architectures, particularly when fine-tuned on specific handwriting datasets.

---

## Architecture

```
Input: Handwritten Line Image
      ↓
┌──────────────────────────────┐
│  Image Encoder                │
│  (Pre-trained ViT / DeiT)    │
│  ┌────────────────────────┐  │
│  │ Patch Embedding        │  │
│  │ 16×16 patches          │  │
│  ├────────────────────────┤  │
│  │ Transformer Encoder    │  │
│  │ × 12 layers            │  │
│  └────────────────────────┘  │
└──────────────────────────────┘
      ↓
Visual Features (sequence of tokens)
      ↓
┌──────────────────────────────┐
│  Language-Enhanced Decoder    │
│  (Pre-trained LM init)       │
│  ┌────────────────────────┐  │
│  │ Masked Self-Attention  │  │
│  │ Cross-Attention to     │  │
│  │ encoder features       │  │
│  │ Feed-Forward           │  │
│  │ × 6 layers             │  │
│  └────────────────────────┘  │
└──────────────────────────────┘
      ↓
Character Sequence (autoregressive)
```

### Key Design Choices

| Choice | Decision | Rationale |
|--------|----------|-----------|
| **Encoder** | ViT-Base (pre-trained) | Standard, proven |
| **Decoder** | 6-layer transformer (LM init) | Language knowledge |
| **Training** | Fine-tune end-to-end | Adapt to handwriting |
| **Augmentation** | Standard HTR augmentations | Improve robustness |
| **Tokenizer** | Character-level | Full control |

---

## Pre-training & Fine-tuning

### Training Pipeline

```
Step 1: Pre-trained Components
├── Encoder: ViT pre-trained on ImageNet
│   → General visual understanding
└── Decoder: Initialized from language model
    → English language patterns

Step 2: Synthetic Pre-training (optional)
├── Data: Synthetically rendered handwriting
└── Task: Image → text (warmup)

Step 3: Fine-tuning on Target Dataset
├── Data: IAM / RIMES / specific dataset
├── Task: Handwritten image → text
└── Strategy: End-to-end with low learning rate
```

### Why Pre-training Helps HTR

```
Without pre-training:
- Model must learn visual features from scratch
- Limited handwriting training data
- Needs many epochs

With pre-training:
- Encoder already understands visual patterns
- Decoder already knows language structure
- Faster convergence, better accuracy
- Handles rare words via language knowledge
```

---

## Training

### Configuration

```python
# Model setup
model = SimPLeTR(
    encoder='vit_base_patch16_224',
    decoder_layers=6,
    decoder_heads=8,
    vocab_size=80,
    max_length=128,
)

# Training
optimizer = torch.optim.AdamW(model.parameters(), lr=5e-5)
scheduler = CosineAnnealingLR(optimizer, T_max=100)
```

### Data Augmentation

| Augmentation | Description |
|-------------|-------------|
| Elastic distortion | Simulates writing variation |
| Affine transforms | Rotation, shear |
| Morphological ops | Stroke thickness |
| Grid distortion | Local deformations |
| Brightness/contrast | Ink variation |

---

## Performance

### IAM Dataset (Line-Level)

| Model | CER | WER |
|-------|-----|-----|
| Puigcerver CNN-LSTM-CTC | 3.8% | 12.2% |
| HTR-Flor | 3.5% | 11.5% |
| TrOCR-Base | 3.4% | 11.8% |
| TrOCR-Large | 2.9% | 10.1% |
| **SimPLeTR** | ~3.0% | ~10.5% |

### Cross-Dataset Performance

| Dataset | CER | WER |
|---------|-----|-----|
| IAM | ~3.0% | ~10.5% |
| RIMES | ~2.5% | ~8.8% |
| CVL | ~3.2% | ~11.0% |

---

## Comparison with TrOCR

| Aspect | TrOCR | SimPLeTR |
|--------|-------|----------|
| **Encoder** | BEiT (large) | ViT (standard) |
| **Decoder** | Large (12 layers) | Smaller (6 layers) |
| **Pre-training data** | 684M images | Smaller synthetic |
| **Parameters** | 334-558M | ~150-200M |
| **HTR focus** | General + handwriting | Handwriting-specific |
| **Training cost** | Very high | Moderate |
| **Accuracy** | Slightly better | Competitive |

---

## Strengths

1. **Simple design** — Standard components, no complex modifications
2. **Pre-trained** — Leverages vision and language knowledge
3. **Competitive** — Near state-of-the-art with simpler model
4. **Smaller** — Fewer parameters than TrOCR
5. **Reproducible** — Clear training procedure
6. **Language awareness** — Decoder captures word patterns

---

## Weaknesses

1. **GPU required** — Transformer models need GPU
2. **Autoregressive** — Sequential decoding is slow
3. **English-focused** — Pre-training primarily on English
4. **Line-level** — Requires pre-segmented text lines
5. **No detection** — Recognition only
6. **Training data** — Still needs reasonable labeled data

---

## Best For

- **Handwriting recognition** — Primary design target
- **Transfer learning** — Fine-tune on custom handwriting
- **Research** — Clean, reproducible baseline
- **Moderate compute** — Smaller than TrOCR
- **Historical documents** — With appropriate fine-tuning
- **Writer-adaptation** — Fine-tune for specific writers

---

## See Also

- [Handwriting Overview](overview.md) — HTR landscape
- [HTR-Flor](htr-flor.md) — CNN-based alternative
- [TrOCR](../transformer-based/trocr.md) — Larger pre-trained model
- [CNN-LSTM-CTC Overview](../cnn-lstm-ctc/overview.md) — Simpler architecture
