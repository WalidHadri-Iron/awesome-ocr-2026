# FOTS

> Fast Oriented Text Spotting with a unified network for simultaneous detection and recognition.

| Property | Value |
|----------|-------|
| **Developer** | Liu et al. (Megvii / Face++) |
| **Paper** | "FOTS: Fast Oriented Text Spotting with a Unified Network" (CVPR 2018) |
| **GitHub** | jiangxiluning/FOTS.PyTorch, xieyufei1993/FOTS (TensorFlow) |
| **License** | MIT (PyTorch), Apache 2.0 (TensorFlow) |
| **Framework** | PyTorch, TensorFlow |

## Overview

FOTS (Fast Oriented Text Spotting) was one of the first successful end-to-end text spotting systems, achieving real-time performance by unifying detection and recognition in a single network. Published in CVPR 2018, FOTS builds on the EAST detector and introduces RoIRotate, a rotation-aware RoI pooling operation that enables accurate recognition of rotated text without rectification.

The key innovation is the shared convolutional backbone that extracts features used by both detection and recognition branches. Detection predicts oriented bounding boxes using EAST-style geometry maps, and recognition uses RoIRotate to extract properly aligned features from the detected regions. This architecture achieves 7-10 FPS on challenging benchmarks while maintaining competitive accuracy, making it suitable for real-time applications.

## Architecture

```
Input Image
(H x W x 3)
    |
    v
┌────────────────────────────────────────────┐
│ SHARED BACKBONE (ResNet-50)                │
│                                            │
│  Conv1 → Pool → Conv2 → Conv3 → Conv4     │
│  ↓        ↓        ↓        ↓             │
│  Features at multiple scales              │
└───────────┬────────────────────────────────┘
            |
            +─────────────────┬──────────────────────+
            |                 |                      |
            v                 v                      v
  ┌──────────────────┐  ┌────────────────┐  ┌──────────────────┐
  │ DETECTION BRANCH │  │ RoI Features   │  │ RECOGNITION      │
  │                  │  │                │  │ BRANCH           │
  │ FPN-like merge   │  │ RoIRotate      │  │                  │
  │ ↓                │  │ operation      │  │ LSTM decoder     │
  │ Score Map        │  │ ↓              │  │ ↓                │
  │ Geometry Map     │  │ Aligned        │  │ CTC loss         │
  │ (RBOX)           │  │ Features       │  │                  │
  └────────┬─────────┘  └────────┬───────┘  └────────┬─────────┘
           |                     |                    |
           v                     v                    v
    Oriented Boxes          RoI Features          Text Strings
    (x, y, w, h, θ)         (7 x W' x 128)        "HELLO"
           |                     |                    |
           +─────────────────────+────────────────────+
                                 |
                                 v
                    End-to-End Predictions
                    [(Box1, "HELLO"), (Box2, "WORLD")]
```

## Key Components

### 1. Shared Feature Extractor

ResNet-50 backbone with FPN-style feature merging:

```
ResNet-50 Stages:
  Conv1: H/2  x W/2  x 64
  Conv2: H/4  x W/4  x 256   ──┐
  Conv3: H/8  x W/8  x 512   ──┼─→ FPN Merge
  Conv4: H/16 x W/16 x 1024  ──┘
                                ↓
                        Merged Features
                        (H/4 x W/4 x 128)
```

Features are shared between detection and recognition, enabling efficient inference.

### 2. Detection Branch (EAST-based)

Predicts score map and geometry map for oriented text boxes:

```
Merged Features
    ↓
Conv layers (3x3, stride 1)
    ↓
Output Heads:
  ├─ Score Map (H/4 x W/4 x 1)
  │  → Text/non-text probability per pixel
  │
  └─ Geometry Map (H/4 x W/4 x 5)
     → (top, bottom, left, right, θ) per pixel
        where θ ∈ [-π/4, π/4]
```

**RBOX Representation:**
Each text pixel predicts:
- 4 distances to box edges (top, bottom, left, right)
- 1 rotation angle θ

This compact representation handles rotated text efficiently.

### 3. RoIRotate: Rotation-Aware RoI Pooling

Standard RoI pooling assumes axis-aligned rectangles. RoIRotate handles rotated boxes:

```
Detection Output: Oriented Box (x, y, w, h, θ)

RoIRotate Process:
1. Compute rotation matrix R(θ)
2. Define sampling grid within rotated box
3. Apply affine transformation to sample features
4. Bilinear interpolation from feature map
5. Output: Fixed-size rotated RoI features (7 x W' x C)

Result: Properly aligned features for recognition,
        regardless of text orientation
```

**Comparison:**

```
Standard RoIPool (misaligned):
┌───────────────┐
│    ╱TEXT╲     │  → Recognition fails
│   ╱      ╲    │     (text not horizontal)
└───────────────┘

RoIRotate (aligned):
┌──────────┐
│   TEXT   │  → Recognition succeeds
│          │     (text aligned horizontally)
└──────────┘
```

### 4. Recognition Branch

CRNN-style recognition applied to RoI features:

```
RoI Features (7 x W' x 128)
    ↓
Flatten height: (W' x 896)  # 7*128=896
    ↓
BiLSTM (256 hidden units x 2 directions)
    ↓
Linear projection (→ num_classes)
    ↓
CTC decoding
    ↓
Character sequence
```

## Training

**End-to-End Training:**

FOTS is trained jointly with multi-task loss:

```
L_total = λ_det * L_detection + λ_rec * L_recognition

L_detection = L_score + L_geometry
  L_score = Dice loss (text/non-text)
  L_geometry = IoU loss (RBOX parameters)

L_recognition = L_CTC
  CTC loss for character sequence prediction

Typical values: λ_det = 1.0, λ_rec = 1.0
```

**Training Strategy:**

