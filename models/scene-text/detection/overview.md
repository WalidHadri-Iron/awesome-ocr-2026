# Scene Text Detection

> Locating text in natural images — from regression boxes to differentiable segmentation maps.

## Metadata

| Property | Value |
|----------|-------|
| **Task** | Scene Text Detection |
| **Difficulty** | Varies by scene complexity |
| **Key Datasets** | ICDAR 2015, Total-Text, CTW1500, MSRA-TD500, MLT |
| **State of the Art** | F1 > 90% on ICDAR 2015 |

## Overview

Scene text detection identifies and localizes text regions in natural images. Unlike document text detection, which operates on clean scans with predictable layouts, scene text must handle complex backgrounds, variable lighting conditions, perspective distortion, and arbitrary orientations. Text in the wild appears on signs, storefronts, license plates, product packaging, and digital displays, each presenting unique challenges for detection algorithms.

The task serves as the first stage in scene text recognition pipelines, where accurate localization directly impacts downstream recognition quality. Modern approaches must balance detection accuracy with inference speed, as many applications require real-time processing on mobile devices.

## Challenges

Scene text detection confronts several fundamental challenges that distinguish it from document analysis:

```
Horizontal text:        [ STOP ]

Rotated text:          S
                       T
                       O
                       P

Curved text:           ╭───╮
                      ╱ STOP╲
                      ╲─────╱

Occluded text:         [ ST█P ]
                            ^
                         (tree)
```

| Challenge | Description |
|-----------|-------------|
| **Complex Background** | Text overlays cluttered scenes, similar colors and textures |
| **Arbitrary Orientation** | Text appears at any angle from 0° to 360° |
| **Curved Text** | Text follows curved surfaces (bottles, circular signs) |
| **Scale Variation** | Small text (distant signs) to large text (nearby) in same image |
| **Close Text Instances** | Multiple text regions with minimal spacing |
| **Partial Occlusion** | Objects blocking portions of text |
| **Multi-language** | Different scripts with varying characteristics |

## Approaches

Scene text detection methods fall into two primary paradigms: regression-based and segmentation-based approaches. Each offers different trade-offs between speed, accuracy, and shape flexibility.

### Regression-Based Detection

Regression-based methods predict bounding boxes directly from image features using dense prediction heads. Representative models include EAST, TextBoxes, and TextBoxes++.

```
Input Image
     |
     v
┌─────────────────┐
│ Feature Extract │ (ResNet, VGG)
└────────┬────────┘
         |
         v
┌─────────────────┐
│ Dense Prediction│ (per-pixel box parameters)
└────────┬────────┘
         |
         v
┌─────────────────┐
│      NMS        │ (suppress overlapping boxes)
└────────┬────────┘
         |
         v
   Final Boxes
```

**Advantages:**
- Fast inference speed
- Simple pipeline without complex post-processing
- End-to-end differentiable training

**Disadvantages:**
- Limited to rectangular or rotated rectangular boxes
- Struggles with curved or irregular text shapes
- Difficulty separating close text instances

### Segmentation-Based Detection

Segmentation-based methods generate pixel-level predictions that classify each pixel as text or non-text. Representative models include DBNet, PSENet, and CRAFT.

```
Input Image
     |
     v
┌─────────────────┐
│ Feature Extract │ (ResNet, VGG)
└────────┬────────┘
         |
         v
┌─────────────────┐
│ Probability Map │ (per-pixel text likelihood)
└────────┬────────┘
         |
         v
┌─────────────────┐
│ Post-Processing │ (thresholding, contour extraction)
└────────┬────────┘
         |
         v
   Polygons/Boxes
```

**Advantages:**
- Handles arbitrary text shapes (curved, irregular)
- Better separation of close text instances
- Flexible polygon output

**Disadvantages:**
- Requires complex post-processing (thresholding, morphological operations)
- Slower than regression approaches
- Sensitive to threshold parameters

## Key Datasets

