# CNN-LSTM-CTC Architecture

> The foundational deep learning OCR architecture combining convolutional feature extraction, recurrent sequence modeling, and CTC loss for end-to-end text recognition.

| | |
|---|---|
| **Type** | Encoder-decoder sequence model |
| **Introduced** | 2015 (CRNN paper) |
| **Key Paper** | "An End-to-End Trainable Neural Network for Image-based Sequence Recognition" |
| **Loss Function** | Connectionist Temporal Classification (CTC) |

---

## Overview

The CNN-LSTM-CTC architecture revolutionized OCR by enabling end-to-end training from images to text without explicit character segmentation. Introduced by Shi, Bai, and Yao in 2015, this approach became the dominant paradigm for text recognition, replacing classical feature extraction and HMM-based decoding.

The architecture's elegance lies in treating OCR as a sequence-to-sequence problem where the input is a sequence of visual features and the output is a sequence of characters.

---

## Architecture

```
Input Image (H × W × C)
        ↓
┌───────────────────┐
│   CNN Backbone    │  → Feature extraction
│  (VGG/ResNet)     │     Reduces spatial dimensions
└───────────────────┘
        ↓
Feature Map (H' × W' × D)
        ↓
┌───────────────────┐
│  Map-to-Sequence  │  → Column-wise features
│   (Reshape/Pool)  │     W' feature vectors
└───────────────────┘
        ↓
Feature Sequence (W' × D)
        ↓
┌───────────────────┐
│   Bidirectional   │  → Sequence modeling
│      LSTM         │     Capture context
└───────────────────┘
        ↓
Hidden Sequence (W' × H_lstm)
        ↓
┌───────────────────┐
│   Dense Layer     │  → Per-timestep prediction
│   (Softmax)       │     P(char | position)
└───────────────────┘
        ↓
Output: Character probabilities at each position
        ↓
┌───────────────────┐
│    CTC Decode     │  → Merge repeated chars
│                   │     Remove blanks
└───────────────────┘
        ↓
Final Text Output
```

---

## Key Components

### 1. CNN Feature Extractor

Extracts visual features from the input image:

| Backbone | Depth | Parameters | Notes |
|----------|-------|------------|-------|
| **VGG-style** | 7 layers | ~8M | Original CRNN |
| **ResNet-34** | 34 layers | ~21M | Better gradients |
| **MobileNetV3** | Variable | ~2-5M | Mobile-friendly |

```
Typical VGG-style backbone:
Conv(64) → Pool → Conv(128) → Pool →
Conv(256) → Conv(256) → Pool →
Conv(512) → BN → Conv(512) → BN → Pool →
Conv(512) → Pool
```

### 2. Map-to-Sequence Layer

Converts 2D feature maps to 1D sequences:

```
Feature Map: H' × W' × D
                ↓
Column-wise pooling (collapse H' dimension)
                ↓
Sequence: W' × D

Each column becomes one timestep
```

### 3. Bidirectional LSTM

Models sequential dependencies:

```
Forward LSTM:  ──────────────────────>
                  Context from left

Backward LSTM: <──────────────────────
                  Context from right

Combined: Bidirectional context at each position
```

Typical configuration:
- 2 layers
- 256 hidden units per direction
- Dropout between layers

### 4. CTC Loss & Decoding

**Training with CTC Loss:**

CTC allows training without alignment between input and output:

```
Input:  [img_1, img_2, img_3, img_4, img_5, img_6, img_7]
Output: "hello"

CTC aligns automatically:
[h, ε, e, l, l, l, o] → "hello"
[ε, h, e, ε, l, l, o] → "hello"
... many valid alignments
```

Where ε is the "blank" token.

**Decoding strategies:**

| Method | Description | Quality |
|--------|-------------|---------|
| **Greedy** | argmax at each step | Fast, basic |
| **Beam search** | Keep top-k paths | Better accuracy |
| **Lexicon-constrained** | Beam + dictionary | Best for known vocab |

---

## Training

### Data Preparation

```
Input: Text line image, normalized height (32px typical)
Label: Ground truth text string
```

### Loss Function

CTC loss computes probability of label given all possible alignments:

```
L = -log P(y|x) = -log Σ P(π|x)
                    π∈B⁻¹(y)

Where:
- y = target label sequence
- π = alignment path
- B⁻¹(y) = all paths that map to y
```

### Training Tips

