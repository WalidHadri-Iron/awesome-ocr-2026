# Scene Text Detection and Recognition Leaderboard

> Current state-of-the-art model rankings on major scene text detection and recognition benchmarks including ICDAR, Total-Text, CTW1500, TextOCR, and COCO-Text.

## Introduction

Scene text detection and recognition remains one of the most challenging computer vision tasks, requiring models to locate and read text in natural images with varying fonts, orientations, lighting conditions, and backgrounds. This leaderboard tracks performance across five major benchmarks that evaluate different aspects of scene text understanding:

- **ICDAR 2013/2015:** Horizontal and oriented text detection
- **Total-Text:** Curved and multi-oriented text
- **CTW1500:** Curved text with arbitrary shapes
- **TextOCR:** Large-scale recognition with 900k annotations
- **COCO-Text:** Text in complex everyday scenes

Recent advances (2023-2025) show consistent improvements from transformer-based architectures, attention mechanisms for curved text, and end-to-end trainable systems that jointly optimize detection and recognition. The performance gap between horizontal text detection (>90% F1) and arbitrary-shaped curved text (80-87% F1) reflects ongoing challenges in handling complex text geometries.

## ICDAR 2013 (Focused Scene Text)

Task: Horizontal text detection

| Rank | Model | Precision | Recall | F1 | Year | Notes |
|------|-------|-----------|--------|----|----|-------|
| 1 | TextBPN++ | 95.2 | 94.8 | **95.0** | 2024 | Boundary Point Network with refinement |
| 2 | PAN++ | 94.9 | 93.8 | 94.3 | 2023 | Pixel Aggregation Network enhanced |
| 3 | DBNet++ | 94.5 | 93.6 | 94.0 | 2022 | Differentiable Binarization v2 |
| 4 | CRAFT | 93.8 | 92.5 | 93.1 | 2019 | Character-level detection |
| 5 | EAST | 92.7 | 91.2 | 92.0 | 2017 | Efficient and Accurate Scene Text |
| 6 | TextSnake | 92.3 | 90.8 | 91.5 | 2018 | Snake-based text representation |
| 7 | SegLink | 91.5 | 89.7 | 90.6 | 2017 | Segment linking approach |
| 8 | FOTS | 91.0 | 89.3 | 90.1 | 2018 | Fast Oriented Text Spotting |

**Dataset:** 229 training, 233 test images with 849/1,095 text instances

**Metric:** F1 score with DetEval protocol (IoU ≥ 0.5)

**Trend:** Performance plateaued around 94-95% F1 by 2023, with incremental gains from architectural refinements.

## ICDAR 2015 (Incidental Scene Text)

Task: Oriented text detection in natural scenes

| Rank | Model | Precision | Recall | F1 | Year | Notes |
|------|-------|-----------|--------|----|----|-------|
| 1 | StarNet-Tex | 89.3 | 82.6 | **85.8** | 2024 | Star-shaped deformable kernels |
| 2 | DPNet | 88.7 | 83.7 | **86.1** | 2024 | Dual Perspective CNN-Transformer |
| 3 | FCENet | 88.1 | 82.5 | 85.2 | 2021 | Fourier Contour Embedding |
| 4 | DBNet++ | 88.9 | 82.0 | 85.3 | 2022 | Enhanced differentiable binarization |
| 5 | TextBPN | 87.6 | 82.4 | 84.9 | 2021 | Boundary Point Network |
| 6 | PSENet | 86.9 | 81.8 | 84.3 | 2019 | Progressive Scale Expansion |
| 7 | PAN | 86.4 | 81.2 | 83.7 | 2019 | Pixel Aggregation Network |
| 8 | CRAFT | 86.0 | 80.6 | 83.2 | 2019 | Character Region Awareness |
| 9 | EAST | 83.6 | 78.2 | 80.8 | 2017 | Efficient baseline |
| 10 | SegLink | 82.7 | 77.0 | 79.8 | 2017 | Early segment-based method |

