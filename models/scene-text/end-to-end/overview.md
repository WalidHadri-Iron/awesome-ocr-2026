# End-to-End Scene Text

> Joint detection and recognition in a single unified model — from detection-then-recognition pipelines to fully integrated systems.

| Property | Value |
|----------|-------|
| **Task** | End-to-End Scene Text Spotting |
| **Components** | Text Detection + Text Recognition + Unified Training |
| **Key Datasets** | ICDAR 2015 (E2E), Total-Text (E2E), COCO-Text, ArT |
| **State of the Art** | 85%+ F1-score on ICDAR 2015 E2E |

## Overview

End-to-end scene text recognition, also called "text spotting," combines text detection and recognition into a single unified system. Instead of using separate models for locating text regions and recognizing character sequences, end-to-end methods jointly optimize both tasks, often sharing features between detection and recognition heads. This integrated approach can improve both speed and accuracy by allowing the two tasks to inform each other during training and inference.

The evolution from two-stage pipelines (detect, then recognize) to end-to-end systems mirrors the broader trend in computer vision toward unified architectures. Early systems like TextBoxes + CRNN were completely separate. Modern end-to-end methods like FOTS, Mask TextSpotter, and TextDragon share backbone features and train jointly, leading to faster inference and better utilization of visual information.

## Pipeline Comparison

### Two-Stage Pipeline

```
Input Image
    ↓
┌─────────────────┐
│ Text Detector   │ (DBNet, CRAFT, EAST)
│ Output: Boxes   │
└────────┬────────┘
         |
         v
  Text Region Proposals
  [Box1, Box2, ..., BoxN]
         |
         v (crop each box)
┌─────────────────┐
│ Text Recognizer │ (CRNN, ASTER, ABINet)
│ Input: Crops    │
└────────┬────────┘
         |
         v
  Text Predictions
  [(Box1, "HELLO"), (Box2, "WORLD"), ...]
```

**Advantages:**
- Modular design: can upgrade detector or recognizer independently
- Well-tested components with known performance
- Flexible: mix and match best models for each task

**Disadvantages:**
- Two separate forward passes (slower)
- No feature sharing between tasks
- Detection errors propagate to recognition
- Cannot jointly optimize both tasks

### End-to-End System

```
Input Image
    ↓
┌──────────────────────────────────────┐
│ Shared Backbone (ResNet, VGG)       │
└────────┬─────────────────────────────┘
         |
         +─────────────┬────────────────+
         |             |                |
         v             v                v
    ┌────────┐   ┌─────────┐    ┌──────────┐
    │Detection│   │RoI      │    │Recognition│
    │ Head   │   │Features │    │   Head   │
    └────┬───┘   └────┬────┘    └─────┬────┘
         |            |               |
         v            v               v
    Text Boxes   RoI Features    Text Strings
         |            |               |
         +────────────┴───────────────+
                      |
                      v
           Complete Predictions
           [(Box1, "HELLO"), (Box2, "WORLD")]
```

**Advantages:**
- Single forward pass (faster)
- Shared features between detection and recognition
- Joint optimization improves both tasks
- End-to-end differentiable training

**Disadvantages:**
- More complex architecture
- Harder to debug and optimize
- Coupled components (harder to upgrade independently)
- Requires end-to-end annotated datasets

## Approaches

End-to-end text spotting methods can be categorized by how they handle the detection-recognition interface:

### 1. RoI-Based Methods

Extract region-of-interest features from detected boxes, then recognize:

```
Detection Branch → Boxes → RoI Align → Recognition Branch
```

**Representative Models:**
- **FOTS (2018):** Shared backbone, RoIRotate for rotated text
- **Mask TextSpotter v1/v2 (2018/2019):** Mask R-CNN-based
- **TextDragon (2019):** RoISlide for curved text

**Advantages:**
- Natural extension of two-stage pipeline
- RoI operations well-understood
- Handles arbitrary text shapes (rotated, curved)

**Disadvantages:**
- RoI operations can be slow
- Requires careful alignment between detection and recognition
- May lose fine-grained details during RoI pooling

### 2. Segmentation-Based Methods

Predict character segmentation masks and group into words:

```
Character Segmentation → Grouping → Per-word Recognition
```

**Representative Models:**
- **Mask TextSpotter v3 (2020):** Character-level instance segmentation
- **CharNet (2019):** Character-level detection and grouping

**Advantages:**
- Handles irregular text shapes naturally
- Character-level information aids recognition
- Flexible grouping strategies

**Disadvantages:**
- Complex post-processing for grouping
- Character annotations may be unavailable
- Slower than regression-based detection

### 3. Anchor-Free Methods

Directly predict text regions and recognize without anchors:

```
Dense Prediction → Text Regions + Character Sequences
```

**Representative Models:**
- **ABCNet (2020):** Bezier curve representation
- **PAN++ (2021):** Pixel aggregation network

**Advantages:**
- Simpler architecture (no anchor design)
- More flexible for arbitrary shapes
- Faster post-processing

**Disadvantages:**
- May struggle with dense text
- Requires careful threshold tuning

