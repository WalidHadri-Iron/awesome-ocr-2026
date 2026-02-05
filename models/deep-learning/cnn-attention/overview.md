# CNN-Attention Architecture

> CNN encoder with attention-based decoder — replacing CTC alignment with learned, selective focus on input features.

| | |
|---|---|
| **Type** | Encoder-decoder with attention |
| **Introduced** | 2016 (RARE / attention-based STR) |
| **Key Innovation** | Learned alignment instead of CTC |
| **Decoder** | Autoregressive (one character at a time) |

---

## Overview

CNN-Attention architectures replaced the CTC loss with an attention mechanism, enabling the decoder to selectively focus on different parts of the input image while generating each character. This approach eliminates the conditional independence assumption of CTC and produces more accurate results, especially on irregular text (curved, rotated, perspective-distorted).

The attention mechanism learns where to look at each decoding step rather than relying on a fixed left-to-right monotonic alignment. This makes it naturally suited for scene text recognition where characters may not be evenly spaced or perfectly horizontal.

---

## Architecture

```
Input Image
      ↓
┌─────────────────────┐
│  Spatial Transform   │  ← Optional (STN/TPS)
│  (rectification)     │     Straighten distorted text
└─────────────────────┘
      ↓
┌─────────────────────┐
│  CNN Encoder         │
│  (ResNet/VGG/SVTR)  │
│  → Feature map       │
└─────────────────────┘
      ↓
Feature Map: H' × W' × D
      ↓
┌──────────────────────────────────────────┐
│         Attention Decoder                 │
│                                           │
│  Step t:                                  │
│  ┌─────────────┐   ┌──────────────────┐ │
│  │ Hidden state │──→│ Attention weights ││
│  │ (GRU/LSTM)  │   │ α_t over features ││
│  └─────────────┘   └──────────────────┘ │
│         ↑                  ↓             │
│  Previous char      Context vector c_t   │
│         ↑                  ↓             │
│         └──── Predict next char ─────→   │
│                    y_t                    │
└──────────────────────────────────────────┘
      ↓
Output: Character sequence
```

---

## Key Components

### 1. Spatial Transformer Network (STN)

Optional module to rectify input text:

```
Distorted Input    →    STN    →    Rectified
 /  H e l l o \                    H e l l o
```

| Type | Description |
|------|-------------|
| **Affine** | 6-parameter transform |
| **TPS** | Thin-plate spline (flexible) |
| **None** | No rectification |

### 2. CNN Encoder

Extracts visual features:

```
Input (3 × 32 × 128)
    ↓ CNN layers
Feature Map (512 × 1 × 32)
    ↓ Reshape
Feature Sequence (32 × 512)
```

| Backbone | Params | Performance |
|----------|--------|-------------|
| VGG | ~8M | Baseline |
| ResNet-45 | ~20M | Better |
| ResNet + FPN | ~25M | Best features |

### 3. Attention Mechanism

At each decoding step t:

```
α_t,i = softmax(score(s_t, h_i))

score functions:
- Dot:       s_t · h_i
- Additive:  v · tanh(W₁s_t + W₂h_i)
- Location:  f(α_{t-1}) + score

Context: c_t = Σ α_t,i · h_i
```

**Attention types used in OCR:**

| Type | Description | Used By |
|------|-------------|---------|
| **Content-based** | s_t and h_i similarity | ASTER |
| **Location-aware** | Previous alignment matters | RARE |
| **2D attention** | Attend to 2D feature map | SAR |
| **Multi-head** | Multiple attention heads | MASTER |

### 4. Autoregressive Decoder

```
Step 1: <START> → 'H' (attend to left)
Step 2: 'H'     → 'e' (attend to next)
Step 3: 'e'     → 'l' (attend to next)
...
Step N: 'o'     → <END>
```

Decoder typically uses GRU or LSTM:

| Component | Description |
|-----------|-------------|
| **Hidden state** | Carries sequence context |
| **Embedding** | Character → vector |
| **Attention** | Where to look |
| **Output** | Softmax over vocabulary |

---

## CTC vs Attention

| Aspect | CTC | Attention |
|--------|-----|-----------|
| **Alignment** | Automatic, monotonic | Learned, flexible |
| **Independence** | Conditional independence | Full context |
| **Decoding** | Parallel possible | Sequential (autoregressive) |
| **Irregular text** | Struggles | Handles well |
| **Speed** | Faster | Slower |
| **Training** | Simpler | Needs teacher forcing |
| **Error propagation** | No | Yes (exposure bias) |

---

## Training

### Teacher Forcing

During training, feed ground truth characters (not predictions):

```
Training:
  Input: <START> G r o u n d  T r u t h
  Output: G r o u n d  T r u t h <END>

Inference:
  Input: <START> → predicted → predicted → ...
  Output: predicted → predicted → ... → <END>
```

### Loss Function

Standard cross-entropy at each step:

```
L = -Σ log P(y_t | y_{<t}, x)
```

### Label Smoothing

Prevents overconfident predictions:

```
Smoothed target: (1 - ε) × one_hot + ε / V
Where V = vocabulary size, ε = 0.1 typically
```

---

## Advantages Over CTC

1. **Flexible alignment** — Handles irregular text geometry
2. **Full context** — Each prediction sees all previous characters
3. **Implicit language model** — Decoder learns character transitions
4. **2D attention** — Can attend to 2D spatial features
5. **Better accuracy** — Especially on scene text benchmarks

---

## Limitations

1. **Sequential decoding** — Cannot parallelize across timesteps
2. **Exposure bias** — Train/test mismatch
3. **Attention drift** — Can lose alignment on long sequences
4. **Slower inference** — One character at a time
5. **More parameters** — Larger models than CTC

---

## Performance Benchmarks

Scene text recognition (word accuracy):

| Model | IIIT5K | SVT | IC13 | IC15 | SVTP | CUTE |
|-------|--------|-----|------|------|------|------|
| CRNN (CTC) | 78.2% | 80.8% | 86.7% | — | — | — |
| ASTER (Attn) | 93.4% | 89.5% | 91.8% | 76.1% | 78.5% | 79.5% |
| SAR (2D Attn) | 91.5% | 84.5% | 91.0% | 69.2% | 76.4% | 83.3% |
| MASTER | 95.0% | 90.6% | — | 79.4% | — | 87.5% |

---

## Models Using This Architecture

| Model | Notes |
|-------|-------|
| [PaddleOCR](paddleocr.md) | Comprehensive OCR toolkit |
| [docTR](doctr.md) | Document-focused OCR |
| [MMOCR](mmocr.md) | OpenMMLab OCR toolbox |
| [OpenOCR](openocr.md) | Reproduction benchmark |

---

## See Also

- [CNN-LSTM-CTC](../cnn-lstm-ctc/overview.md) — CTC-based predecessor
- [Transformer-Based](../transformer-based/overview.md) — Pure attention models
- [End-to-End](../end-to-end/overview.md) — Joint detection + recognition