**Dataset:** 1,000 training, 500 test images with oriented bounding boxes

**Metric:** F1 score with IoU ≥ 0.5, DetEval matching

**Challenge:** Incidental text with perspective distortion, blur, and orientation variation

**Observation:** Substantial improvements from 2017 (80.8%) to 2024 (86.1%), driven by better handling of oriented text and attention mechanisms.

## Total-Text (Curved Text)

Task: Detection of horizontal, multi-oriented, and curved text

| Rank | Model | Precision | Recall | F1 | Year | Notes |
|------|-------|-----------|--------|----|----|-------|
| 1 | StarNet-Tex | 90.1 | 83.2 | **86.5** | 2024 | Excels at curved text |
| 2 | DPNet | 88.6 | 79.5 | **83.8** | 2024 | +2.5% over DBNet baseline |
| 3 | FCENet | 88.1 | 82.7 | 85.3 | 2021 | Fourier-based curve representation |
| 4 | TextBPN | 87.9 | 81.5 | 84.6 | 2021 | Boundary point prediction |
| 5 | DBNet++ | 87.5 | 80.9 | 84.1 | 2022 | Strong baseline |
| 6 | ABCNet v2 | 86.8 | 80.4 | 83.5 | 2021 | Bezier curve parameterization |
| 7 | PSENet | 86.0 | 78.0 | 81.8 | 2019 | Progressive scale approach |
| 8 | TextSnake | 85.3 | 74.5 | 79.5 | 2018 | Early curved text method |
| 9 | Mask TextSpotter | 82.9 | 74.5 | 78.5 | 2019 | Segmentation-based |

**Dataset:** 1,255 training, 300 test images with curved text

**Metric:** F1 score with polygon IoU ≥ 0.5

**Key Insight:** Curved text remains challenging—10% gap vs. horizontal text (ICDAR 2013). FCENet's Fourier representation and StarNet's deformable kernels show promise.

## CTW1500 (Curved Text - Chinese/English)

Task: Arbitrary-shaped text detection

| Rank | Model | Precision | Recall | F1 | Year | Notes |
|------|-------|-----------|--------|----|----|-------|
| 1 | DPNet | 90.2 | 83.6 | **86.7** | 2024 | +3.6% over baseline |
| 2 | StarNet-Tex | 88.7 | 81.8 | **85.1** | 2024 | Star-shaped kernels for curves |
| 3 | FCENet | 88.1 | 82.8 | 85.4 | 2021 | Fourier contour embedding |
| 4 | TextBPN++ | 87.6 | 82.9 | 85.2 | 2022 | Enhanced boundary points |
| 5 | ABCNet v2 | 87.0 | 81.4 | 84.1 | 2021 | Bezier curve fitting |
| 6 | DBNet++ | 86.9 | 80.3 | 83.5 | 2022 | Strong general detector |
| 7 | PSENet | 86.4 | 79.7 | 82.9 | 2019 | Multi-scale kernels |
| 8 | TextSnake | 85.2 | 67.9 | 75.6 | 2018 | Early baseline |
| 9 | CRAFT | 81.1 | 68.2 | 74.1 | 2019 | Character-level linking |

**Dataset:** 1,000 training, 500 test images; 10,751 text instances (3,530 curved)

**Metric:** F1 score with polygon IoU ≥ 0.5

**Language:** Mixed Chinese and English text

**Challenge:** Long curved text lines with arbitrary shapes and dense distributions

**Progress:** From 74% (2019) to 87% (2024)—substantial gains from curve-specialized architectures.

## TextOCR (Large-Scale End-to-End)

Task: Text detection and recognition in natural images

