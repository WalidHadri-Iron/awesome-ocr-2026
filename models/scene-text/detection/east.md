# EAST

> An efficient and accurate scene text detector — one of the first end-to-end text detection pipelines without region proposals.

## Metadata

| Property | Value |
|----------|-------|
| Developer | Zhou et al. (Megvii / Face++) |
| Paper | "EAST: An Efficient and Accurate Scene Text Detector" (CVPR 2017) |
| GitHub | argman/EAST (TensorFlow original) |
| License | GPL-3.0 |
| Framework | TensorFlow (original), OpenCV DNN (built-in) |

## Overview

EAST was groundbreaking when published in 2017. It eliminated complex multi-stage pipelines (candidate aggregation, word partitioning, non-maximal suppression of connected components) and replaced them with a single neural network that directly predicts text regions. The key innovation was a fully convolutional network with two output branches: a score map and a geometry map (either rotated boxes or quadrilaterals). Combined with locality-aware NMS, this produces fast and accurate detection.

EAST is notable for being built into OpenCV's DNN module, making it accessible without requiring deep learning framework dependencies. This has made it a popular choice for practitioners seeking a simple, reliable text detection baseline.

## Architecture

```
Input Image (resizable to multiples of 32)
    |
    v
Feature Extractor (PVANet or VGG16)
    |
    +---> stem (conv1-4 or conv5)
    |
    v
Feature Merging (U-Net style)
    |
    +---> Bottom-up path (extract features at multiple scales)
    |
    +---> Top-down path (merge features, unpooling + concat + conv)
    |
    v
Two Output Branches (per-pixel predictions)
    |
    +---> Score Map (1 channel)
    |       |
    |       +---> Sigmoid -> Text/Non-text probability per pixel
    |
    +---> Geometry Map (5 or 8 channels)
            |
            +---> RBOX mode: 4 distances + 1 angle = 5 channels
            |
            +---> QUAD mode: 8 coordinates (4 corners) = 8 channels
    |
    v
Locality-Aware NMS
    |
    v
Final Bounding Boxes (rotated rectangles or quadrilaterals)
```

## Geometry Modes

EAST supports two geometry output modes:

### RBOX (Rotated Box)

- **Channels**: 5
- **Representation**: For each pixel classified as text, predict:
  - 4 distances: top, bottom, left, right (from pixel to bounding box edges)
  - 1 rotation angle: θ ∈ [-π/4, π/4]
- **Use case**: Faster computation, suitable for axis-aligned or mildly rotated text

### QUAD (Quadrilateral)

- **Channels**: 8
- **Representation**: For each pixel classified as text, predict:
  - 8 coordinates: (Δx₁, Δy₁, Δx₂, Δy₂, Δx₃, Δy₃, Δx₄, Δy₄)
  - Each (Δxᵢ, Δyᵢ) is the offset from the current pixel to corner i
- **Use case**: Handles perspective distortion and arbitrary quadrilaterals

Both modes predict geometry only for pixels with positive text scores. The geometry map is normalized by the feature map stride to maintain scale consistency.

## Locality-Aware NMS

Standard NMS has O(n²) complexity when comparing all detected boxes. EAST introduces locality-aware NMS to improve efficiency:

1. **Row-by-row merging**: Since text regions are often horizontally distributed, the algorithm merges geometries row by row
2. **Iterative merging**: Repeatedly merge geometries with weighted average based on scores until no more merging occurs
3. **Threshold**: Merge if IoU between geometries exceeds threshold (typically 0.2)

This reduces computational cost while maintaining detection quality, particularly important for real-time applications.

## Training

### Datasets

- **SynthText**: 800k synthetic scene text images for pre-training
- **ICDAR 2015**: Real-world incidental scene text for fine-tuning
- **ICDAR 2013**: Horizontal scene text (for comparison)

### Loss Function

Multi-task loss combining score map and geometry predictions:

```
L = Lₛ + λ_g · Lg

where:
  Lₛ = class-balanced cross-entropy or Dice loss (score map)
  Lg = smoothed L1 loss (RBOX) or IoU loss (QUAD) for geometry
  λ_g = 1 (geometry weight)
```

