# ASTER

> Spatial Transformer Network + Attention-based recognition for irregular scene text.

| Property | Value |
|----------|-------|
| **Developer** | Shi et al. (Tencent) |
| **Paper** | "ASTER: An Attentional Scene Text Recognizer with Flexible Rectification" (TPAMI 2018) |
| **GitHub** | bgshih/aster (Torch), ayumiymk/aster.pytorch (PyTorch) |
| **License** | Research use (original), MIT (PyTorch reimplementation) |
| **Framework** | PyTorch, TensorFlow |

## Overview

ASTER (Attentional Scene Text Recognizer with Flexible Rectification) addresses a key limitation of CRNN-based recognizers: their inability to handle irregular text. Published in 2018, ASTER introduces two major innovations: a Spatial Transformer Network (STN) that learns to rectify distorted text images before recognition, and an attention-based decoder that allows the model to focus on relevant image regions when predicting each character.

The architecture consists of two stages: rectification and recognition. The rectification network learns a Thin Plate Spline (TPS) transformation that "straightens" curved, rotated, or perspective-distorted text into a normalized form. The recognition network then uses an attention mechanism to decode the rectified image, achieving significant improvements on irregular text benchmarks while maintaining competitive performance on regular text.

## Architecture

```
Input Image
(H x W x 3)
    |
    v
┌────────────────────────────────────────────┐
│ RECTIFICATION NETWORK (STN)                │
│                                            │
│  Localization Network:                     │
│    ResNet-18 (first 3 blocks)             │
│    → Global Average Pool                   │
│    → FC → 2K control points               │
│                                            │
│  TPS Transformation:                       │
│    Thin Plate Spline warping              │
│    → 20 control points (10 pairs)         │
│    → Learned transformation parameters     │
└─────────────┬──────────────────────────────┘
              |
              v
       Rectified Image
       (32 x 100 x 3)
              |
              v
┌────────────────────────────────────────────┐
│ RECOGNITION NETWORK (Attention)            │
│                                            │
│  Encoder:                                  │
│    ResNet-18 (modified)                    │
│    → Feature Map (H/4 x W/4 x 512)        │
│    → BiLSTM (256 hidden units)            │
│    → Encoder Features (seq_len x 512)     │
│                                            │
│  Attention Decoder:                        │
│    LSTM Decoder (256 hidden units)        │
│    ↓                                       │
│    Attention Mechanism                     │
│    ├─ Query: decoder hidden state         │
│    ├─ Keys/Values: encoder features       │
│    └─ Output: context vector              │
│    ↓                                       │
│    Combine context + decoder state        │
│    ↓                                       │
│    Linear → Character probability         │
└─────────────┬──────────────────────────────┘
              |
              v
      Character Sequence
      (autoregressive)
```

## Rectification Network: Thin Plate Spline (TPS)

The STN learns to rectify irregular text using TPS transformation, a flexible 2D transformation that can handle:

```
Input (Irregular):          Rectified (Normalized):

  H E ╱╱O                   [ H E L L O ]
   ╲╲L╱

┌──────────┐                ┌──────────────┐
│ ╱HELLO╲  │    TPS         │   HELLO      │
│╱      ╲  │   Warp    →    │              │
└──────────┘                └──────────────┘
(curved)                    (horizontal)
```

**Control Points:**
- 20 fiducial points (10 on top, 10 on bottom)
- Network predicts control point locations
- TPS warping interpolates between control points
- Differentiable transformation enables end-to-end training

**TPS Advantages:**
- Flexible non-rigid transformation
- Handles perspective, rotation, curvature simultaneously
- Smooth interpolation between control points
- No constraints on transformation type (learned from data)

## Attention Mechanism

Unlike CRNN's CTC which assumes character independence, ASTER uses attention to dynamically focus on relevant image regions:

```
Decoding "HELLO":

Step 1: Predict 'H'
Attention: [■■□□□□□□] (focus on left)
           ↓
           H

Step 2: Predict 'E'
Attention: [□■■□□□□□] (shift right)
           ↓
           E

Step 3: Predict 'L'
Attention: [□□■■□□□□] (shift right)
           ↓
           L

... (autoregressive decoding)
```

**Attention Formula:**
```
e_t,i = score(h_t, s_i)          # attention scores
α_t,i = softmax(e_t)              # attention weights
c_t = Σ α_t,i * s_i               # context vector
y_t = f(h_t, c_t)                 # output character

where:
  h_t = decoder hidden state at step t
  s_i = encoder feature at position i
  c_t = weighted sum of encoder features
```

## Training

**Two-Stage Training:**

1. **Stage 1: Rectification Pre-training**
   - Train STN on synthetic data with random TPS distortions
   - Minimize L2 loss between rectified and undistorted images
   - 50K iterations

2. **Stage 2: Joint Training**
   - Freeze STN or fine-tune with low learning rate
   - Train recognition network with cross-entropy loss
   - 100K-200K iterations

**Datasets:**
- **Synthetic:** MJSynth (9M images) with TPS augmentation
- **Real:** ICDAR 2013, ICDAR 2015, SVT, IIIT5K for fine-tuning

**Loss Function:**
```
L_total = L_rectification + λ * L_recognition

L_rectification = ||I_rect - I_target||²  (optional, pre-training only)
L_recognition = - Σ log P(y_t | y_<t, I_rect)  (cross-entropy)

λ = 1.0 (when jointly training)
```

