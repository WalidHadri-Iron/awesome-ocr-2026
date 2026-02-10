# TextDragon

> RoISlide operator for end-to-end spotting of arbitrarily-shaped curved text.

| Property | Value |
|----------|-------|
| **Developer** | Feng et al. (Institute of Automation, Chinese Academy of Sciences) |
| **Paper** | "TextDragon: An End-to-End Framework for Arbitrary Shaped Text Spotting" (ICCV 2019) |
| **GitHub** | HCIILAB/Scene-Text-End2end |
| **License** | Research use |
| **Framework** | PyTorch |

## Overview

TextDragon tackles a key limitation of end-to-end text spotters like FOTS: the inability to handle curved text. While FOTS's RoIRotate handles rotation, it assumes text is straight. TextDragon introduces RoISlide, a differentiable operator that extracts features from arbitrary curved text paths by "sliding" along the text's center line. This enables accurate recognition of text that follows curves, circles, or other non-linear paths.

The approach describes text shape using a series of quadrangles (quad boxes) that approximate the text's curved trajectory. RoISlide then samples features along this curved path, producing a rectified feature sequence suitable for CRNN-style recognition. Combined with a shape-aware detector, TextDragon achieves state-of-the-art results on curved text benchmarks like Total-Text and CTW1500.

## Architecture

```
Input Image
(H x W x 3)
    |
    v
┌────────────────────────────────────────┐
│ SHARED BACKBONE (ResNet-50 + FPN)      │
└──────────┬─────────────────────────────┘
           |
           +──────────────┬─────────────────────+
           |              |                     |
           v              v                     v
   ┌──────────────┐  ┌─────────────┐  ┌────────────────┐
   │ DETECTION    │  │ RoISlide    │  │ RECOGNITION    │
   │ BRANCH       │  │ Operation   │  │ BRANCH         │
   │              │  │             │  │                │
   │ Text         │  │ Extract     │  │ CNN + BiLSTM   │
   │ Quadrangles  │  │ features    │  │ + CTC          │
   │ (series of   │  │ along       │  │                │
   │  quad boxes) │  │ curved path │  │                │
   └──────┬───────┘  └──────┬──────┘  └────────┬───────┘
          |                 |                   |
          v                 v                   v
   Curved Text Path    Rectified Features   Character Seq
   [Q1, Q2, ..., Qn]   (H' x W' x C)        "CURVED TEXT"
          |                 |                   |
          +─────────────────+───────────────────+
                            |
                            v
                End-to-End Predictions
            [(Curved Path, "TEXT")]
```

## Key Innovation: RoISlide

RoISlide is the core contribution that enables curved text recognition:

### Quadrangle Representation

Text shape is represented as a sequence of connected quadrangles:

```
Curved Text:
  ╭───────────╮
 ╱   CURVED   ╲
│     TEXT     │
 ╲           ╱
  ╰─────────╯

Quadrangle Approximation:
┌───┐┌───┐┌───┐┌───┐
│ C ││ U ││ R ││ V │
└───┘└───┘└───┘└───┘
  ┌───┐┌───┐┌───┐┌───┐
  │ E ││ D ││ T ││ E │
  └───┘└───┘└───┘└───┘
    ┌───┐┌───┐
    │ X ││ T │
    └───┘└───┘

Each quadrangle: 4 corners defining a small text segment
```

### RoISlide Operation

RoISlide samples features along the curved path:

```
1. Input:
   - Feature map F (H/4 x W/4 x C)
   - Quadrangle sequence Q = [Q1, Q2, ..., Qn]

2. For each quadrangle Qi:
   a. Define sampling grid within Qi
   b. Apply bilinear interpolation
   c. Extract features

3. Concatenate features from all quadrangles:
   Rectified Features = [F_Q1 || F_Q2 || ... || F_Qn]
   Shape: (H_fixed x W_total x C)

4. Output: Horizontally-aligned feature sequence
```

**Comparison with RoIRotate:**

```
RoIRotate (Straight Text Only):
  Input: Rotated box (x, y, w, h, θ)
  ┌───────────────┐
  │ /TEXT/        │  → Single affine transform
  └───────────────┘

RoISlide (Curved Text):
  Input: Quad sequence [Q1, Q2, ..., Qn]
  ┌──┐┌──┐┌──┐┌──┐
  │ T││E ││X ││T │  → Multiple transforms,
  └──┘└──┘└──┘└──┘     one per quad
     Curved path
```

