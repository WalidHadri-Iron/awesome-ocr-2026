# DBNet / DB++

> Real-time scene text detection with differentiable binarization — making thresholding learnable.

| | |
|---|---|
| **Developer** | Liao et al. (Huazhong University of Science and Technology) |
| **Paper** | "Real-time Scene Text Detection with Differentiable Binarization" (AAAI 2020) |
| **DB++ Paper** | "Real-Time Scene Text Detection with Differentiable Binarization and Adaptive Scale Fusion" (TPAMI 2022) |
| **GitHub** | [MhLiao/DB](https://github.com/MhLiao/DB) (PyTorch) |
| **License** | Apache 2.0 |
| **Framework** | PyTorch |

## Overview

DBNet is a segmentation-based text detector that introduces a key innovation: differentiable binarization. Traditional segmentation methods produce probability maps that must be binarized using a fixed threshold, which is non-differentiable and cannot be learned. DBNet solves this by proposing a differentiable binarization function that approximates the step function, allowing the entire pipeline to be trained end-to-end.

This simple but powerful idea makes DBNet both accurate and fast, achieving real-time performance while maintaining high detection quality. DBNet is the default detector in PaddleOCR and many production OCR systems due to its excellent speed-accuracy trade-off.

## Architecture

```
Input Image (H x W x 3)
     |
     v
Backbone (ResNet-18/50)
     |
     +---> Conv2 (1/4 scale)  ----+
     |                             |
     +---> Conv3 (1/8 scale)  -----+----> FPN
     |                             |     (Multi-scale Fusion)
     +---> Conv4 (1/16 scale) -----+          |
     |                             |          |
     +---> Conv5 (1/32 scale) -----+          v
                                         Feature Map
                                         (H/4 x W/4)
                                              |
                    +-------------------------+-------------------------+
                    |                                                   |
                    v                                                   v
            Probability Map Head                              Threshold Map Head
            (Conv + 1x1 Conv)                                 (Conv + 1x1 Conv)
                    |                                                   |
                    v                                                   v
            Probability Map P                                  Threshold Map T
            (H/4 x W/4 x 1)                                    (H/4 x W/4 x 1)
                    |                                                   |
                    +-------------------------+-------------------------+
                                              |
                                              v
                                  Differentiable Binarization
                                  B = 1 / (1 + exp(-k*(P-T)))
                                              |
                                              v
                                    Approximate Binary Map B
                                        (H/4 x W/4 x 1)
                                              |
                                              v
                                      Post-processing
                                  (Contour finding + filtering)
                                              |
                                              v
                                    Detected Text Polygons/Boxes
```

## Differentiable Binarization

The core innovation of DBNet is replacing the standard non-differentiable binarization with a learnable approximation.

**Standard Binarization (Non-differentiable):**

```
B(x,y) = { 1  if P(x,y) >= t
         { 0  otherwise
```

This is a step function and cannot be optimized via gradient descent.

**Differentiable Binarization (DB):**

```
B_hat(x,y) = 1 / (1 + exp(-k * (P(x,y) - T(x,y))))
```

Where:
- `P(x,y)` is the probability map (predicted by network)
- `T(x,y)` is the threshold map (predicted by network)
- `k` is the amplification factor (typically 50)
- `B_hat(x,y)` is the approximate binary map

This is a sigmoid-based approximation of the step function. When k is large, it closely approximates a step function but remains differentiable.

**Visualization:**

```
Probability Map P          Threshold Map T          Binary Map B
┌─────────────┐           ┌─────────────┐          ┌─────────────┐
│ 0.2 0.8 0.9 │           │ 0.5 0.5 0.5 │          │ 0.0 1.0 1.0 │
│ 0.7 0.9 0.8 │     +     │ 0.5 0.3 0.5 │    -->   │ 1.0 1.0 1.0 │
│ 0.3 0.4 0.6 │           │ 0.5 0.5 0.5 │          │ 0.0 0.0 1.0 │
└─────────────┘           └─────────────┘          └─────────────┘
                                                    (k=50, sigmoid)

The network learns both what is text (P) and where the threshold should be (T).
Adaptive thresholding without hand-crafted rules.
```

## DB++ Improvements

DB++ (TPAMI 2022) extends the original DBNet with two key enhancements:

**1. Adaptive Scale Fusion (ASF) Module**

Traditional FPN uses fixed weights to combine multi-scale features. ASF learns to weight different scales adaptively:

```
ASF Module:
  - Each FPN level has a learnable weight
  - Weights are dynamically computed based on feature statistics
  - Better fusion for texts of varying scales
  - Improves detection of both large and small text instances
```

**2. Deformable Convolutions**

Replaces some standard convolutions in the backbone with deformable convolutions:
- Better at handling irregular text shapes
- Learns spatial offsets to adapt receptive fields
- Particularly helpful for curved and rotated text

**Performance Impact:**
- +1-2 F1 points on curved text benchmarks (Total-Text, CTW1500)
- Slightly slower (10-15% speed reduction)
- Same basic architecture, drop-in replacement for DB

## Training

**Pre-training:**
- SynthText dataset (800K synthetic images)
- 100K-200K iterations
- Warm-up learning rate schedule

**Fine-tuning:**
- Target dataset (ICDAR 2015, Total-Text, etc.)
- Lower learning rate
- 50K-100K iterations

**Loss Function:**

```
L_total = L_prob + α * L_thresh + β * L_binary

Where:
- L_prob: Binary cross-entropy on probability map
- L_thresh: L1 loss on threshold map
- L_binary: Binary cross-entropy on approximate binary map
- α = 1.0, β = 10 (typical values)
```

**Label Generation:**

```
Original Polygon → Shrink by offset D → Probability Map Label
                                          (1 inside, 0 outside)
                → Expand by offset D' → Threshold Supervision Region
                                          (only supervise this area)

D = A * (1 - r²) / L
Where A = polygon area, L = perimeter, r = shrink ratio (0.4)
```

This shrinking creates a margin around text boundaries where the threshold is learned, improving robustness to annotation noise.

## Performance

**ICDAR 2015 (Incidental Scene Text):**

| Model | Backbone | Precision | Recall | F1 | FPS (1080Ti) |
|-------|----------|-----------|--------|----|----|
| DB | ResNet-18 | 88.1 | 85.5 | 86.8 | 48 |
| DB | ResNet-50 | 91.8 | 83.2 | 87.3 | 32 |
| DB++ | ResNet-50 | 90.9 | 83.9 | 87.3 | 28 |

**Total-Text (Curved Text):**

| Model | Backbone | Precision | Recall | F1 |
|-------|----------|-----------|--------|----|
| DB | ResNet-50 | 87.1 | 82.5 | 84.7 |
| DB++ | ResNet-50 | 88.9 | 84.8 | 86.8 |

**MSRA-TD500 (Long Multi-lingual Text):**

| Model | Backbone | Precision | Recall | F1 |
|-------|----------|-----------|--------|----|
| DB | ResNet-50 | 91.5 | 79.2 | 84.9 |
| DB++ | ResNet-50 | 90.4 | 82.0 | 86.0 |

**Key Observations:**
- ResNet-18 achieves near-50 FPS with competitive accuracy (ideal for real-time)
- ResNet-50 provides best F1 scores
- DB++ shows clear gains on curved text (Total-Text: +2.1 F1)
- All variants maintain real-time or near-real-time performance

## Code Example

DBNet is the default detector in PaddleOCR:

```python
from paddleocr import PaddleOCR

# Initialize PaddleOCR (uses DB-based detector by default)
ocr = PaddleOCR(det_model_dir='ch_PP-OCRv4_det', use_angle_cls=True)

# Detect and recognize text
result = ocr.ocr('image.jpg')

# Parse results
for line in result[0]:
    box, (text, conf) = line
    print(f"{text} ({conf:.2f})")

# Detection only (no recognition)
ocr = PaddleOCR(rec=False)
result = ocr.ocr('image.jpg', det=True, rec=False)
for box in result[0]:
    print(f"Box: {box}")
```

**Using Original DB Implementation:**

```python
import torch
from models import build_model
from utils import load_checkpoint

# Load model
config = {'backbone': 'resnet50', 'neck': 'FPN', 'head': 'DBHead'}
model = build_model(config)
load_checkpoint(model, 'db_resnet50.pth')
model.eval()

# Inference
with torch.no_grad():
    image = preprocess('image.jpg')  # Resize, normalize
    prob_map, thresh_map, binary_map = model(image)

# Post-processing
from post_processing import get_boxes
boxes = get_boxes(binary_map, min_area=300, min_score=0.7)
```

## Strengths

**1. Real-time Performance**
- 30-50 FPS on modern GPUs with ResNet-18/50
- Suitable for video processing and interactive applications
- Lightweight backbone options available

**2. Learnable Threshold**
- No hand-crafted binarization rules
- Adapts to different text characteristics
- Robust to varying contrast and lighting

**3. Arbitrary Shape Text**
- Produces pixel-level segmentation
- Can detect curved, rotated, and irregular text
- Post-processing extracts polygons or rotated boxes

**4. Wide Adoption**
- Default detector in PaddleOCR (millions of downloads)
- Well-tested in production environments
- Extensive community support and implementations

**5. Simple Post-processing**
- Standard OpenCV contour finding
- Minimal hyperparameter tuning
- Fast and deterministic

**6. Good Generalization**
- Pre-training on SynthText transfers well
- Competitive on multiple benchmarks (scene, curved, document)
- Robust to domain shifts

## Weaknesses

**1. Dense Text Challenges**
- May merge adjacent text instances in very dense layouts
- Post-processing can struggle to separate touching characters
- Not optimal for extremely crowded scenes

**2. Post-processing Still Required**
- Segmentation map must be converted to polygons
- Requires threshold tuning (min_area, min_score)
- Multi-stage pipeline (not fully end-to-end)

**3. Performance Drops on Highly Curved Text**
- While better than anchor-based methods, specialized techniques (e.g., TextSnake) handle extreme curvature better
- ASF in DB++ helps but doesn't fully solve this

**4. Memory Usage**
- Full-resolution feature maps (H/4 x W/4) can be memory-intensive
- Large images may require tiling or downsampling
- FPN multi-scale fusion adds overhead

**5. Limited Small Text Detection**
- Downsampling (stride 4) loses fine details
- Very small text (< 10 pixels) may be missed
- Trade-off between speed and resolution

## Best For

**Production OCR Pipelines**
- Proven reliability and speed
- Easy integration (PaddleOCR, OpenCV)
- Good balance of accuracy and latency

**General Scene Text Detection**
- Shop signs, street text, natural images
- Varying fonts, sizes, and orientations
- Real-world incidental text

**Document Text Detection**
- Forms, receipts, ID cards
- Structured and semi-structured layouts
- Multi-lingual documents

**Mobile and Edge Deployment**
- Lightweight ResNet-18 variant runs on mobile GPUs
- ONNX/TensorRT conversion supported
- Low memory footprint with optimizations

**Video Text Detection**
- Real-time processing requirements
- Temporal consistency with tracking
- Live camera feeds

## See Also

- [Scene Text Detection Overview](overview.md) — Survey of detection methods
- [CRAFT](craft.md) — Character-level segmentation detector
- [PSENet](psenet.md) — Progressive scale expansion for arbitrary shapes
- [PaddleOCR](../../deep-learning/cnn-attention/paddleocr.md) — Production system using DB