## Key Challenges

**1. Feature Sharing**

How to design shared backbone and task-specific heads:
- Too much sharing: tasks interfere with each other
- Too little sharing: no benefit over two-stage pipeline
- Solution: Multi-level feature fusion (FPN-style)

**2. Scale Variation**

Text at different scales requires different recognition strategies:
- Large text: high-resolution features
- Small text: contextual information
- Solution: Multi-scale feature pyramids, adaptive pooling

**3. Curved and Irregular Text**

Standard RoI operations assume rectangular regions:
- Curved text requires specialized operations (RoISlide, RoIRotate)
- Irregular shapes need polygon or mask representations
- Solution: Adaptive RoI operations, segmentation-based approaches

**4. Training Data**

End-to-end training requires both detection and recognition annotations:
- Many datasets have only detection or recognition labels
- Solution: Weak supervision, synthetic data augmentation

**5. Joint Optimization**

Balancing detection and recognition losses:
```
L_total = λ_det * L_detection + λ_rec * L_recognition

Typical values: λ_det = 1.0, λ_rec = 1.0
```
Finding optimal weights is non-trivial.

## Evaluation Metrics

End-to-end text spotting is evaluated holistically:

**End-to-End Recognition Accuracy:**
```
Precision = (Correctly detected AND recognized) / (All detected)
Recall = (Correctly detected AND recognized) / (All ground truth)
F1-Score = 2 * (Precision * Recall) / (Precision + Recall)
```

**Matching Criteria:**
- Detection: IoU > 0.5 (box overlap threshold)
- Recognition: Edit distance or exact match
- Combined: Both detection and recognition must be correct

**Example:**
```
Ground truth: "HELLO" at Box1
Prediction: "HELLO" at Box1' (IoU = 0.7)
→ Correct (both detection and recognition succeed)

Prediction: "HELO" at Box1' (IoU = 0.7)
→ Incorrect (detection correct, recognition wrong)

Prediction: "HELLO" at Box2 (IoU = 0.3)
→ Incorrect (detection wrong, recognition irrelevant)
```

## Performance Benchmarks

### ICDAR 2015 End-to-End

| Model | Year | Precision | Recall | F1 | FPS |
|-------|------|-----------|--------|----|----|
| FOTS | 2018 | 91.0% | 85.2% | 88.0% | 7.4 |
| Mask TextSpotter v2 | 2019 | 92.9% | 87.5% | 90.1% | 3.8 |
| TextDragon | 2019 | 92.6% | 86.4% | 89.4% | 4.5 |
| ABCNet | 2020 | 90.2% | 78.1% | 83.7% | 10.0 |

### Total-Text End-to-End (Curved Text)

| Model | Year | Precision | Recall | F1 |
|-------|------|-----------|--------|-----|
| FOTS | 2018 | 75.6% | 63.2% | 68.9% |
| Mask TextSpotter v2 | 2019 | 82.8% | 75.9% | 79.2% |
| TextDragon | 2019 | 86.2% | 78.5% | 82.2% |

**Observations:**
- End-to-end performance significantly lower than detection-only or recognition-only
- Curved text benchmarks show larger performance gaps
- Trade-off between speed and accuracy persists

## Key Datasets

| Dataset | Images | Annotations | Characteristics |
|---------|--------|-------------|-----------------|
| **ICDAR 2015 (E2E)** | 1,500 | Word-level boxes + text | Incidental scene text, rotated |
| **Total-Text (E2E)** | 1,555 | Polygon + text | Curved and multi-oriented text |
| **COCO-Text** | 63,686 | Box + text | Large-scale, diverse scenes |
| **ArT** | 10,166 | Polygon + text | Arbitrary-shaped text (curved, rotated) |

## End-to-End Models

| Model | Approach | Key Feature | Best For |
|-------|----------|-------------|----------|
| [**FOTS**](fots.md) | RoI-based | RoIRotate, shared features | Rotated text, speed |
| [**Mask TextSpotter**](mask-textspotter.md) | Segmentation | Character segmentation | Irregular shapes |
| [**TextDragon**](textdragon.md) | RoI-based | RoISlide for curved text | Curved text, high accuracy |

## When to Use End-to-End vs Two-Stage

**Choose End-to-End when:**
- Speed is critical (single forward pass)
- Joint optimization benefits both tasks
- You have end-to-end annotated training data
- Detection and recognition tasks are tightly coupled

**Choose Two-Stage when:**
- You need modular components (easy to swap)
- Detection and recognition have different requirements
- Training data is limited for one task
- Debugging and optimization are priorities
- You want to use state-of-the-art specialized models for each task

## See Also

- [**Scene Text Detection**](../detection/overview.md) — Detection-only methods
- [**Scene Text Recognition**](../recognition/overview.md) — Recognition-only methods
- [**FOTS**](fots.md) — Fast end-to-end text spotter
- [**Mask TextSpotter**](mask-textspotter.md) — Segmentation-based spotter
- [**TextDragon**](textdragon.md) — Curved text spotter