**Differentiability:**

RoISlide uses bilinear interpolation, making it fully differentiable:
```
∂L/∂F = Σ ∂L/∂F_Qi * ∂F_Qi/∂F
```
This enables end-to-end training with gradient flow from recognition loss back to feature maps.

## Detection Branch

The detector predicts quadrangle sequences:

```
Feature Map
    ↓
Detection Head
    ├─→ Text/Non-text Score Map
    ├─→ Quadrangle Vertices (8 values per quad)
    │   (x1, y1, x2, y2, x3, y3, x4, y4)
    └─→ Link Prediction (connect quads into curves)

Post-Processing:
1. Threshold score map
2. Group connected quadrangles
3. Form text instance curves
```

**Quadrangle Design:**

- Each text instance: sequence of N quadrangles
- Quadrangles overlap slightly for continuity
- Adaptive N based on text length/curvature

## Recognition Branch

Standard CRNN-style recognition on rectified features:

```
RoISlide Output (H' x W' x C)
    ↓
Conv Layers (feature refinement)
    ↓
Flatten height → Sequence (W' x C')
    ↓
BiLSTM (256 hidden units x 2)
    ↓
Linear → CTC
    ↓
Character Sequence
```

**No character-level segmentation required** — CTC handles alignment.

## Training

**Multi-Task Loss:**

```
L_total = λ_det * L_detection + λ_rec * L_recognition

L_detection = L_score + L_quad + L_link
  L_score = Dice loss (text/non-text)
  L_quad = Smooth L1 loss (quadrangle vertices)
  L_link = Cross-entropy (quadrangle linking)

L_recognition = CTC loss

Typical values: λ_det = 1.0, λ_rec = 1.0
```

**Training Data:**

- **Synthetic:** SynthText with curved augmentation
- **Real:** Total-Text, CTW1500, SCUT-CTW1500

**Data Augmentation:**

- Random curvature synthesis
- Rotation (-15° to +15°)
- Scale variation
- Color jittering

**Training Strategy:**

1. Pre-train detection on SynthText (100K iters)
2. Joint training on curved text datasets (200K iters)
3. Fine-tune on target benchmark (50K iters)

## Performance

### Total-Text (Curved Text)

| Metric | TextDragon | Mask TextSpotter v2 | FOTS |
|--------|------------|---------------------|------|
| **Precision** | 86.2% | 82.8% | 75.6% |
| **Recall** | 78.5% | 75.9% | 63.2% |
| **F1-Score** | 82.2% | 79.2% | 68.9% |

**+13% F1 improvement over FOTS** on curved text.

### CTW1500 (Curved Text)

| Metric | Score |
|--------|-------|
| **Precision** | 85.8% |
| **Recall** | 77.3% |
| **F1-Score** | 81.4% |

State-of-the-art on CTW1500 at time of publication.

### ICDAR 2015 (General Scene Text)

| Metric | Score |
|--------|-------|
| **Precision** | 92.6% |
| **Recall** | 86.4% |
| **F1-Score** | 89.4% |

Competitive with FOTS on straight text while handling curves.

### Speed

- **FPS:** ~4-5 on GPU (slower than FOTS due to quadrangle processing)
- **Bottleneck:** RoISlide + quadrangle prediction

## Code Example

### Using TextDragon

```python
import torch
from textdragon import TextDragonModel

# Load model
model = TextDragonModel(
    backbone='resnet50',
    num_quads=20,  # max quadrangles per text instance
    recognition_hidden=256
)
model.load_state_dict(torch.load('textdragon.pth'))
model.eval()

# Prepare image
from PIL import Image
import torchvision.transforms as transforms

image = Image.open('curved_text.jpg').convert('RGB')
transform = transforms.Compose([
    transforms.Resize((640, 640)),
    transforms.ToTensor(),
    transforms.Normalize(mean=[0.485, 0.456, 0.406],
                        std=[0.229, 0.224, 0.225])
])
image_tensor = transform(image).unsqueeze(0)

# Inference
with torch.no_grad():
    predictions = model(image_tensor)

# Parse results
quad_sequences = predictions['quadrangles']  # (N, K, 8) for N texts, K quads
texts = predictions['texts']                 # (N) recognized strings
scores = predictions['scores']               # (N) confidence scores

for quads, text, score in zip(quad_sequences, texts, scores):
    print(f"Text: {text}, Score: {score:.2f}")
    print(f"Quad sequence: {quads.shape}")
```