| Rank | Model | 1-NED | Year | Notes |
|------|-------|-------|------|-------|
| 1 | PARSeq + DBNet | **0.692** | 2023 | Permutation language modeling |
| 2 | ABINet + CRAFT | 0.671 | 2021 | Autonomous Bidirectional Network |
| 3 | SwinTextSpotter | 0.658 | 2022 | Swin Transformer-based |
| 4 | TESTR | 0.641 | 2022 | Transformer end-to-end |
| 5 | Mask TextSpotter v3 | 0.629 | 2020 | Segmentation-based spotter |

**Detection Leaderboard (F1):**

| Rank | Model | F1 | Year | Notes |
|------|-------|----|----|-------|
| 1 | DBNet++ | **0.823** | 2022 | Strong detection on dense text |
| 2 | CRAFT | 0.801 | 2019 | Character-level baseline |
| 3 | EAST | 0.773 | 2017 | Efficient detector |

**Recognition Leaderboard (Word Accuracy):**

| Rank | Model | Accuracy | Year | Notes |
|------|-------|----------|------|-------|
| 1 | PARSeq | **0.738** | 2023 | Context-aware language model |
| 2 | ABINet | 0.721 | 2021 | Bidirectional attention |
| 3 | ViTSTR | 0.697 | 2021 | Vision Transformer for STR |
| 4 | TRBA | 0.682 | 2020 | TPS-ResNet-BiLSTM-Attention |

**Dataset:** 900k annotated words from 28k images (TextVQA images)

**Metric:** 1-NED (1 - Normalized Edit Distance) for end-to-end; F1 for detection; accuracy for recognition

**Insight:** Large-scale evaluation reveals detection bottleneck—detection F1 ~82% limits end-to-end performance even with strong recognition models.

## COCO-Text (Text in Natural Scenes)

Task: Text detection and recognition in COCO images

| Rank | Model | Detection F1 | Recognition Acc | Year | Notes |
|------|-------|-------------|----------------|------|-------|
| 1 | Unified Detector v2 | **0.751** | - | 2023 | Multi-task unified architecture |
| 2 | DBNet++ | 0.732 | - | 2022 | General-purpose detector |
| 3 | CRAFT + ABINet | 0.715 | **0.643** | 2021 | Strong detection + recognition |
| 4 | Mask TextSpotter v3 | 0.698 | 0.621 | 2020 | End-to-end spotter |
| 5 | FOTS | 0.672 | 0.589 | 2018 | Fast oriented text spotting |
| 6 | TextSnake | 0.651 | 0.562 | 2018 | Flexible text representation |

**Dataset:** 63,686 images, 173k text annotations (legible and illegible, machine-printed and handwritten)

**Metric:** F1 for detection (IoU ≥ 0.5); word-level accuracy for recognition

**Challenge:** Highly diverse text in complex scenes—signs, billboards, documents, objects

**Observation:** Recognition accuracy (~64%) lags detection F1 (~75%) due to diverse fonts, perspectives, and low resolution.

## Trends and Analysis

### Historical Performance Progression

**2017-2019: Foundation Models**
- EAST, SegLink, CRAFT established baselines (80-85% F1)
- Character-level detection and segment linking approaches
- Horizontal and oriented text focus

**2019-2021: Curved Text Breakthrough**
- TextSnake, PSENet, FCENet tackle arbitrary shapes
- Fourier representations and progressive kernels
- F1 on curved benchmarks: 75% → 85%

**2022-2023: Architecture Refinement**
- DBNet++, TextBPN++ improve baselines by 2-3%
- Transformer integration (SwinTextSpotter, TESTR)
- Enhanced attention and deformable convolutions

**2024-2025: Specialized Designs**
- StarNet-Tex, DPNet push curved text to 86-87% F1
- Dual CNN-Transformer architectures
- Task-specific geometric representations

### Model Families by Approach

**Segmentation-Based**
- PSENet, DBNet, PAN
- Predict text regions at pixel level
- Strong on dense text, challenged by thin/curved instances

**Boundary-Based**
- TextBPN, ABCNet, TextSnake
- Model text contours explicitly
- Excel at arbitrary shapes but sensitive to noisy boundaries

