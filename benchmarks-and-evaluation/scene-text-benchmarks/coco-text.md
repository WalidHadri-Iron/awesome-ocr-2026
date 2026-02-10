# COCO-Text

> Largest scene text dataset by image count with 173,000+ text annotations across 63,000+ images from MS COCO, emphasizing text in natural object contexts with machine-printed vs. handwritten classification.

| Property | Value |
|----------|-------|
| **Full Name** | COCO-Text: Dataset and Benchmark for Text Detection and Recognition in Natural Images |
| **Release** | 2016 (arXiv) |
| **Dataset Size** | 63,686 images (43,686 train, 10,000 val, 10,000 test) |
| **Text Instances** | 173,589 annotated text regions |
| **Task** | Text detection, recognition, and contextual understanding |
| **Source** | Microsoft COCO dataset |
| **Paper** | ["COCO-Text: Dataset and Benchmark for Text Detection and Recognition in Natural Images"](https://arxiv.org/abs/1601.07140) |
| **Website** | [COCO-Text Official Site](https://vision.cornell.edu/se3/coco-text-2/) |
| **GitHub** | [andreasveit/coco-text](https://github.com/andreasveit/coco-text) |

## Overview

COCO-Text revolutionized scene text benchmarking by introducing massive scale (63K+ images, 173K+ text instances) and contextual diversity through its foundation on MS COCO—a dataset originally designed for object detection and scene understanding. Released in 2016, COCO-Text addressed a critical limitation: previous benchmarks focused on text-centric images (ICDAR: deliberate text capture), but real-world applications encounter text incidentally while processing general scenes.

The dataset's unique strength is text-object-scene integration: images contain not only text but also people, vehicles, furniture, and everyday objects with rich spatial relationships. This enables research on contextual text understanding—using surrounding objects and scene context to improve OCR. For example, text reading "STOP" near a pole is likely a traffic sign; "OPEN" near a door indicates business hours. This contextual reasoning remains underexplored but promises significant accuracy improvements.

COCO-Text introduced fine-grained text attribute classification beyond detection: machine-printed vs. handwritten, legible vs. illegible, English vs. non-English. The legibility label acknowledges that some text is unreadable even to humans due to extreme blur, occlusion, or resolution—models should recognize when to abstain rather than hallucinate. The 14x larger scale compared to ICDAR 2015 (173K vs. 17K annotations) provides massive pre-training data, with models achieving 5-10% higher downstream accuracy when pre-trained on COCO-Text.

The benchmark revealed class imbalance challenges: 94% machine-printed vs. 6% handwritten, 88% legible vs. 12% illegible. Models trained naively on COCO-Text overfit to machine-printed text, performing poorly on handwritten subset. This drove research in balanced sampling, few-shot learning for rare categories, and uncertainty quantification for illegible text.

## Dataset Statistics

**Image Distribution:**
- Train: 43,686 images
- Val: 10,000 images
- Test: 10,000 images
- Source: MS COCO 2014 train/val splits
- Resolution: Variable (typically 640×480 to 640×640 pixels)

**Text Instance Annotations: 173,589 total**
- Average text per image: 2.7 instances
- Images with text: 63,686 (100%)
- Images with no text: 0 (all COCO-Text images contain text)

**Text Attributes:**
- **Type:** Machine-printed (94%), Handwritten (6%)
- **Legibility:** Legible (88%), Illegible (12%)
- **Language:** English (majority), Non-English (minority)
- **Orientation:** Horizontal (65%), Oriented/curved (35%)

**Bounding Box Format:**
- Axis-aligned rectangles (x, y, width, height)
- Tight boxes around text regions
- Word-level granularity (not character-level)

**Scene Contexts:**
- Indoor scenes: 35%
- Outdoor urban: 40%
- Street scenes: 25%
- Text on: signs (45%), products (20%), vehicles (12%), clothing (8%), other (15%)

## Task Description

### Task 1: Text Detection

**Goal:** Detect all text regions, outputting bounding boxes.

**Input:** RGB image from MS COCO
**Output:** List of axis-aligned bounding boxes (x, y, width, height)

**Requirements:**
- Detect all legible text (illegible text treated as "don't care")
- One box per word
- Include attribute predictions: machine-printed vs. handwritten

### Task 2: Text Recognition

**Goal:** Recognize text in detected regions.

**Input:** Cropped text region images
**Output:** Text transcription

**Evaluation:**
- On legible machine-printed text only (baseline)
- On all legible text including handwritten (harder)
- Report separate accuracy for machine-printed vs. handwritten

### Task 3: End-to-End Recognition

**Goal:** Joint detection and recognition.

**Requirements:**
- Detection IoU ≥ 0.5 with ground truth
- Transcription matches (case-insensitive)
- Attribute classification correct (machine-printed vs. handwritten)

## Annotation Format

**JSON format:**
```json
{
  "image_id": 123456,
  "annotations": [
    {
      "bbox": [x, y, width, height],
      "utf8_string": "STOP",
      "class": "machine printed",
      "legibility": "legible",
      "language": "english",
      "area": 2400
    },
    {
      "bbox": [x2, y2, w2, h2],
      "utf8_string": "###",  # Illegible
      "class": "handwritten",
      "legibility": "illegible",
      "language": "na",
      "area": 850
    }
  ]
}
```

**Key Fields:**
- `bbox`: [x, y, width, height] format
- `utf8_string`: Ground truth text or "###" if illegible
- `class`: "machine printed" or "handwritten"
- `legibility`: "legible" or "illegible"
- `language`: "english", "not english", or "na"

## Evaluation Metrics

### Detection

**Precision/Recall/F1:** Standard IoU ≥ 0.5 matching
- Illegible text treated as "don't care" (not penalized if missed or detected)
- Separate metrics for machine-printed vs. handwritten text

**Attribute Classification:**
- Accuracy of machine-printed vs. handwritten prediction
- Only evaluated on correctly detected text (IoU ≥ 0.5)

### Recognition

**Word-Level Accuracy:** Exact match (case-insensitive)
```
Accuracy = Correct transcriptions / Total legible text × 100%
```

**Per-Attribute Accuracy:**
- Machine-printed text accuracy
- Handwritten text accuracy
- English text accuracy
- Non-English text accuracy

### End-to-End

Combined detection + recognition + attribute classification:
- Detection correct (IoU ≥ 0.5)
- Transcription correct
- Attribute (machine-printed/handwritten) correct

## State-of-the-Art Results (2024)

### Text Detection

| Rank | Method | Year | Precision | Recall | F1-Score | Notes |
|------|--------|------|-----------|--------|----------|-------|
| 1 | **SPTS** | 2022 | 82.7 | 76.8 | 79.6 | Scene text + objects |
| 2 | **CharNet** | 2019 | 79.3 | 73.5 | 76.3 | Character-based |
| 3 | **FOTS** | 2018 | 76.1 | 70.2 | 73.0 | End-to-end |
| 4 | **EAST** | 2017 | 71.8 | 65.3 | 68.4 | Fast baseline |
| - | **Baseline** | 2016 | 58.2 | 48.7 | 53.0 | Initial competition |

**Observation:** COCO-Text detection harder than ICDAR 2015 (79% vs. 92% F1) due to text diversity and smaller text instances.

### Text Recognition (Legible Subset)

| Text Type | Top Method | Word Accuracy | Notes |
|-----------|------------|---------------|-------|
| Machine-printed | PARSeq | 78.4% | Majority class |
| Handwritten | ABINet | 52.1% | Minor class, harder |
| English | PARSeq | 77.9% | Primary language |
| Non-English | MASTER | 61.3% | Limited training data |
| **Overall** | **PARSeq** | **76.8%** | Weighted average |

### End-to-End Recognition

| Method | Year | Detection F1 | End-to-End F1 | Attribute Acc |
|--------|------|--------------|---------------|---------------|
| **SPTS** | 2022 | 79.6 | 67.3 | 91.2% |
| **ABCNet** | 2020 | 75.8 | 63.5 | 89.4% |
| **Mask TextSpotter** | 2019 | 73.2 | 60.1 | 87.8% |

**Key Insight:** 12-point gap between detection and end-to-end shows recognition difficulty on diverse COCO-Text instances.

## Example Data

**Typical Scenarios:**
- Street signs in urban scenes
- Product labels and packaging
- Text on vehicles (license plates, advertisements)
- Store signage and restaurant names
- Text on clothing and accessories
- Handwritten notes and posters
- Text in context of people and objects

**Contextual Examples:**
- "STOP" sign near road and vehicles
- "OPEN" sign near storefront door
- Product brand names on items people hold
- Street names with building facades
- Menu boards in restaurant scenes
- Text on sports equipment and uniforms

**Challenging Cases:**
- Small text (< 15 pixels): 22% of instances
- Low contrast text: 18%
- Partial occlusion by objects/people: 25%
- Text at extreme angles: 15%
- Handwritten text (underrepresented): 6%
- Non-English text (limited): 8%

## Common Challenges

### Class Imbalance

94% machine-printed vs. 6% handwritten creates severe imbalance. Models achieve 78% accuracy on machine-printed but only 52% on handwritten.

**Solution:** Balanced sampling, focal loss, few-shot learning, synthetic handwriting augmentation.

### Text-Object Interaction

Text often partially occluded by objects (people walk in front of signs, products hide labels). Unlike ICDAR where text is primary subject, COCO-Text text competes with objects for attention.

**Impact:** 25% of text partially occluded, dropping detection recall by 10-15 points.

### Small Text Instances

COCO images captured at distance contain text as small as 10-15 pixels. Feature pyramid networks essential but increase computation.

**Impact:** Detection recall < 60% for text < 15 pixels vs. 85% for text > 40 pixels.

### Legibility Ambiguity

12% of text marked illegible, but boundary is subjective—what's illegible to one annotator may be legible to another. Models struggle to learn when to abstain.

**Challenge:** False positive rate high on illegible text (models attempt recognition instead of abstaining).

### Dataset Bias

COCO-Text inherits MS COCO biases: Western scenes (North America, Europe), limited geographic diversity, modern urban environments over-represented.

**Impact:** Models trained on COCO-Text underperform on Asian scenes, rural areas, historical photos.

## Use Cases and Applications

**Training Data:**
COCO-Text's 173K annotations provide excellent pre-training for scene text models. Pre-training on COCO-Text then fine-tuning on ICDAR 2015 improves F1 by 5-8 points compared to training from scratch.

**Contextual OCR:**
Research using object context to improve text recognition. For example, detecting "person" + "sign" together helps disambiguate text like "WALK" vs. "TALK" using scene semantics.

**Multi-Task Learning:**
Joint training on text detection + object detection leverages shared visual features, improving both tasks. COCO-Text enables such multi-task research.

## See Also

- [Scene Text Benchmarks Overview](overview.md) — All scene text datasets
- [TextOCR](textocr.md) — Even larger recognition dataset (900K words)
- [ICDAR 2015](icdar-2015.md) — Oriented text benchmark
- [Total-Text](total-text.md) — Curved text benchmark
- [CTW1500](ctw1500.md) — Long curved text dataset
- [Scene Text Leaderboard](../leaderboards/scene-text.md) — Current rankings
- [F1, Precision, Recall Metrics](../metrics/f1-precision-recall.md) — Detection evaluation

## Sources

- [COCO-Text: Dataset and Benchmark for Text Detection and Recognition in Natural Images](https://arxiv.org/abs/1601.07140)
- [COCO-Text Official Website](https://vision.cornell.edu/se3/coco-text-2/)
- [COCO-Text GitHub Repository](https://github.com/andreasveit/coco-text)
- [Microsoft COCO Dataset](https://cocodataset.org/)