| Dataset | Year | Annotation Type | Images | Languages | Notes |
|---------|------|----------------|--------|-----------|-------|
| **ICDAR 2013** | 2013 | Rectangle | 462 | English | Horizontal text only |
| **ICDAR 2015** | 2015 | Quadrilateral | 1,500 | English | Incidental scene text, arbitrary orientation |
| **Total-Text** | 2017 | Polygon | 1,555 | English, Chinese | Curved and oriented text |
| **CTW1500** | 2017 | Polygon | 1,500 | Chinese, English | Long curved text |
| **MSRA-TD500** | 2012 | Rotated Rectangle | 500 | Chinese, English | Multi-oriented text lines |
| **MLT 2017** | 2017 | Quadrilateral | 18,000 | 9 languages | Multi-lingual dataset |
| **MLT 2019** | 2019 | Quadrilateral | 20,000 | 10 languages | Extended MLT 2017 |
| **ArT** | 2019 | Polygon | 10,166 | Multiple | Arbitrary-shaped text |
| **LSVT** | 2019 | Polygon | 450,000 | Chinese, English | Large-scale street view text |

## Evaluation Metrics

Scene text detection uses precision, recall, and F1-score computed at the bounding box level. Two primary evaluation protocols exist:

**IoU-Based Protocol:**
- Compute Intersection over Union (IoU) between predicted and ground truth boxes
- Typically use IoU threshold of 0.5 (prediction with IoU ≥ 0.5 is correct)
- Precision = TP / (TP + FP)
- Recall = TP / (TP + FN)
- F1 = 2 × (Precision × Recall) / (Precision + Recall)

**DetEval Protocol (ICDAR):**
- More complex matching strategy accounting for one-to-many and many-to-one matches
- Penalizes fragmented detections and multiple detections of same text
- Used in ICDAR competition challenges

## State of the Art

### ICDAR 2015 Benchmark

| Method | Year | Precision (%) | Recall (%) | F1 (%) |
|--------|------|---------------|------------|--------|
| **EAST** | 2017 | 83.6 | 73.5 | 78.2 |
| **CRAFT** | 2019 | 89.8 | 84.3 | 86.9 |
| **DBNet** | 2020 | 91.8 | 83.2 | 87.3 |
| **FCENet** | 2021 | 90.1 | 82.6 | 86.2 |
| **DBNet++** | 2022 | 90.9 | 83.9 | 87.3 |

### Total-Text Benchmark

| Method | Year | Precision (%) | Recall (%) | F1 (%) |
|--------|------|---------------|------------|--------|
| **CRAFT** | 2019 | 87.6 | 79.9 | 83.6 |
| **DBNet** | 2020 | 87.1 | 82.5 | 84.7 |
| **TextRay** | 2020 | 85.4 | 83.5 | 84.4 |
| **ABCNet** | 2020 | 88.3 | 85.0 | 86.6 |
| **FCENet** | 2021 | 88.1 | 85.5 | 86.8 |
| **DBNet++** | 2022 | 88.9 | 87.9 | 88.4 |

## Evolution Timeline

Scene text detection has evolved through distinct methodological eras:

**2015-2016: Regression Era**
- CTPN (2016): Text detection as sequence of fine-scale proposals
- EAST (2017): Direct regression to rotated rectangles
- Focus on speed and simplicity

**2017-2018: Segmentation Era**
- PixelLink (2018): Segmentation with pixel-level linking
- PSENet (2019): Progressive scale expansion for instance separation
- Emphasis on handling arbitrary shapes

**2019+: Modern Era**
- CRAFT (2019): Character-level attention and affinity maps
- DBNet (2020): Differentiable binarization for adaptive thresholding
- DBNet++ (2022): Adaptive scale fusion module
- Focus on unified frameworks balancing speed and accuracy

## Detection Models

| Model | Type | Shapes Supported | Notable Features |
|-------|------|------------------|------------------|
| [**DBNet**](dbnet.md) | Segmentation | Arbitrary | Differentiable binarization |
| [**EAST**](east.md) | Regression | Rectangles | Fast, single-stage pipeline |
| [**CRAFT**](craft.md) | Segmentation | Arbitrary | Character-level detection |
| [**PSENet**](psenet.md) | Segmentation | Arbitrary | Progressive scale expansion |
| [**TextBoxes**](textboxes.md) | Regression | Rectangles | Anchor-based detection |

## See Also

- [**Scene Text Recognition**](../recognition/overview.md) - Converting detected text regions to character sequences
- [**End-to-End Scene Text**](../end-to-end/overview.md) - Joint detection and recognition
- [**PaddleOCR**](../../deep-learning/cnn-attention/paddleocr.md) - Production-ready system with scene text detection
- [**Surya**](../../deep-learning/end-to-end/surya.md) - Modern end-to-end text detection and recognition
