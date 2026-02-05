# TextBoxes / TextBoxes++

> SSD-based text detection with aspect-ratio-aware default boxes — adapting object detection for text.

## Metadata

| Property | Value |
|----------|-------|
| **Developer** | Liao et al. (Huazhong University of Science and Technology) |
| **Papers** | "TextBoxes: A Fast Text Detector with a Single Deep Neural Network" (AAAI 2017)<br>"TextBoxes++: A Single-Shot Oriented Scene Text Detector" (TIP 2018) |
| **GitHub** | MhLiao/TextBoxes<br>MhLiao/TextBoxes_plusplus |
| **License** | Not specified (research code) |
| **Framework** | Caffe (original) |

## Overview

TextBoxes adapts the SSD (Single Shot MultiBox Detector) object detection framework for text detection. The key insight is that text has very different aspect ratios compared to general objects — text regions are typically long and narrow. TextBoxes modifies SSD's default (anchor) boxes to be elongated (1:1, 2:1, 3:1, 5:1, 7:1, 10:1 ratios) and uses 1×5 convolutional filters (instead of 3×3) to better capture horizontal text features. TextBoxes++ extends this to detect oriented text by predicting quadrilateral coordinates.

## Architecture

```
Input Image (e.g. 300×300 or larger)
        |
        v
    VGG-16 Backbone
        |
        v
+-------+-------+-------+-------+-------+-------+
| conv4_3| conv7 | conv8_2| conv9_2|conv10_2|conv11_2|
+-------+-------+-------+-------+-------+-------+
   |       |       |        |        |        |
   v       v       v        v        v        v
Text-Box Layers (6 prediction layers at different scales)

For each layer, generate default boxes with text-like aspect ratios:
┌─────────────┐  ┌──────────────────┐  ┌────────────────────────┐
│   1:1       │  │      2:1         │  │         5:1            │
│   □         │  │      ▬           │  │         ▬▬▬            │
└─────────────┘  └──────────────────┘  └────────────────────────┘

Standard SSD anchors:     TextBoxes anchors:
{1:1, 2:1, 1:2, 3:1}     {1:1, 2:1, 3:1, 5:1, 7:1, 10:1}
                          (elongated for text)

        |
        v
For each default box:
  • Classification score (text / non-text)
  • Bounding box offsets (Δx, Δy, Δw, Δh)
        |
        v
    Non-Maximum Suppression (NMS)
        |
        v
   Final Text Boxes
```

## TextBoxes vs TextBoxes++ Comparison

**TextBoxes (Horizontal):**
```
Predicts axis-aligned rectangles (4 values):
(x, y, w, h)

┌─────────────────────────┐
│   RESTAURANT            │  ← Horizontal box
└─────────────────────────┘
```

**TextBoxes++ (Oriented):**
```
Predicts quadrilaterals (8 values):
(x1, y1, x2, y2, x3, y3, x4, y4)

    (x1,y1)────────────(x2,y2)
          ╱            ╱
         ╱ RESTAURANT ╱  ← Oriented quadrilateral
        ╱            ╱
(x4,y4)────────────(x3,y3)
```

TextBoxes outputs 4 coordinates for horizontal bounding boxes. TextBoxes++ outputs 8 coordinates (4 corner points) to handle arbitrary orientations.

## Key Modifications from SSD

| Component | Standard SSD | TextBoxes |
|-----------|-------------|-----------|
| **Anchor ratios** | 1:1, 2:1, 3:1, 1:2, 1:3 | 1:1, 2:1, 3:1, 5:1, 7:1, 10:1 |
| **Conv filters** | 3×3 | 1×5 (text-oriented) |
| **Output** | Class + 4 box coords | Class + 4/8 coords |
| **NMS** | Standard | Text-specific |
| **Number of default boxes** | 4-6 per location | 6-12 per location |
| **Use case** | General objects | Text regions |

**1×5 Convolutional Filters:**
```
Standard 3×3:        TextBoxes 1×5:
┌───┬───┬───┐        ┌───┬───┬───┬───┬───┐
│ • │ • │ • │        │ • │ • │ • │ • │ • │
├───┼───┼───┤        └───┴───┴───┴───┴───┘
│ • │ • │ • │        Better for horizontal
├───┼───┼───┤        text feature extraction
│ • │ • │ • │
└───┴───┴───┘
```

