# Transformer-Based OCR

> Full transformer or hybrid transformer architectures that apply self-attention to visual features for text recognition.

| | |
|---|---|
| **Type** | Vision Transformer variants |
| **Emerging** | 2019 (NRTR), mainstream from 2021 |
| **Key Advantage** | Global context modeling, parallelizable |
| **Dominant Trend** | Pre-trained vision-language models |

---

## Overview

Transformer-based OCR models apply the transformer architecture — originally developed for NLP — to visual text recognition. Rather than relying on CNNs for feature extraction and LSTMs for sequence modeling, these models use self-attention mechanisms that can capture long-range dependencies in a single operation.

The transition started with hybrid approaches (CNN encoder + transformer decoder) and progressed to fully transformer-based models where even the visual encoder is a Vision Transformer (ViT). Pre-training on large-scale data has proven especially effective in this paradigm.

---

## Architecture Variants

### 1. CNN Encoder + Transformer Decoder

```
Input Image
      ↓
┌─────────────────────┐
│  CNN Encoder         │
│  (ResNet / VGG)     │
└─────────────────────┘
      ↓
Feature Map
      ↓
┌─────────────────────┐
│  Positional Encoding│
└─────────────────────┘
      ↓
┌─────────────────────┐
│  Transformer Decoder│
│  • Self-attention   │
│  • Cross-attention  │
│  • Feed-forward     │
│  × N layers         │
└─────────────────────┘
      ↓
Character Sequence

Examples: NRTR, SATRN, MASTER
```

### 2. ViT Encoder + Transformer Decoder

```
Input Image
      ↓
┌─────────────────────┐
│  Patch Embedding     │
│  Split into patches │
│  + position embed   │
└─────────────────────┘
      ↓
┌─────────────────────┐
│  Transformer Encoder│
│  (ViT / DeiT / BEiT)│
│  • Self-attention   │
│  • Feed-forward     │
│  × N layers         │
└─────────────────────┘
      ↓
┌─────────────────────┐
│  Transformer Decoder│
│  (autoregressive)   │
│  × M layers         │
└─────────────────────┘
      ↓
Character Sequence

Examples: TrOCR, ViTSTR
```

### 3. Single-Stage Transformer

```
Input Image
      ↓
┌─────────────────────┐
│  Patch Embedding     │
└─────────────────────┘
      ↓
┌─────────────────────┐
│  Local Mixing Blocks │
│  (window attention)  │
│  × N layers          │
└─────────────────────┘
      ↓
┌─────────────────────┐
│  Global Mixing Blocks│
│  (full attention)    │
│  × M layers          │
└─────────────────────┘
      ↓
CTC / Attention Head
      ↓
Character Sequence

Examples: SVTR, MGP-STR
```

---

## Key Concepts

### Self-Attention for OCR

```
Input tokens: [p₁, p₂, p₃, ..., pₙ]  (image patches)

Self-Attention:
Q = XWq, K = XWk, V = XWv

Attention(Q,K,V) = softmax(QKᵀ / √d) V

Each patch attends to ALL other patches:
p₁ ↔ p₂ ↔ p₃ ↔ ... ↔ pₙ (global receptive field)
```

### Comparison with CNN + LSTM

| Component | CNN-LSTM | Transformer |
|-----------|----------|-------------|
| **Feature extraction** | CNN (local) | Self-attention (global) |
| **Sequence modeling** | LSTM (sequential) | Self-attention (parallel) |
| **Context** | Limited by kernel/hidden | Full sequence |
| **Training** | Sequential unroll | Parallelizable |
| **Pre-training** | Difficult | Natural (MAE, BERT, etc.) |

### Positional Encoding

Transformers need position information:

| Type | Description | Used By |
|------|-------------|---------|
| **Sinusoidal** | Fixed sin/cos patterns | NRTR |
| **Learnable** | Trained embeddings | TrOCR |
| **2D** | Row + column positions | SATRN |
| **Relative** | Distance-based | SVTR |

---

## Pre-training Strategies

Pre-training is crucial for transformer OCR:

| Strategy | Description | Used By |
|----------|-------------|---------|
| **Image-Text** | Paired image-text data | TrOCR |
| **MAE** | Masked autoencoder | MAERec |
| **BEiT** | Visual token prediction | TrOCR encoder |
| **Text LM** | Language model decoder | TrOCR decoder |
| **Synthetic** | Large synthetic dataset | Most models |

```
Pre-training pipeline (TrOCR):
1. Pre-train encoder (BEiT on images)
2. Pre-train decoder (GPT-2 on text)
3. Fine-tune end-to-end on OCR data
```

---

## Advantages

1. **Global context** — Each position sees the entire input
2. **Parallelizable** — No sequential bottleneck like LSTM
3. **Pre-training** — Natural fit for large-scale pre-training
4. **Scalable** — Performance improves with model/data size
5. **Flexible** — Same architecture for diverse tasks
6. **Irregular text** — Handles distorted/curved text well

---

## Limitations

1. **Compute cost** — Quadratic attention complexity O(n²)
2. **Data hungry** — Needs large training data
3. **Memory** — Large models require significant GPU memory
4. **Latency** — Autoregressive decoding is sequential
5. **Small data** — May underperform CNNs on limited data

---

## Performance Benchmarks

Scene text recognition (word accuracy):

| Model | Type | IIIT5K | SVT | IC13 | IC15 | SVTP | CUTE |
|-------|------|--------|-----|------|------|------|------|
| CRNN | CNN+LSTM | 78.2% | 80.8% | 86.7% | — | — | — |
| TrOCR-Base | ViT+Trans | 95.2% | 93.4% | 96.7% | 84.1% | 85.4% | 91.7% |
| TrOCR-Large | ViT+Trans | 96.1% | 94.8% | 97.3% | 86.0% | 88.1% | 93.4% |
| SVTR-L | Single-stage | 96.3% | 91.7% | 97.2% | 86.6% | 88.4% | 95.1% |
| PARSeq | Permuted AR | 97.0% | 93.6% | 96.2% | 86.5% | 88.9% | 92.0% |
| MGP-STR | Multi-granular | 96.4% | 94.7% | 97.3% | 87.2% | 91.0% | 90.3% |

---

## Models Using This Architecture

| Model | Notes |
|-------|-------|
| [TrOCR](trocr.md) | Microsoft's pre-trained ViT encoder-decoder |
| [SVTR](svtr.md) | Scene visual transformer for recognition |
| [MGP-STR](mgp-str.md) | Multi-granularity prediction |

---

## Historical Context

| Year | Development |
|------|-------------|
| 2017 | Original Transformer (Vaswani et al.) |
| 2019 | NRTR — First transformer decoder for OCR |
| 2020 | ViT — Vision Transformer for image classification |
| 2020 | SATRN — Self-attention for text recognition |
| 2021 | **TrOCR** — Full pre-trained transformer OCR |
| 2022 | SVTR — Single-stage visual transformer |
| 2022 | PARSeq — Permuted autoregressive sequence |
| 2022 | MGP-STR — Multi-granularity Vision Transformer |
| 2023 | MAERec — Masked autoencoder for recognition |

---

## See Also

- [CNN-LSTM-CTC](../cnn-lstm-ctc/overview.md) — Earlier CTC-based models
- [CNN-Attention](../cnn-attention/overview.md) — Attention without transformers
- [End-to-End](../end-to-end/overview.md) — Joint detection + recognition
