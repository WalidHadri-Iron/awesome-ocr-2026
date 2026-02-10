# TextOCR

> Largest scene text recognition dataset with 900,000+ annotations on 28,000+ images from OpenImages, emphasizing end-to-end arbitrary-shaped text recognition with complete transcriptions.

| Property | Value |
|----------|-------|
| **Full Name** | TextOCR: Towards Large-Scale End-to-End Reasoning for Arbitrary-Shaped Scene Text |
| **Release** | 2021 (CVPR) |
| **Dataset Size** | 28,134 images |
| **Text Instances** | 900,000+ annotated words |
| **Task** | Scene text recognition and reasoning |
| **Source** | OpenImages dataset |
| **Paper** | ["TextOCR: Towards large-scale end-to-end reasoning for arbitrary-shaped scene text"](https://arxiv.org/abs/2105.05486) |
| **Hugging Face** | [yunusserhat/TextOCR-Dataset](https://huggingface.co/datasets/yunusserhat/TextOCR-Dataset) |
| **Download** | [Official Dataset Portal](https://textvqa.org/textocr/) |

## Overview

TextOCR represents a paradigm shift in scene text benchmarking by scaling to 900,000+ word annotations—10x larger than ICDAR datasets and 5x larger than COCO-Text. Released in 2021, it addresses a critical bottleneck: while detection methods benefit from large-scale training (ImageNet, COCO), recognition models trained on small datasets (ICDAR 2013: 5K words, ICDAR 2015: 17K words) struggled to generalize to diverse real-world text.

Built atop OpenImages, TextOCR inherits extreme diversity: 28,000+ images spanning indoor/outdoor scenes, products, signs, documents, art, and everyday objects. Unlike focused benchmarks (ICDAR: mostly signage, CTW1500: mostly curved), TextOCR contains text in every conceivable context—street signs, product labels, handwritten notes, book covers, computer screens, graffiti, and more. This diversity makes TextOCR the definitive benchmark for evaluating recognition generalization.

TextOCR's annotation emphasis differs from ICDAR: all text instances receive complete transcriptions (not just detection boxes), enabling end-to-end evaluation. The dataset includes quadrilateral annotations (arbitrary orientations supported) and distinguishes machine-printed from handwritten text. Annotators were instructed to use exactly 4 points (quadrilaterals) when possible, resorting to more points only for curved text—striking a balance between orientation flexibility and annotation simplicity.

The scale impacts training and evaluation: models trained on TextOCR achieve 10-15% higher accuracy on downstream tasks compared to ICDAR-only training. The benchmark also introduced vocabulary challenges: 900K words contain ~180K unique tokens, far exceeding ICDAR vocabularies (~5K unique words). This lexical diversity tests recognition robustness to rare words, misspellings, and domain-specific terminology.

## Dataset Statistics

**Image Distribution:**
- Total: 28,134 images
- Train: ~21,700 images (~700K words)
- Val: ~3,200 images (~100K words)
- Test: ~3,200 images (~100K words)
- Source: OpenImages dataset v4

**Text Instance Annotations: 900,000+ words**
- Quadrilateral bounding boxes (4+ points)
- Complete transcriptions for all instances
- Machine-printed text: 85%
- Handwritten text: 15%
- Legibility labels: legible vs. illegible

**Text Characteristics:**
- Word lengths: 1-30 characters
- Vocabulary size: ~180,000 unique words
- Languages: Primarily English, multi-lingual subset
- Orientations: Horizontal (60%), oriented (30%), curved (10%)
- Font diversity: Extremely high (hundreds of fonts)

**Challenging Attributes:**
- Small text (< 20 pixels): 18%
- Low contrast: 22%
- Partial occlusion: 14%
- Artistic/decorative fonts: 12%
- Handwritten: 15%
- Blurred/low-resolution: 16%

## Task Description

### Primary Task: Text Recognition

**Goal:** Recognize all text in images with transcriptions.

**Input:** RGB image (full scene, not pre-cropped words)
**Output:** List of (bounding box, transcription) pairs

**Evaluation:**
- Detection: IoU ≥ 0.5 for bounding box match
- Recognition: Exact match (case-insensitive) or edit distance < threshold
- End-to-end: Both detection and recognition must be correct

### Secondary Task: Visual Question Answering

TextOCR integrates with TextVQA for reasoning tasks:
```
Image: [Photo of product label]
Question: "What is the product name?"
Answer requires: Detecting + reading text + understanding context
```

## Annotation Format

**JSON format:**
```json
{
  "image_id": "img_12345",
  "annotations": [
    {
      "bbox": [[x1,y1], [x2,y2], [x3,y3], [x4,y4]],
      "text": "COFFEE",
      "legible": true,
      "type": "machine_printed"
    },
    {
      "bbox": [[x1,y1], ..., [xn,yn]],  # n>4 for curved text
      "text": "ORGANIC",
      "legible": true,
      "type": "machine_printed"
    }
  ]
}
```

**Key Fields:**
- `bbox`: Quadrilateral or polygon (4+ points)
- `text`: Complete transcription (ground truth)
- `legible`: Boolean (some text illegible even to humans)
- `type`: machine_printed or handwritten

## Evaluation Metrics

### Detection

**Precision/Recall/F1:** Standard IoU ≥ 0.5 matching

### Recognition

**Word-Level Accuracy:** Exact string match (case-insensitive)
```
Accuracy = Correct recognitions / Total words × 100%
```

**1-NED (Normalized Edit Distance):**
```
1-NED = 1 - (EditDistance(pred, gt) / max(len(pred), len(gt)))
```

Averaged over all instances.

### End-to-End

Combined detection + recognition:
- Detection IoU ≥ 0.5 required
- Transcription exact match required
- Report precision, recall, F1

### Per-Attribute Metrics

Performance broken down by:
- Machine-printed vs. handwritten
- Small vs. large text
- Legible vs. illegible
- Text length bins (1-5, 6-10, 11-20, 20+ chars)

## State-of-the-Art Results (2024)

### Text Recognition (End-to-End)

| Rank | Method | Year | Word Accuracy | 1-NED | Notes |
|------|--------|------|---------------|-------|-------|
| 1 | **PARSeq** | 2022 | 76.4% | 0.812 | Pre-trained on TextOCR |
| 2 | **ABINet** | 2021 | 73.8% | 0.798 | Language model integration |
| 3 | **MASTER** | 2021 | 71.5% | 0.785 | Multi-scale attention |
| 4 | **TRBA** | 2020 | 68.9% | 0.763 | TPS + ResNet + BiLSTM |
| 5 | **CRNN** | 2015 | 61.2% | 0.712 | Baseline method |

**Observation:** Large gap to 100% indicates ongoing challenge.

### Performance by Text Type

| Text Type | Word Accuracy | Key Challenges |
|-----------|---------------|----------------|
| Machine-printed (large) | 82.3% | Relatively easy |
| Machine-printed (small) | 68.7% | Resolution limits |
| Handwritten (legible) | 54.2% | High variance |
| Handwritten (difficult) | 38.5% | Ambiguous characters |
| Artistic fonts | 61.8% | Unusual glyphs |
| Curved text | 64.3% | Rectification errors |

### Vocabulary Coverage

| Vocabulary Size | Coverage | Accuracy |
|-----------------|----------|----------|
| Top 1K words | 45% of dataset | 89.2% |
| Top 10K words | 78% of dataset | 81.5% |
| Top 50K words | 92% of dataset | 76.4% |
| All 180K words | 100% of dataset | 76.4% |

**Insight:** Long-tail vocabulary (rare words) drops accuracy significantly.

## Example Data

**Typical Scenarios:**
- Product packaging and labels
- Street signs and building names
- Book covers and magazine text
- Handwritten notes and forms
- Computer screens and displays
- Graffiti and artistic text
- Vehicle license plates and markings
- Menu boards and advertisements

**Challenging Cases:**
- Tiny text on product fine print
- Handwritten cursive notes
- Stylized fonts (outlined, shadowed, 3D)
- Low-contrast text (light on light)
- Text on textured backgrounds
- Partially occluded text
- Text with reflections or glare

## Common Challenges

### Vocabulary Scale

180K unique words create long-tail distribution. Rare words (appearing 1-3 times) account for 60% of vocabulary but yield only 40-50% recognition accuracy.

**Impact:** Models overfit to common words, fail on rare terms.

### Handwritten Text

15% handwritten content significantly harder than printed text (54% vs. 82% accuracy). Cursive writing, variable slant, and personal styles challenge models.

### Small Text

18% of instances < 20 pixels height. Feature resolution insufficient to discriminate characters.

**Solution:** High-resolution inputs, super-resolution pre-processing, attention mechanisms.

### Domain Diversity

Unlike specialized datasets (ICDAR: signage, financial documents: invoices), TextOCR spans all domains. Models cannot exploit domain-specific priors.

**Trade-off:** General iz ability vs. domain-specific performance.

### Computational Cost

900K annotations require significant training time. Full training on TextOCR takes 5-10x longer than ICDAR datasets.

## See Also

- [Scene Text Benchmarks Overview](overview.md) — All scene text datasets
- [COCO-Text](coco-text.md) — Large-scale contextual text benchmark
- [ICDAR 2015](icdar-2015.md) — Oriented text baseline
- [Total-Text](total-text.md) — Curved text benchmark
- [CTW1500](ctw1500.md) — Long curved text dataset
- [Scene Text Leaderboard](../leaderboards/scene-text.md) — Current rankings
- [Edit Distance Metric](../metrics/edit-distance.md) — Recognition evaluation

## Sources

- [TextOCR: Towards large-scale end-to-end reasoning for arbitrary-shaped scene text](https://arxiv.org/abs/2105.05486) (CVPR 2021)
- [TextOCR Official Website](https://textvqa.org/textocr/)
- [TextOCR Dataset on Hugging Face](https://huggingface.co/datasets/yunusserhat/TextOCR-Dataset)