### Visualizing Curved Text Paths

```python
import cv2
import numpy as np

# Draw quadrangle sequences
image_np = cv2.imread('curved_text.jpg')
for quad_seq, text in zip(quad_sequences, texts):
    # Draw each quadrangle
    for quad in quad_seq:
        pts = quad.reshape(4, 2).astype(np.int32)
        cv2.polylines(image_np, [pts], True, (0, 255, 0), 2)

    # Draw text label
    center = quad_seq[0][:2].astype(np.int32)
    cv2.putText(image_np, text, tuple(center),
                cv2.FONT_HERSHEY_SIMPLEX, 0.7, (0, 0, 255), 2)

cv2.imwrite('textdragon_result.jpg', image_np)
```

## Strengths

- **Handles curved text:** RoISlide naturally processes arbitrary curves
- **State-of-the-art on curved benchmarks:** Best F1 on Total-Text, CTW1500 (2019)
- **Differentiable:** End-to-end trainable with gradient flow
- **No character segmentation:** CTC-based recognition avoids character-level labels
- **Flexible representation:** Quadrangle sequences adapt to any shape
- **Competitive on straight text:** Maintains accuracy on non-curved text
- **Explicit curve modeling:** Quadrangles provide interpretable shape representation

## Weaknesses

- **Slow inference:** 4-5 FPS, slower than FOTS (7-10 FPS)
- **Complex detection:** Predicting quadrangle sequences is more involved than boxes
- **Post-processing:** Linking quadrangles into text instances requires tuning
- **Memory intensive:** Storing multiple quadrangles per text increases overhead
- **Fixed quad count:** Pre-defined maximum quadrangles may limit very long text
- **Training complexity:** Multi-task loss requires careful balancing
- **Limited adoption:** Less widely used than FOTS or Mask TextSpotter

## Best For

- **Curved text applications:** Product labels, signs on cylinders, artistic text
- **Circular text:** Logos, stamps, curved banners
- **Extreme curvature:** Text following tight curves or circles
- **High-accuracy curved text:** When curved text accuracy is critical
- **Research baseline:** Standard curved text spotter for comparisons
- **Scene text in the wild:** Natural images with arbitrary text shapes

## Comparison with Other Methods

| Method | Straight Text | Curved Text | Speed | Key Feature |
|--------|---------------|-------------|-------|-------------|
| **FOTS** | Excellent | Poor | 7-10 FPS | RoIRotate (rotation only) |
| **TextDragon** | Excellent | Excellent | 4-5 FPS | RoISlide (curves) |
| **Mask TextSpotter** | Excellent | Good | 3-5 FPS | Character segmentation |

TextDragon offers the best curved text performance at moderate speed.

## Impact and Follow-up Work

TextDragon's RoISlide inspired subsequent curved text methods:

**Direct Influence:**
- **ABCNet (2020):** Bezier curve representation (more efficient than quads)
- **PCR (2021):** Polynomial curve regression
- **SPTS (2022):** Spline-based text spotting

**Key Contribution:**
- Demonstrated viability of differentiable curved RoI operations
- Established quadrangle representation for arbitrary shapes
- Proved curved text spotting can match straight text accuracy

## See Also

- [End-to-End Scene Text Overview](overview.md) — Text spotting approaches
- [FOTS](fots.md) — RoIRotate for rotated text
- [Mask TextSpotter](mask-textspotter.md) — Character segmentation approach
- [Total-Text Dataset](https://github.com/cs-chan/Total-Text-Dataset) — Curved text benchmark
- [CTW1500](https://github.com/Yuliang-Liu/Curve-Text-Detector) — Curved text benchmark

## Sources

- [TextDragon Paper (ICCV 2019)](https://openaccess.thecvf.com/content_ICCV_2019/papers/Feng_TextDragon_An_End-to-End_Framework_for_Arbitrary_Shaped_Text_Spotting_ICCV_2019_paper.pdf)
- [TextDragon on Papers with Code](https://paperswithcode.com/paper/textdragon-an-end-to-end-framework-for)
- [Semantic Scholar - TextDragon](https://www.semanticscholar.org/paper/TextDragon:-An-End-to-End-Framework-for-Arbitrary-Feng-He/6b8993ad751885096166bb35753044d68a7ffe18)