**Data Augmentation:**
- TPS distortion (synthetic curvature)
- Rotation (-10° to +10°)
- Perspective transformation
- Gaussian noise

## Performance

### Regular Text Benchmarks

| Dataset | ASTER | CRNN | Improvement |
|---------|-------|------|-------------|
| **IIIT5K** | 93.4% | 78.2% | +15.2% |
| **SVT** | 89.5% | 80.8% | +8.7% |
| **IC13** | 91.8% | 86.7% | +5.1% |

### Irregular Text Benchmarks

| Dataset | ASTER | CRNN | Improvement |
|---------|-------|------|-------------|
| **IC15** | 76.1% | 66.8% | +9.3% |
| **SVTP** | 78.5% | 64.9% | +13.6% |
| **CUTE80** | 79.5% | 54.9% | +24.6% |

**Key Observations:**
- Massive improvement on irregular text (CUTE80: +24.6%)
- Strong gains across all benchmarks
- Rectification network is the key enabler
- Attention mechanism provides additional 2-3% improvement over attention-free STN

### Speed

| Configuration | FPS (GPU) |
|---------------|-----------|
| ASTER (ResNet-18) | 30-40 |
| CRNN | 100+ |

Rectification and attention add computational overhead, but performance remains suitable for most applications.

## Code Example

### Using ASTER (PyTorch)

```python
import torch
from aster import ASTERModel

# Initialize model
alphabet = '0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ'
model = ASTERModel(
    num_classes=len(alphabet) + 3,  # +3 for SOS, EOS, PAD
    rectification=True,
    sTN_ON=True
)
model.load_state_dict(torch.load('aster.pth'))
model.eval()

# Prepare image
from PIL import Image
import torchvision.transforms as transforms

image = Image.open('curved_text.jpg').convert('RGB')
transformer = transforms.Compose([
    transforms.Resize((32, 100)),
    transforms.ToTensor(),
    transforms.Normalize(mean=[0.485, 0.456, 0.406],
                        std=[0.229, 0.224, 0.225])
])
image = transformer(image).unsqueeze(0)

# Inference
with torch.no_grad():
    # Rectification
    rectified_image = model.stn(image)

    # Recognition with attention
    encoder_feats = model.encoder(rectified_image)

    # Autoregressive decoding
    text = decode_with_attention(model.decoder, encoder_feats, alphabet)
    print(f"Recognized: {text}")
```

### Visualizing Rectification

```python
import matplotlib.pyplot as plt

# Show original vs rectified
with torch.no_grad():
    rectified = model.stn(image)

fig, axes = plt.subplots(1, 2, figsize=(10, 4))
axes[0].imshow(image[0].permute(1, 2, 0))
axes[0].set_title('Original')
axes[1].imshow(rectified[0].permute(1, 2, 0))
axes[1].set_title('Rectified')
plt.show()
```

## Strengths

- **Handles irregular text:** TPS rectification transforms curved/distorted text
- **Significant accuracy gains:** 10-25% improvement on irregular benchmarks
- **Attention interpretability:** Visualize which image regions the model focuses on
- **End-to-end trainable:** STN learns rectification from data, no hand-crafted rules
- **Flexible transformation:** TPS can model perspective, rotation, curvature
- **Strong on curved text:** State-of-the-art on CUTE80 for its time
- **Robust to distortion:** Generalizes well across different distortion types

## Weaknesses

- **Slower than CRNN:** 2-3x slower due to STN and attention
- **Autoregressive decoding:** Sequential prediction prevents parallelization
- **Complex architecture:** Two-stage training can be difficult to tune
- **Memory intensive:** Attention mechanism requires storing encoder features
- **Fixed control points:** 20 fiducial points may not suit all text shapes
- **Rectification artifacts:** Severe distortions can produce blurry rectified images
- **No language modeling:** Attention is visual; no linguistic context

## Best For

- **Irregular scene text:** Curved signs, distorted labels, perspective text
- **Natural scene OCR:** Text in the wild with arbitrary orientations
- **Product labels:** Text on cylindrical objects (bottles, cans)
- **Street view text:** Perspective distortion from camera angles
- **Research baseline:** Standard benchmark for irregular text recognition
- **Quality-critical applications:** When accuracy matters more than speed
- **Mid-resolution text:** Works best with 32-pixel height, moderate distortion

## Evolution and Impact

ASTER established rectification + recognition as a dominant paradigm:

**Before ASTER (2015-2017):**
- CRNN: No rectification
- Methods struggled with irregular text

**ASTER Era (2018-2019):**
- Rectification became standard
- Attention mechanisms gained popularity
- STN widely adopted

**Post-ASTER (2020+):**
- Transformer models integrate rectification implicitly
- ABINet, PARSeq achieve higher accuracy
- But ASTER's rectification concept remains influential

## See Also

- [Scene Text Recognition Overview](overview.md) — Recognition approaches
- [CRNN](crnn.md) — Baseline CTC-based recognizer
- [ABINet](abinet.md) — Vision + language model fusion
- [PARSeq](parseq.md) — Transformer-based permutation LM
- [RARE](https://github.com/bg shih/RARE) — Similar STN + recognition architecture