1. **Pre-training (Optional):**
   - Train detection branch on SynthText
   - 100K iterations

2. **Joint Training:**
   - Train full model on ICDAR 2015 / Total-Text
   - Alternate between detection-heavy and recognition-heavy batches
   - 200K iterations

3. **Fine-tuning:**
   - Lower learning rate, fine-tune on target dataset
   - 50K iterations

**Data Augmentation:**
- Random rotation (-15° to +15°)
- Scale variation (0.5x to 2x)
- Color jittering
- Random cropping

## Performance

### ICDAR 2015 End-to-End

| Metric | FOTS | Two-Stage (EAST+CRNN) |
|--------|------|-----------------------|
| **Precision** | 91.0% | 87.3% |
| **Recall** | 85.2% | 81.6% |
| **F1-Score** | 88.0% | 84.4% |
| **FPS** | 7.4 | 5.2 |

FOTS outperforms two-stage pipeline in both accuracy and speed.

### Total-Text End-to-End (Curved Text)

| Metric | Score |
|--------|-------|
| **Precision** | 75.6% |
| **Recall** | 63.2% |
| **F1-Score** | 68.9% |

Performance drops on curved text since RoIRotate handles rotation but not curvature.

### ICDAR 2017 MLT (Multi-Lingual)

| Metric | Score |
|--------|-------|
| **Precision** | 80.5% |
| **Recall** | 74.3% |
| **F1-Score** | 77.3% |

Demonstrates generalization across languages.

### Speed Analysis

| Component | Time (ms) |
|-----------|-----------|
| Backbone | 85 |
| Detection Head | 20 |
| RoIRotate | 15 |
| Recognition | 15 |
| **Total** | **135 (7.4 FPS)** |

Shared backbone is the bottleneck; RoIRotate adds minimal overhead.

## Code Example

### Using FOTS (PyTorch)

```python
import torch
from fots import FOTSModel

# Initialize model
model = FOTSModel(
    backbone='resnet50',
    pretrained=True
)
model.load_state_dict(torch.load('fots.pth'))
model.eval()

# Prepare image
from PIL import Image
import torchvision.transforms as transforms

image = Image.open('scene_text.jpg').convert('RGB')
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
boxes = predictions['boxes']          # Oriented boxes (N x 5)
scores = predictions['scores']        # Detection scores (N)
texts = predictions['texts']          # Recognition results (N)

for box, score, text in zip(boxes, scores, texts):
    if score > 0.5:
        print(f"Box: {box}, Text: {text}, Conf: {score:.2f}")
```

### Visualizing Detections

```python
import cv2
import numpy as np

# Draw oriented boxes
image_np = cv2.imread('scene_text.jpg')
for box, text in zip(boxes, texts):
    x, y, w, h, theta = box
    rect = ((x, y), (w, h), theta * 180 / np.pi)
    box_points = cv2.boxPoints(rect).astype(np.int32)
    cv2.polylines(image_np, [box_points], True, (0, 255, 0), 2)
    cv2.putText(image_np, text, (int(x), int(y)-10),
                cv2.FONT_HERSHEY_SIMPLEX, 0.5, (0, 255, 0), 2)

cv2.imwrite('result.jpg', image_np)
```

## Strengths

- **Fast inference:** 7-10 FPS on GPU, suitable for real-time applications
- **End-to-end optimization:** Joint training improves both detection and recognition
- **Handles rotation:** RoIRotate naturally processes rotated text
- **Shared features:** Efficient feature reuse reduces computation
- **Single forward pass:** Faster than two-stage pipelines
- **Strong accuracy:** Competitive F1 scores on ICDAR benchmarks
- **Simple architecture:** Extends EAST with recognition branch

## Weaknesses

- **Cannot handle curved text:** RoIRotate assumes straight text, struggles with curvature
- **Fixed RoI size:** 7-pixel height may lose details for large text
- **CTC limitations:** No attention mechanism, assumes character independence
- **Dense text challenges:** May merge nearby text instances
- **Training complexity:** Joint optimization requires careful hyperparameter tuning
- **Detection errors propagate:** Wrong box = wrong recognition
- **Less accurate than specialized methods:** Two-stage with ASTER achieves higher recognition accuracy

## Best For

- **Real-time video processing:** Speed enables live text spotting
- **Rotated scene text:** Street signs, product labels at various angles
- **Resource-constrained scenarios:** Single model reduces memory footprint
- **Production deployments:** Proven architecture with available implementations
- **Horizontal and rotated text:** Works well when text is straight (not curved)
- **Multi-lingual applications:** Generalizes across languages
- **Baseline comparisons:** Standard end-to-end benchmark

## Historical Context and Impact

FOTS was groundbreaking in 2018:

**Before FOTS:**
- Most systems used separate detection and recognition models
- Two forward passes required, slower inference
- Limited feature sharing between tasks

**FOTS Contributions:**
- Demonstrated viability of end-to-end text spotting
- Introduced RoIRotate for rotation handling
- Achieved real-time performance with joint optimization
- Established shared backbone paradigm

**Subsequent Work:**
- **Mask TextSpotter (2018):** Character-level segmentation
- **TextDragon (2019):** Extended RoIRotate to RoISlide for curves
- **ABCNet (2020):** Bezier curve representation for arbitrary shapes

FOTS remains relevant as a fast, simple end-to-end baseline.

## See Also

- [End-to-End Scene Text Overview](overview.md) — Overview of text spotting methods
- [Mask TextSpotter](mask-textspotter.md) — Segmentation-based end-to-end
- [TextDragon](textdragon.md) — Curved text spotter with RoISlide
- [EAST](../detection/east.md) — Detection backbone used in FOTS
- [CRNN](../recognition/crnn.md) — Recognition approach used in FOTS
