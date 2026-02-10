# Total-Text

> Comprehensive curved text benchmark featuring horizontal, multi-oriented, and curved text instances with both polygon and Bezier curve annotations for precise arbitrary-shape representation.

| Property | Value |
|----------|-------|
| **Full Name** | Total-Text: A Comprehensive Dataset for Scene Text Detection and Recognition |
| **Release** | 2017 (ICDAR Workshop) |
| **Dataset Size** | 1,555 images (1,255 train, 300 test) |
| **Text Instances** | ~11,000 word-level annotations |
| **Task** | Text detection and recognition (horizontal, oriented, curved) |
| **Annotation** | Polygons and Bezier curves |
| **Paper** | ["Total-Text: A Comprehensive Dataset for Scene Text Detection and Recognition"](https://arxiv.org/abs/1710.10400) |
| **GitHub** | [cs-chan/Total-Text-Dataset](https://github.com/cs-chan/Total-Text-Dataset) |
| **Download** | [GitHub Repository](https://github.com/cs-chan/Total-Text-Dataset) |

## Overview

Total-Text introduced the first benchmark emphasizing text orientation diversity—horizontal, multi-oriented, and curved text in a single unified dataset. Released in 2017 alongside CTW1500, Total-Text distinguished itself through dual annotation formats (polygons and Bezier curves) and balanced representation of all three orientation types, making it ideal for comprehensively evaluating arbitrary-shaped text detection.

Unlike ICDAR 2015 (primarily oriented) or CTW1500 (emphasizing curved), Total-Text provides roughly equal proportions of horizontal (35%), multi-oriented (38%), and curved (27%) text. This balance ensures models cannot exploit dataset bias toward specific orientations. The word-level annotations (vs. CTW1500's line-level) align with ICDAR conventions, enabling direct method comparison across benchmarks.

The dual annotation format is Total-Text's unique contribution: polygon representations (variable-length vertex lists) capture irregular boundaries precisely, while Bezier curve representations (parametric curves) enable smooth curve modeling. Researchers can choose annotation type based on model architecture—segmentation-based methods use polygons, regression-based methods use Bezier curves.

Total-Text's 1,555 images come from diverse sources: indoor scenes (40%), outdoor urban environments (35%), product photos (15%), and artistic/poster text (10%). This diversity prevents overfitting to specific capture conditions. The benchmark's moderate size (vs. COCO-Text's 63K images) makes it computationally accessible while remaining challenging—2024 SOTA achieves 88% detection F1 and 78% end-to-end F1, leaving room for improvement.

## Dataset Statistics

**Image Distribution:**
- Train: 1,255 images
- Test: 300 images
- Resolution: Variable (typically 800×600 to 2000×1500 pixels)
- Source: Natural scenes, product photos, artistic text

**Text Instances: ~11,000 total**
- Horizontal text: ~3,850 (35%)
- Multi-oriented text: ~4,180 (38%)
- Curved text: ~2,970 (27%)
- Word-level granularity (not character or line)

**Annotation Formats (Dual):**
1. **Polygons:** Variable-length vertex lists (typically 4-20 points)
2. **Bezier Curves:** Quadratic/cubic Bezier parameters (control points)

**Text Characteristics:**
- Font sizes: 15-200 pixels
- Text lengths: 3-30 characters per word
- Languages: Primarily English
- Curvature types: Circular, wavy, perspective-warped, U-shaped

**Challenging Cases:**
- Extreme curvature: 15% of curved text
- Low resolution: 12% of instances
- Artistic fonts: 18% of dataset
- Partial occlusion: 10% of instances

## Task Description

### Detection Task

**Goal:** Detect all text regions, outputting polygons or Bezier curves.

**Input:** RGB image
**Output (Option A):** Variable-length polygons per text instance
**Output (Option B):** Bezier curve parameters per text instance

**Polygon Format:**
```
[(x1,y1), (x2,y2), ..., (xn,yn)]  # n varies by text shape
```

**Bezier Format:**
```
Control points: [P0, P1, P2, ..., Pk]  # Parametric curve definition
```

### Recognition Task

**Goal:** Recognize text in detected/cropped regions.

**Input:** Cropped word images (potentially curved)
**Output:** Text transcription (case-insensitive)

### End-to-End Task

**Goal:** Joint detection and recognition.

**Requirements:**
- Polygon/curve IoU ≥ 0.5 with ground truth
- Transcription exactly matches
- Evaluated separately for horizontal, oriented, and curved text

## Annotation Format

**Polygon Annotation (JSON):**
```json
{
  "polygons": [
    {
      "points": [[x1,y1], [x2,y2], ..., [xn,yn]],
      "text": "EXAMPLE",
      "orientation": "curved"
    }
  ]
}
```

**Bezier Annotation (JSON):**
```json
{
  "beziers": [
    {
      "control_points": [[x0,y0], [x1,y1], [x2,y2], [x3,y3]],
      "text": "CURVED_TEXT",
      "degree": 3
    }
  ]
}
```

## Evaluation Metrics

### Detection: Polygon IoU

**Matching:** IoU ≥ 0.5 threshold (polygon intersection/union)

**Metrics:**
- **Precision:** TP / (TP + FP)
- **Recall:** TP / (TP + FN)
- **F1-Score (Hmean):** 2PR / (P+R)

**Per-Orientation Metrics:**
- Horizontal text F1
- Multi-oriented text F1
- Curved text F1
- Overall F1 (weighted average)

### Recognition

**Word Accuracy:** Exact match (case-insensitive)
**Edit Distance:** Normalized Levenshtein similarity

### End-to-End

Detection IoU ≥ 0.5 AND transcription match required.

## State-of-the-Art Results (2024)

### Text Detection

| Rank | Method | Year | Precision | Recall | F1 (All) | F1 (Curved) |
|------|--------|------|-----------|--------|----------|-------------|
| 1 | **FCENet** | 2021 | 90.7 | 85.9 | 88.2 | 82.1 |
| 2 | **ABCNet v2** | 2021 | 89.3 | 84.1 | 86.6 | 80.7 |
| 3 | **TextFuseNet** | 2020 | 88.6 | 85.0 | 86.8 | 79.8 |
| 4 | **TextSnake** | 2018 | 85.3 | 79.8 | 82.4 | 74.3 |
| 5 | **Mask TextSpotter** | 2018 | 82.9 | 77.4 | 80.1 | 71.5 |
| - | **Baseline (2017)** | 2017 | 71.8 | 61.2 | 66.1 | 52.3 |

**Observation:** Curved text F1 consistently 6-8 points lower than overall.

### End-to-End Recognition

| Method | Year | Detection F1 | End-to-End F1 | Recognition |
|--------|------|--------------|---------------|-------------|
| **ABCNet v2** | 2021 | 86.6 | 78.9 | 84.2% |
| **Mask TextSpotter v3** | 2020 | 84.7 | 76.5 | 82.1% |
| **FOTS** | 2018 | 79.3 | 68.7 | 79.5% |

### Performance by Orientation

| Text Type | Detection F1 | Recognition Accuracy |
|-----------|--------------|---------------------|
| Horizontal | 92.3% | 87.8% |
| Oriented | 88.7% | 84.3% |
| Curved | 82.1% | 76.4% |

**Key Insight:** Clear difficulty hierarchy: horizontal > oriented > curved.

## Example Data

**Horizontal Text:**
- Standard signs, labels
- Horizontal product packaging
- Building facades
- Planar surface text

**Multi-Oriented Text:**
- Rotated signs (45°, 90°, etc.)
- Diagonal text on banners
- Perspective-distorted planar text
- Vertical storefronts

**Curved Text:**
- Cylindrical products (bottles, cans)
- Curved architectural elements
- Wavy banners and ribbons
- Circular logos and emblems
- Text following curved design paths

## Common Challenges

### Orientation Diversity

Models must handle all three orientation types equally. Datasets biased toward one type (e.g., ICDAR 2015 → mostly oriented) cause models to underfit others.

**Impact:** Horizontal-text-focused models drop 10-15 points F1 on curved text.

### Bezier Curve Regression

Predicting Bezier control points requires understanding curve geometry. Network must output variable number of control points or use fixed representation.

**Challenge:** Cubic Bezier (4 points) insufficient for complex curves; higher-degree Beziers increase parameters.

### Variable-Length Polygons

Polygon representation uses 4-20 vertices depending on text shape. Dynamic output sizing complicates architecture design.

**Solution:** Fixed-length representations (pad/truncate) or attention-based variable outputs.

### Curved Text Recognition

Recognizing curved text requires rectification (straightening) or curve-aware recognition. Simple cropping loses curvature information.

**Impact:** Recognition accuracy 10-12% lower on curved vs. horizontal text.

### Annotation Complexity

Dual annotations (polygon + Bezier) increase dataset creation cost. Not all methods leverage both formats.

## See Also

- [Scene Text Benchmarks Overview](overview.md) — All scene text datasets
- [CTW1500](ctw1500.md) — Alternative curved text benchmark
- [ICDAR 2015](icdar-2015.md) — Oriented text benchmark
- [ICDAR 2013](icdar-2013.md) — Horizontal text baseline
- [TextOCR](textocr.md) — Large-scale recognition dataset
- [COCO-Text](coco-text.md) — Contextual scene text
- [Scene Text Leaderboard](../leaderboards/scene-text.md) — Current rankings

## Sources

- [Total-Text: A Comprehensive Dataset for Scene Text Detection and Recognition](https://arxiv.org/abs/1710.10400)
- [Total-Text GitHub Repository](https://github.com/cs-chan/Total-Text-Dataset)
- [ABCNet: Real-time Scene Text Spotting with Adaptive Bezier-Curve Network](https://arxiv.org/abs/2002.10200)
