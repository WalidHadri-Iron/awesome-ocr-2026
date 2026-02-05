# CRAFT

> Character-level text detection through region score and affinity score maps — the detector behind EasyOCR.

| Property | Value |
|----------|-------|
| **Developer** | Baek et al. (Clova AI Research, NAVER) |
| **Paper** | "Character Region Awareness for Text Detection" (CVPR 2019) |
| **GitHub** | clovaai/CRAFT-pytorch |
| **License** | MIT |
| **Framework** | PyTorch |

## Overview

CRAFT (Character Region Awareness For Text detection) detects text by predicting two heatmaps: a **region score map** (probability each pixel is the center of a character) and an **affinity score map** (probability each pixel is between two adjacent characters). By operating at the character level, CRAFT naturally handles text of arbitrary orientations, shapes, and languages. Characters are then grouped into words or lines using the affinity scores. CRAFT is the default detection model in EasyOCR.

## Architecture

```
Input Image
    |
    v
VGG-16 Backbone (pre-trained ImageNet)
    |
    v
Multi-scale Feature Aggregation (U-Net style decoder)
    |
    +------------------------------------------+
    |                                          |
    v                                          v
Region Score Map                      Affinity Score Map
(character centers)                   (character links)
    |                                          |
    +------------------+-----------------------+
                       |
                       v
            Combine and Threshold
                       |
                       v
         Connected Component Labeling
                       |
                       v
          Word-level Bounding Boxes/Polygons
```

## Key Concept: Character-Level vs Word-Level

Most text detection methods operate at the word or line level, predicting entire word bounding boxes directly. CRAFT takes a different approach by detecting individual characters first, then grouping them into words.

**Approach comparison:**

```
Word-level detection:
[-------- "HELLO" --------]
(single bounding box)

Character-level detection (CRAFT):
[H] [E] [L] [L] [O]
 ↔   ↔   ↔   ↔   ↔
(characters + affinity links → grouped into word)
```

**Advantages:**
- Naturally handles any text shape (horizontal, rotated, curved)
- Language-agnostic (works for any script)
- More flexible for irregular layouts

**Heatmap visualization:**

```
Region Score Map:          Affinity Score Map:
(bright = char center)     (bright = char link)

    █ █ █ █ █                 ▓ ▓ ▓ ▓
   H E L L O               H─E─L─L─O
```

The region scores light up at character centers, while affinity scores connect adjacent characters. Combining both maps allows CRAFT to segment and group text naturally.

## Weakly-Supervised Training

Real-world datasets typically provide only word-level annotations, not character-level bounding boxes. CRAFT solves this using a weakly-supervised training strategy:

1. **Initial training:** Train on SynthText (synthetic dataset with character-level labels)
2. **Pseudo-GT generation:** Use the trained model to generate character-level pseudo ground-truth on real datasets (ICDAR, MLT, etc.)
3. **Refinement:** Retrain on real data with pseudo-GT character boxes

This bootstrapping approach allows CRAFT to leverage word-level annotations while learning character-level detection.

## Post-Processing

CRAFT outputs two heatmaps that must be converted to text regions:

1. **Threshold:** Apply threshold to region and affinity maps
2. **Combine:** Merge region + affinity maps
3. **Connected Components:** Label connected regions in combined map
4. **Polygon Fitting:** Fit minimal bounding polygon to each component

Output formats:
- Axis-aligned rectangles
- Rotated rectangles (OBB)
- Arbitrary polygons (for curved text)

## Performance

### ICDAR 2015 (Incidental Scene Text)

| Metric | Score |
|--------|-------|
| Precision | 89.8% |
| Recall | 84.3% |
| F1-Score | 86.9% |

### Total-Text (Curved Text)

| Metric | Score |
|--------|-------|
| Precision | 87.6% |
| Recall | 79.9% |
| F1-Score | 83.6% |

### CTW-1500 (Curved Text)

| Metric | Score |
|--------|-------|
| Precision | 86.0% |
| Recall | 81.1% |
| F1-Score | 83.5% |

Strong performance across both straight and curved text benchmarks demonstrates CRAFT's flexibility.

## Code Examples

### Using CRAFT via EasyOCR

EasyOCR uses CRAFT as its default detection engine:

```python
# Using CRAFT via EasyOCR (detection only)
import easyocr

reader = easyocr.Reader(['en'])
# EasyOCR uses CRAFT for detection internally
results = reader.readtext('image.jpg')

for (bbox, text, conf) in results:
    print(f"Box: {bbox}, Text: {text}")
```

### Using CRAFT Standalone

Direct usage via the CRAFT-pytorch implementation:

```python
# Using CRAFT-pytorch directly
from craft_text_detector import Craft

craft = Craft(output_dir='outputs', crop_type="poly", cuda=True)
prediction_result = craft.detect_text('image.jpg')

# Returns boxes, polys, heatmaps
print(f"Detected boxes: {prediction_result['boxes']}")
print(f"Detected polygons: {prediction_result['polys']}")
```

## Strengths

- **Character-level detection:** Flexible approach handles arbitrary text shapes
- **Curved text:** Naturally handles curved and irregular text layouts
- **Multi-language:** Works across different scripts and languages
- **Simple and effective:** Heatmap-based approach is intuitive and powerful
- **Widely adopted:** Default detector in popular EasyOCR library
- **MIT license:** Permissive license for commercial use
- **Strong performance:** Competitive results on multiple benchmarks

## Weaknesses

- **Speed:** Slower than regression-based methods (dense heatmap prediction)
- **Training complexity:** Weakly-supervised training pipeline is involved
- **Small text:** Struggles with very small text instances
- **Character grouping:** Can fail for unusual layouts or overlapping text
- **Heavy backbone:** VGG-16 is computationally expensive compared to modern architectures
- **Memory usage:** Dense prediction requires significant memory

## Best For

- **Multi-language text detection:** Character-level approach is script-agnostic
- **Curved/irregular text:** Superior handling of non-horizontal text
- **EasyOCR integration:** Ideal when using EasyOCR for end-to-end OCR
- **Research baseline:** Well-documented character-level detection approach
- **Arbitrary text shapes:** When text orientation and curvature are unknown

## See Also

- [Scene Text Detection Overview](overview.md)
- [DBNet](dbnet.md) - Differentiable binarization for faster detection
- [PSENet](psenet.md) - Progressive scale expansion for arbitrary shapes
- [EasyOCR](../../deep-learning/cnn-lstm-ctc/easyocr.md) - End-to-end OCR using CRAFT