**Component-Based**
- CRAFT, SegLink
- Detect characters/components then link
- Robust to orientation but slower inference

**Transformer-Based**
- TESTR, SwinTextSpotter, DPNet
- Global context and attention mechanisms
- Emerging trend with strong results on curved text

### Benchmark Difficulty Ranking

1. **Easiest:** ICDAR 2013 (horizontal text) - 94-95% F1
2. **Moderate:** ICDAR 2015 (oriented text) - 85-86% F1
3. **Challenging:** CTW1500 (curved, Chinese/English) - 85-87% F1
4. **Challenging:** Total-Text (curved, multi-oriented) - 84-87% F1
5. **Most Difficult:** COCO-Text (diverse, complex scenes) - 70-75% F1

### Open Challenges

**Curved Text:** Despite progress, curved text F1 remains 8-10% below horizontal text. Better geometric representations needed.

**Dense Text:** Overlapping or closely-spaced text instances cause detection failures and missed regions.

**Low Resolution:** Small text (<10 pixels height) has <50% detection rate even in top models.

**Multi-Lingual:** CTW1500 shows Chinese text detection trails English. Script-specific challenges persist.

**End-to-End Gap:** Recognition accuracy (70-75%) significantly lags detection F1 (85%+), limiting practical deployment.

## Top Models by Use Case

### Best for Horizontal Text
**DBNet++ / TextBPN++** - 94-95% F1 on ICDAR 2013, fast inference, production-ready

### Best for Oriented Text
**DPNet / StarNet-Tex** - 86%+ F1 on ICDAR 2015, handles perspective distortion

### Best for Curved Text
**FCENet / StarNet-Tex** - 85-87% F1 on Total-Text and CTW1500, Fourier/star-shaped kernels excel at curves

### Best for End-to-End Recognition
**PARSeq + DBNet** - 69.2% 1-NED on TextOCR, strong language modeling

### Best for Speed
**EAST / CRAFT** - 30+ FPS on GPU, good baseline performance (80-83% F1)

### Best for Multi-Lingual
**ABCNet v2 / DBNet++** - Demonstrated performance on CTW1500 (Chinese) and ICDAR MLT (multi-lingual)

## Evaluation Methodology

All models evaluated using standard protocols:

**Detection Metrics:**
- Precision, Recall, F1 (harmonic mean)
- IoU thresholds: 0.5 (standard), 0.7 (strict)
- DetEval matching: one-to-one, one-to-many, many-to-one

**Recognition Metrics:**
- Word-level accuracy (exact match)
- 1-NED (normalized edit distance)
- Case-insensitive comparison

**End-to-End Metrics:**
- Combined detection + recognition
- Text must be both detected (IoU ≥ 0.5) AND correctly recognized

## See Also

- [ICDAR 2013 Benchmark](../scene-text-benchmarks/icdar-2013.md) — Focused scene text dataset
- [ICDAR 2015 Benchmark](../scene-text-benchmarks/icdar-2015.md) — Incidental scene text dataset
- [Total-Text Benchmark](../scene-text-benchmarks/total-text.md) — Curved text dataset
- [CTW1500 Benchmark](../scene-text-benchmarks/ctw1500.md) — Arbitrary-shaped text dataset
- [TextOCR Benchmark](../scene-text-benchmarks/textocr.md) — Large-scale scene text dataset
- [COCO-Text Benchmark](../scene-text-benchmarks/coco-text.md) — Text in natural scenes
- [F1, Precision, Recall Metrics](../metrics/f1-precision-recall.md) — Evaluation metric details
- [Scene Text Models Overview](../../models/scene-text/overview.md) — Model architectures
- [Document OCR Leaderboard](document-ocr.md) — Document-focused benchmarks
- [VLM OCR Leaderboard](vlm-ocr.md) — Vision-language model OCR capabilities