| Aspect | Recommendation |
|--------|----------------|
| **Input height** | 32 or 64 pixels |
| **Width** | Variable (batch with similar widths) |
| **Augmentation** | Blur, noise, affine transforms |
| **Optimizer** | Adam, lr=1e-3 to 1e-4 |
| **Batch size** | 32-128 (GPU memory dependent) |

---

## Advantages

1. **End-to-end trainable** — No separate segmentation needed
2. **Variable length** — Handle any text length
3. **No alignment** — CTC handles sequence alignment
4. **Proven** — Robust, well-understood
5. **Language agnostic** — Same architecture for any script

---

## Limitations

1. **Left-to-right bias** — Struggles with complex layouts
2. **No attention** — Limited context modeling
3. **Repetition issues** — CTC can merge intended duplicates
4. **Fixed receptive field** — CNN limits character context
5. **Speed** — LSTM sequential nature limits parallelization

---

## Variants and Improvements

| Variant | Change | Benefit |
|---------|--------|---------|
| **CRNN** | Original | Baseline |
| **GRCNN** | Gated recurrent CNN | Fewer parameters |
| **STAR-Net** | Spatial transformer | Handles distortion |
| **Rosetta** | ResNet backbone | Better features |
| **ASTER** | Attention + STN | Irregular text |

---

## Performance Benchmarks

On standard datasets (word accuracy):

| Model | IIIT5K | SVT | IC13 | IC15 |
|-------|--------|-----|------|------|
| CRNN (original) | 78.2% | 80.8% | 86.7% | — |
| CRNN + STN | 82.3% | 82.5% | 90.1% | 68.9% |
| ResNet-CRNN | 85.4% | 84.3% | 91.2% | 71.3% |

---

## Implementation Example

```python
import torch
import torch.nn as nn

class CRNN(nn.Module):
    def __init__(self, num_classes, hidden_size=256):
        super().__init__()

        # CNN backbone
        self.cnn = nn.Sequential(
            nn.Conv2d(1, 64, 3, 1, 1), nn.ReLU(), nn.MaxPool2d(2, 2),
            nn.Conv2d(64, 128, 3, 1, 1), nn.ReLU(), nn.MaxPool2d(2, 2),
            nn.Conv2d(128, 256, 3, 1, 1), nn.ReLU(),
            nn.Conv2d(256, 256, 3, 1, 1), nn.ReLU(), nn.MaxPool2d((2, 1)),
            nn.Conv2d(256, 512, 3, 1, 1), nn.BatchNorm2d(512), nn.ReLU(),
            nn.Conv2d(512, 512, 3, 1, 1), nn.BatchNorm2d(512), nn.ReLU(),
            nn.MaxPool2d((2, 1)),
            nn.Conv2d(512, 512, 2, 1, 0), nn.ReLU(),
        )

        # Bidirectional LSTM
        self.rnn = nn.LSTM(512, hidden_size, num_layers=2,
                          bidirectional=True, batch_first=True)

        # Output layer
        self.fc = nn.Linear(hidden_size * 2, num_classes)

    def forward(self, x):
        # CNN features
        conv = self.cnn(x)
        b, c, h, w = conv.size()

        # Map to sequence (collapse height, transpose)
        conv = conv.squeeze(2).permute(0, 2, 1)  # B × W × C

        # LSTM
        rnn_out, _ = self.rnn(conv)

        # Per-timestep classification
        output = self.fc(rnn_out)

        return output  # B × T × num_classes
```

---

## Models Using This Architecture

| Model | Notes |
|-------|-------|
| [Tesseract v4-v5](tesseract-v4-v5.md) | LSTM mode |
| [Kraken](kraken.md) | Historical documents |
| [EasyOCR](easyocr.md) | Multi-language |
| [Calamari](calamari.md) | Research-focused |

---

## Historical Context

The CNN-LSTM-CTC paradigm emerged from several advances:

| Year | Development |
|------|-------------|
| 2006 | CTC loss function introduced (Graves et al.) |
| 2012 | AlexNet shows CNN power for vision |
| 2014 | Sequence-to-sequence with attention |
| 2015 | **CRNN paper** — combines CNN + LSTM + CTC |
| 2016 | Wide adoption in OCR systems |
| 2017 | Attention mechanisms begin to replace CTC |

---

## See Also

- [CNN-Attention](../cnn-attention/overview.md) — Attention-based alternative
- [Transformer-Based](../transformer-based/overview.md) — Modern architectures
- [Tesseract v4-v5](tesseract-v4-v5.md) — Practical implementation
