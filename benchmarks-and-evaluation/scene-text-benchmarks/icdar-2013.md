# ICDAR 2013 Robust Reading Competition (Focused Scene Text)

> Foundational benchmark for scene text detection and recognition featuring near-horizontal text in focused natural scene images with word-level annotations and standardized evaluation protocols.

| Property | Value |
|----------|-------|
| **Full Name** | ICDAR 2013 Robust Reading Competition - Challenge 2: Focused Scene Text |
| **Release** | 2013 (ICDAR Conference) |
| **Dataset Size** | 462 images total (229 train, 233 test) |
| **Text Instances** | ~5,000 word-level annotations |
| **Task** | Text detection, recognition, and end-to-end spotting |
| **Orientation** | Primarily horizontal (near-axis-aligned) |
| **Paper** | ["ICDAR 2013 Robust Reading Competition"](https://ieeexplore.ieee.org/document/6628859/) |
| **Competition Site** | [Robust Reading Competition - Focused Scene Text](https://rrc.cvc.uab.es/?ch=2) |
| **Download** | [Official Dataset Portal](https://rrc.cvc.uab.es/?ch=2&com=downloads) |

## Overview

ICDAR 2013 Robust Reading Competition established the foundational benchmark for scene text detection and recognition, defining evaluation protocols and standards that shaped the field for over a decade. Released as part of the 12th International Conference on Document Analysis and Recognition (ICDAR 2013), this benchmark addressed the growing need for systematically evaluating text reading systems in natural environments—street signs, storefronts, product packaging, and everyday photographs.

The benchmark arose during a transition period: early scene text datasets were small (dozens of images) and lacked standardized evaluation, making it difficult to compare methods. ICDAR 2013 introduced 462 carefully curated images with professional annotations, rigorous evaluation protocols (DetEval for detection, Edit Distance for recognition), and public leaderboards that enabled fair comparison. The "Focused Scene Text" designation emphasizes that images were deliberately captured to contain readable text, unlike later "incidental text" benchmarks where text appears naturally in wearable camera footage.

The dataset's characteristics reflect 2013-era challenges: near-horizontal text (minimal rotation), clear text regions (moderate occlusion), and relatively high resolution. This made ICDAR 2013 more tractable than real-world scenarios but sufficiently challenging to drive innovation. Early methods achieved 60-70% F1 scores; by 2024, state-of-the-art approaches exceed 96% F1, approaching saturation. Despite this, ICDAR 2013 remains valuable as a baseline benchmark—models must perform well here before tackling harder datasets like ICDAR 2015 (oriented text) or Total-Text (curved text).

The benchmark's impact extends beyond specific models: it established DetEval (Intersection-over-Union-based precision/recall), word-level annotation standards, and the three-task structure (detection, recognition, end-to-end) that subsequent competitions adopted. ICDAR 2013 demonstrated that standardized benchmarks accelerate progress—the 42 competition submissions and hundreds of follow-up papers built upon its foundation, advancing scene text understanding from research novelty to production-ready technology.

## Dataset Statistics

### Image Distribution

**Training Set: 229 images**
- Indoor scenes: 35% (shops, cafes, offices)
- Outdoor scenes: 65% (streets, signage, buildings)
- Image resolution: 640×480 to 3264×2448 pixels
- Average text regions per image: ~11 words

**Test Set: 233 images**
- Similar distribution to training set
- Unseen locations and text instances
- Comparable difficulty level
- Average text regions per image: ~11 words

### Text Characteristics

**Total Annotations: ~5,000 word-level bounding boxes**
- English language text (99%+)
- Word-level granularity (not character-level)
- Axis-aligned rectangular bounding boxes
- Horizontal or near-horizontal orientation (< 15° rotation typical)

**Text Appearance:**
- Font sizes: 15-150 pixels in height
- Font styles: Sans-serif (60%), serif (25%), decorative (15%)
- Text colors: Various (black, white, colored)
- Backgrounds: Simple to moderately complex
- Contrast: Generally good (focused capture)

**Annotation Quality:**
- Professional manual annotation
- Tight bounding boxes around words
- "Don't care" labels for unreadable/small text (1-2 character words)
- Multiple reviewers per image

## Task Description

ICDAR 2013 defines three evaluation tasks:

### Task 2.1: Text Localization

**Goal:** Detect all text regions in an image, outputting bounding boxes.

**Input:** RGB image (JPEG format)
**Output:** List of rectangular bounding boxes (x, y, width, height)

**Requirements:**
- Bounding boxes should tightly enclose text regions
- One box per word (not per line or character)
- Axis-aligned rectangles (no rotation)
- Confidence scores optional

**Example:**
```
Image: street_sign.jpg
Ground Truth:
  - Box 1: (120, 45, 180, 35) → "MAIN"
  - Box 2: (140, 85, 140, 30) → "STREET"
  - Box 3: (400, 200, 80, 25) → "STOP"

Model Output:
  - Box A: (118, 44, 185, 38) → Matches Box 1 (IoU = 0.87)
  - Box B: (141, 84, 138, 32) → Matches Box 2 (IoU = 0.91)
  - Box C: (398, 199, 82, 27) → Matches Box 3 (IoU = 0.89)
```

### Task 2.2: Text Segmentation (Word Recognition)

**Goal:** Recognize text in pre-cropped word images.

**Input:** Cropped word images (individual text regions)
**Output:** Transcribed text string (case-insensitive)

**Requirements:**
- Recognize all characters in the word
- Case-insensitive matching ("STOP" = "stop")
- Special characters ignored in evaluation
- Must handle varied fonts, sizes, perspectives

**Example:**
```
Input: cropped_word_001.jpg [contains "Coffee"]
Model Output: "coffee"
Ground Truth: "Coffee"
Match: YES (case-insensitive)
```

### Task 2.3: End-to-End Text Recognition

**Goal:** Detect and recognize all text in images without separate cropping.

**Input:** RGB image
**Output:** List of (bounding box, text) pairs

**Requirements:**
- Bounding box must match ground truth (IoU ≥ 0.5)
- Text must be correctly recognized
- Both location and recognition must be correct
- Most challenging task (combines Tasks 2.1 and 2.2)

**Example:**
```
Image: shop_front.jpg
Ground Truth:
  - (50, 30, 200, 40): "BAKERY"
  - (60, 80, 150, 35): "OPEN"

Model Output:
  - (52, 29, 198, 42): "BAKERY" → CORRECT (IoU=0.92, text match)
  - (62, 82, 148, 33): "0PEN"   → INCORRECT (IoU=0.88, text wrong: O≠0)

Score: 1 correct out of 2 = 50%
```

## Annotation Format

### Detection Ground Truth

Text file (one per image) with format:
```
x, y, width, height, "transcription"
```

Example (img_001.txt):
```
120, 45, 180, 35, "MAIN"
140, 85, 140, 30, "STREET"
400, 200, 80, 25, "STOP"
50, 350, 30, 15, "##"
```

**Note:** "##" indicates "don't care" regions (too small, illegible, or 1-2 characters).

### Recognition Ground Truth

Text files listing transcriptions for cropped word images:
```
word_001.jpg coffee
word_002.jpg bakery
word_003.jpg open
```

All transcriptions lowercase, special characters removed.

## Evaluation Metrics

### Detection: DetEval Protocol

**Precision:** Fraction of detections that match ground truth
```
Precision = TP / (TP + FP)
```

**Recall:** Fraction of ground truth regions detected
```
Recall = TP / (TP + FN)
```

**F1-Score (Hmean):** Harmonic mean of precision and recall
```
F1 = 2 × (Precision × Recall) / (Precision + Recall)
```

**Matching Criteria:**
- Intersection-over-Union (IoU) ≥ 0.5 for one-to-one matches
- Area-weighted IoU for partial overlaps
- One detection ≤ one ground truth (no many-to-one)
- One ground truth ≤ one detection (no one-to-many)
- "Don't care" regions ignored in evaluation

**IoU Calculation:**
```
IoU = Area(Box_pred ∩ Box_gt) / Area(Box_pred ∪ Box_gt)
```

### Recognition: Edit Distance

**Metric:** Case-insensitive character edit distance normalized by word length

```
1 - NED = 1 - (EditDistance(pred, gt) / max(len(pred), len(gt)))
```

**Word Accuracy:**
```
Accuracy = Correctly Recognized Words / Total Words × 100%
```

Exact string match required (after case normalization).

### End-to-End: Combined Evaluation

A prediction is correct if:
1. Bounding box IoU ≥ 0.5 with ground truth, AND
2. Transcription exactly matches (case-insensitive)

Precision, Recall, and F1 computed as in detection task.

## State-of-the-Art Results (2024)

### Text Detection (Task 2.1)

| Rank | Method | Year | Precision | Recall | F1-Score |
|------|--------|------|-----------|--------|----------|
| 1 | **DeepSolo** | 2023 | 97.1 | 95.8 | 96.4 |
| 2 | **TESTR** | 2022 | 96.8 | 95.4 | 96.1 |
| 3 | **TextFuseNet** | 2020 | 95.9 | 92.8 | 94.3 |
| 4 | **CRAFT** | 2019 | 95.2 | 93.1 | 94.1 |
| 5 | **EAST** | 2017 | 94.1 | 91.8 | 92.9 |
| - | **Baseline (2013)** | 2013 | 73.2 | 67.8 | 70.4 |

### Text Recognition (Task 2.2 - Cropped Words)

| Rank | Method | Year | Word Accuracy |
|------|--------|------|---------------|
| 1 | **PARSeq** | 2022 | 96.8% |
| 2 | **ABINet** | 2021 | 95.4% |
| 3 | **MASTER** | 2021 | 94.9% |
| 4 | **ASTER** | 2018 | 93.5% |
| 5 | **CRNN** | 2015 | 89.4% |
| - | **Baseline (2013)** | 2013 | 78.2% |

### End-to-End Recognition (Task 2.3)

| Rank | Method | Year | Precision | Recall | F1-Score |
|------|--------|------|-----------|--------|----------|
| 1 | **DeepSolo** | 2023 | 94.2 | 91.8 | 93.0 |
| 2 | **TESTR** | 2022 | 93.5 | 90.9 | 92.2 |
| 3 | **Mask TextSpotter v3** | 2020 | 92.1 | 88.7 | 90.4 |
| 4 | **CharNet** | 2019 | 90.3 | 86.5 | 88.4 |
| 5 | **FOTS** | 2018 | 88.8 | 85.3 | 87.0 |
| - | **Baseline (2013)** | 2013 | 62.5 | 58.9 | 60.7 |

**Performance Trends:**
- Detection essentially solved (96%+ F1)
- Recognition highly accurate (96-97%)
- End-to-end still improving (93% F1)
- Gap between detection and end-to-end reflects joint optimization challenges

## Example Data

### Typical Scene Types

**Storefront Signage:**
- Shop names, business signs
- Clear fonts, good contrast
- Horizontal orientation
- Multiple words per image

**Street Signs:**
- Road names, directional signs
- Government-standard fonts
- High contrast (white on blue/green)
- Short text strings

**Product Labels:**
- Brand names, product text
- Varied fonts and colors
- Moderate perspective distortion
- Mixed text sizes

**Indoor Scenes:**
- Posters, menus, notices
- Mixed fonts and layouts
- Good lighting (focused capture)
- Occasional reflections/occlusions

### Challenging Cases

**Low Contrast:** Dark text on dark backgrounds (15% of dataset)
**Small Text:** < 20 pixels in height (10% of dataset)
**Artistic Fonts:** Decorative or stylized text (10%)
**Partial Occlusion:** Objects obscuring text edges (8%)
**Blur:** Motion blur or out-of-focus (5%)

## Common Challenges

### Near-Horizontal Assumption Limitation

ICDAR 2013 assumes text is roughly horizontal (< 15° rotation). Models trained only on this dataset fail on rotated or vertical text common in real-world images (addressed by ICDAR 2015).

### Word-Level vs. Character-Level Granularity

Word-level annotations mean models learn to detect words, not individual characters. This works well for English but struggles with scripts without clear word boundaries (Chinese, Japanese).

### Focused Capture Bias

Images deliberately contain readable text, creating dataset bias. Models may not generalize to incidental text in natural photos (addressed by ICDAR 2015 "Incidental Scene Text").

### Axis-Aligned Bounding Boxes

Rectangular boxes poorly fit rotated or curved text, leading to loose bounding boxes that overlap non-text regions. Later datasets use oriented boxes or polygons.

### Limited Language Coverage

99%+ English text limits multilingual evaluation. Models fine-tuned on ICDAR 2013 may not transfer to other scripts.

### Benchmark Saturation

With SOTA at 96% F1 detection and 97% recognition, ICDAR 2013 provides limited discrimination between top methods. Researchers now use harder benchmarks (ICDAR 2015, Total-Text) as primary evaluation.

## Historical Context and Legacy

### Establishment of Standards (2013-2015)

ICDAR 2013 established evaluation protocols adopted by subsequent competitions:
- DetEval for detection (IoU-based matching)
- Edit distance for recognition
- Public leaderboards for fair comparison
- Three-task structure (detection, recognition, end-to-end)

### Baseline for Method Comparison (2015-2020)

Most scene text papers report ICDAR 2013 results as a baseline. The progression from 70% F1 (2013) to 94% (2020) demonstrated rapid field advancement driven by deep learning (CRNN, CTPN, EAST, CRAFT).

### Transition to Harder Benchmarks (2020-2024)

As ICDAR 2013 approached saturation, researchers shifted focus to ICDAR 2015 (oriented text), Total-Text (curved text), and TextOCR (large-scale). ICDAR 2013 remains useful for:
- Sanity checks (new methods should exceed 90% F1)
- Efficient experimentation (small dataset, fast evaluation)
- Teaching and tutorials (well-documented, accessible)

## Usage Recommendations

### When to Use ICDAR 2013

- **Initial model development**: Fast iteration on small dataset
- **Method sanity checks**: Ensure basic scene text capability
- **Comparative baselines**: Report ICDAR 2013 + harder benchmarks
- **Educational purposes**: Clear annotations, straightforward evaluation

### When to Supplement with Harder Benchmarks

- **Real-world deployment**: ICDAR 2015, Total-Text, TextOCR better reflect complexity
- **Rotated/curved text**: ICDAR 2013 doesn't cover these scenarios
- **Multilingual applications**: Need datasets with target languages
- **Publication**: Reviewers expect results on multiple challenging datasets

## See Also

- [Scene Text Benchmarks Overview](overview.md) — Comparison of all scene text datasets
- [ICDAR 2015](icdar-2015.md) — Oriented and incidental scene text benchmark
- [Total-Text](total-text.md) — Curved text benchmark
- [CTW1500](ctw1500.md) — Another curved text dataset
- [COCO-Text](coco-text.md) — Large-scale scene text in context
- [TextOCR](textocr.md) — Massive-scale recognition dataset
- [Scene Text Leaderboard](../leaderboards/scene-text.md) — Current SOTA across all benchmarks
- [F1, Precision, Recall Metrics](../metrics/f1-precision-recall.md) — Detection evaluation metrics
- [Edit Distance Metric](../metrics/edit-distance.md) — Recognition evaluation metric

## Sources

- [ICDAR 2013 Robust Reading Competition Paper](https://ieeexplore.ieee.org/document/6628859/)
- [Robust Reading Competition Official Portal](https://rrc.cvc.uab.es/?ch=2)
- [ICDAR 2013 Dataset Download](https://rrc.cvc.uab.es/?ch=2&com=downloads)
- [Competition Results and Leaderboard](https://rrc.cvc.uab.es/?ch=2&com=evaluation)