## Training

**Pre-training:** SynthText dataset (800,000 synthetic images)

**Fine-tuning:** ICDAR datasets (real images)

**Multi-task Loss:**
```
L = L_classification + α × L_localization

L_classification: Softmax loss (text vs background)
L_localization: Smooth L1 loss for box regression

α: weight balancing term (typically 1.0)
```

**Data Augmentation:**
- Random cropping
- Color distortion
- Horizontal flipping
- Scale variations

**Optimization:**
- SGD with momentum
- Learning rate: 10^-3, decay at iterations
- Batch size: 32
- Hard negative mining (3:1 negative:positive ratio)

## Performance

**ICDAR 2013 (Focused Scene Text):**
```
Method           Precision   Recall   F1-Score
TextBoxes        85.5%       87.0%    86.2%
```

**ICDAR 2015 (Incidental Scene Text):**
```
Method           Precision   Recall   F1-Score
TextBoxes        88.3%       68.2%    77.0%
TextBoxes++      87.2%       77.9%    82.3%
```

**ICDAR 2017 MLT (Multi-Lingual):**
```
Method           Precision   Recall   F1-Score
TextBoxes++      ~75%        ~65%     ~70%
```

**Speed:**
- TextBoxes: ~10 FPS on 720p images (GPU)
- TextBoxes++: ~8 FPS (slightly slower due to quadrilateral output)

The performance gap between TextBoxes and TextBoxes++ on ICDAR 2015 demonstrates the importance of handling oriented text.

## Historical Context

TextBoxes (2017) was important as one of the first papers to show that adapting general object detectors (SSD) for text detection was viable. Prior to this, most text detection methods were built from scratch specifically for text.

**Key contribution:** Demonstrated that domain-specific modifications to proven architectures (elongated anchors, text-oriented filters) could transfer object detection advances to text detection.

**Evolution:** The same first author (Minghui Liao) later created DBNet (2019), which superseded TextBoxes. This progression from regression-based (TextBoxes) to segmentation-based (DBNet) represents the field's evolution:

```
2017: TextBoxes (anchor-based regression)
       ↓
2018: TextBoxes++ (oriented quadrilaterals)
       ↓
2019: DBNet (segmentation + differentiable binarization)
       ↓
Modern methods (segmentation dominates)
```

TextBoxes established that single-shot detection could work for text, but its anchor-based approach has been largely superseded by segmentation methods that better handle text's variable geometry.

## Strengths

- **Simple adaptation:** Leverages proven SSD framework with minimal modifications
- **Fast single-shot detection:** Real-time capable without multi-stage processing
- **Multi-scale handling:** Detects text at different sizes via feature pyramid
- **Oriented text (++):** TextBoxes++ handles rotated text with quadrilaterals
- **End-to-end trainable:** No separate region proposal stage
- **Well-motivated design:** Aspect ratio modification directly addresses text properties

## Weaknesses

- **Cannot detect curved text:** Even TextBoxes++ is limited to straight text (quadrilaterals)
- **Caffe framework outdated:** Original implementation difficult to use in modern workflows
- **Accuracy below modern methods:** Segmentation-based approaches (DBNet, CRAFT) outperform
- **Fixed anchor ratios:** May not suit all text instances (very short words, extreme ratios)
- **NMS struggles with dense text:** Overlapping text instances may be suppressed incorrectly
- **No end-to-end recognition:** Detection only, requires separate recognition stage

## Best For

- **Historical reference:** Understanding evolution of text detection methods
- **Educational purposes:** Learning how object detection adapts to domain-specific tasks
- **Horizontal text detection:** Scenarios where text is mostly horizontal and speed matters
- **SSD-based pipelines:** Environments where SSD infrastructure already exists
- **Baseline comparisons:** Evaluating improvements over anchor-based methods

**Not recommended for:**
- Production systems (use DBNet, CRAFT, or modern alternatives)
- Curved text detection (use specialized methods)
- New projects (framework and accuracy limitations)

## See Also

- [Overview](overview.md) — Scene text detection overview
- [EAST](east.md) — Another influential regression-based detector
- [DBNet](dbnet.md) — Successor by same first author (segmentation-based)
- [CRAFT](craft.md) — Segmentation-based alternative
- [SegLink](seglink.md) — Another SSD-based text detector