**Score Loss (Dice)**: Balances positive and negative pixels, addressing class imbalance:

```
Lₛ = 1 - (2·∑ŷᵢ·yᵢ + 1) / (∑ŷᵢ + ∑yᵢ + 1)
```

**Geometry Loss (RBOX)**: Smoothed L1 loss on axis-aligned bounding box (AABB) distances + angle:

```
Lg = L_AABB + λ_θ · Lθ
   = ∑ smooth_L1(d̂ - d) + 1 - cos(θ̂ - θ)
```

**Geometry Loss (QUAD)**: Normalized smoothed L1 loss on corner coordinates:

```
Lg = (1/8) · ∑ᵢ₌₁⁴ smooth_L1(p̂ᵢ - pᵢ) / Nq

where Nq is normalization constant (shortest box side length)
```

### Training Details

- **Input size**: Resized to multiples of 32 (typically 512×512 or 640×640)
- **Optimizer**: Adam
- **Learning rate**: 1e-3 with decay
- **Batch size**: 24 (original paper)
- **Epochs**: Pre-train on SynthText, fine-tune on target dataset

## Performance

### ICDAR 2015 (Incidental Scene Text)

| Metric | VGG16 | PVANet |
|--------|-------|--------|
| Precision | 83.6% | 84.9% |
| Recall | 73.5% | 80.8% |
| F1-Score | 78.2% | 82.8% |
| FPS | 13.2 | 16.8 |

Tested on 720p images with TITAN X GPU.

### ICDAR 2013 (Focused Scene Text)

| Metric | EAST (VGG16) |
|--------|--------------|
| Precision | 92.3% |
| Recall | 74.6% |
| F1-Score | 82.7% |

### Speed-Accuracy Trade-off

- **320×320 input**: ~22 FPS, slightly lower accuracy
- **512×512 input**: ~16 FPS, balanced
- **720×720 input**: ~13 FPS, higher accuracy

## OpenCV Integration

EAST is built into OpenCV's DNN module. Pre-trained model: `frozen_east_text_detection.pb`

### Basic Usage

```python
import cv2
import numpy as np

# Load EAST model
net = cv2.dnn.readNet("frozen_east_text_detection.pb")

# Prepare input (resize to multiple of 32)
image = cv2.imread("input.jpg")
H, W = image.shape[:2]
newW, newH = 320, 320  # or 640, 640 for better accuracy

# Mean subtraction values from training
blob = cv2.dnn.blobFromImage(
    image, 1.0, (newW, newH),
    (123.68, 116.78, 103.94),  # ImageNet mean
    swapRB=True, crop=False
)

# Forward pass
net.setInput(blob)
scores, geometry = net.forward([
    "feature_fusion/Conv_7/Sigmoid",   # score map
    "feature_fusion/concat_3"           # geometry map (RBOX: 5 channels)
])

# Post-process: decode boxes from scores and geometry
# scores shape: (1, 1, H/4, W/4)
# geometry shape: (1, 5, H/4, W/4) for RBOX mode
```

### Decoding Predictions

```python
def decode_predictions(scores, geometry, scoreThresh=0.5):
    """
    Decode EAST predictions into bounding boxes.

    Args:
        scores: (1, 1, H, W) score map
        geometry: (1, 5, H, W) geometry map (RBOX mode)
        scoreThresh: minimum score threshold

    Returns:
        boxes: list of rotated rectangles
        confidences: list of confidence scores
    """
    numRows, numCols = scores.shape[2:4]
    boxes = []
    confidences = []

    for y in range(numRows):
        scoresData = scores[0, 0, y]
        xData0 = geometry[0, 0, y]  # distance to left
        xData1 = geometry[0, 1, y]  # distance to right
        xData2 = geometry[0, 2, y]  # distance to top
        xData3 = geometry[0, 3, y]  # distance to bottom
        anglesData = geometry[0, 4, y]  # rotation angle

        for x in range(numCols):
            score = scoresData[x]

            if score < scoreThresh:
                continue

            # Compute offset factor (stride = 4)
            offsetX = x * 4.0
            offsetY = y * 4.0

            # Extract rotation angle
            angle = anglesData[x]
            cos = np.cos(angle)
            sin = np.sin(angle)

            # Compute dimensions
            h = xData0[x] + xData2[x]
            w = xData1[x] + xData3[x]

            # Compute box center
            endX = offsetX + (cos * xData1[x]) + (sin * xData2[x])
            endY = offsetY - (sin * xData1[x]) + (cos * xData2[x])
            startX = endX - w
            startY = endY - h

            boxes.append((startX, startY, endX, endY, angle))
            confidences.append(score)

    return boxes, confidences
```

### Complete Pipeline

```python
# Decode predictions
boxes, confidences = decode_predictions(scores, geometry, scoreThresh=0.5)

# Apply NMS
indices = cv2.dnn.NMSBoxesRotated(
    boxes, confidences,
    score_threshold=0.5,
    nms_threshold=0.4
)

# Scale boxes back to original image size
rW = W / float(newW)
rH = H / float(newH)

for i in indices:
    box = boxes[i]
    startX = int(box[0] * rW)
    startY = int(box[1] * rH)
    endX = int(box[2] * rW)
    endY = int(box[3] * rH)

    cv2.rectangle(image, (startX, startY), (endX, endY), (0, 255, 0), 2)

cv2.imwrite("output.jpg", image)
```

## Strengths

- **Simple architecture**: Single-stage network, easy to understand and implement
- **Fast inference**: 13-22 FPS on GPU, suitable for real-time applications
- **Built into OpenCV**: No deep learning framework dependencies for deployment
- **Handles rotated text**: RBOX mode naturally handles arbitrary rotation
- **Pioneering work**: One of the first successful end-to-end text detectors
- **Open source**: Reference implementation and pre-trained models available
- **Flexible geometry**: Choice between RBOX (fast) and QUAD (accurate for perspective)

## Weaknesses

- **Quadrilateral limitation**: Cannot detect curved or irregularly shaped text
- **Below modern accuracy**: 2017-era performance; newer methods (DBNet, CRAFT) surpass it
- **Heavy backbone**: VGG16 is parameter-intensive; PVANet helps but not widely used
- **NMS sensitivity**: Can miss closely spaced text or merge adjacent words incorrectly
- **No polygon output**: Restricted to quadrilaterals; cannot handle arbitrary shapes
- **Input size constraints**: Must resize to multiples of 32, may distort aspect ratio
- **Limited language support**: Trained primarily on English datasets

## Best For

- **Quick prototyping with OpenCV**: Built-in model eliminates setup complexity
- **Rotated text in constrained environments**: Signs, documents, labels with rotation
- **Educational purposes**: Simple architecture ideal for learning text detection
- **Real-time applications**: When speed matters more than state-of-the-art accuracy
- **Baseline comparison**: Standard benchmark for evaluating newer methods
- **Embedded systems**: OpenCV DNN module enables deployment without TensorFlow/PyTorch

## Historical Context

EAST was published at CVPR 2017 during a pivotal moment in scene text detection. Prior methods relied on multi-stage pipelines:

1. **Candidate generation**: Sliding windows, MSER, or region proposals
2. **Text/non-text classification**: SVM or shallow CNN
3. **Bounding box regression**: Refine proposals
4. **Word partitioning**: Group characters into words
5. **Non-maximal suppression**: Remove duplicates

EAST collapsed this into a single forward pass. The architecture demonstrated that:

- **Direct prediction** of text regions is viable (no region proposals needed)
- **Per-pixel geometry** provides accurate localization without anchor boxes
- **Feature merging** (U-Net style) captures multi-scale text effectively

This insight influenced subsequent work:

- **PixelLink** (2018): Per-pixel link prediction for irregular text
- **CRAFT** (2019): Character-level attention for fine-grained detection
- **DBNet** (2020): Differentiable binarization for even faster inference
- **PAN** (2019): Pixel aggregation network for arbitrary shapes

EAST remains relevant as a simple, effective baseline and is widely used in production systems via OpenCV.

## See Also

- [Overview](overview.md) — Introduction to scene text detection
- [DBNet](dbnet.md) — Real-time text detector with differentiable binarization
- [TextBoxes](textboxes.md) — SSD-based approach to scene text detection
- [CRAFT](craft.md) — Character-level detection with region affinity
