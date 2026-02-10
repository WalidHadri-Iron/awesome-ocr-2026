# Scene Text Benchmarks

> Standard datasets for evaluating scene text detection and recognition in natural images with diverse text appearances, orientations, and environmental conditions.

## Introduction

Scene text benchmarks evaluate models on text captured in natural environments: street signs, storefronts, product labels, advertisement boards, and incidental text in everyday photographs. Unlike document OCR where text is typically horizontal, uniform, and high-quality, scene text presents extreme challenges: arbitrary orientations, perspective distortion, curved text, partial occlusion, complex backgrounds, variable lighting, and artistic fonts.

The evolution of scene text benchmarks tracks the field's progression from simple horizontal text to complex real-world scenarios. ICDAR 2013 focused on near-horizontal text with clear boundaries. ICDAR 2015 introduced oriented text and motion blur. Modern datasets like Total-Text (2017) and CTW1500 (2017) added curved text, while TextOCR (2021) scaled to massive size with 900K annotations. This progression reflects the shift from controlled detection to unconstrained scene understanding.

Scene text recognition is critical for applications spanning autonomous driving (reading traffic signs), augmented reality (translating foreign text in real-time), visual search (finding products by text), accessibility (reading text aloud for visually impaired users), and content moderation (detecting text in images). These benchmarks drive innovation in detection architectures, recognition models, and end-to-end systems that jointly solve both tasks.

## Core Scene Text Benchmarks

### Foundational Horizontal Text Datasets

**[ICDAR 2013 (Focused Scene Text)](icdar-2013.md)** (2013)
The ICDAR 2013 Robust Reading Competition dataset contains 229 training images and 233 test images with word-level annotations for near-horizontal text. Images are captured in natural scenes with moderate difficulty: mostly horizontal text, clear backgrounds, and good resolution. ICDAR 2013 established baseline evaluation protocols still used today.

**Key characteristics:**
- Focus: Horizontal, well-defined text regions
- Annotation: Word-level bounding boxes (axis-aligned rectangles)
- Challenge: Moderate occlusion, lighting variation
- Legacy: Standard baseline for comparing detection methods

### Multi-Oriented Text Datasets

**[ICDAR 2015 (Incidental Scene Text)](icdar-2015.md)** (2015)
ICDAR 2015 introduced incidental text captured with wearable cameras, featuring oriented text, motion blur, small text, and irregular spacing. The dataset contains 1,000 training images and 500 test images with quadrilateral annotations enabling arbitrary orientation representation.

**Key characteristics:**
- Focus: Oriented text, motion blur, incidental capture
- Annotation: Quadrilateral word-level bounding boxes
- Challenge: Small text, perspective distortion, blur
- Innovation: Shifted focus from horizontal to arbitrary orientation

### Curved and Irregular Text Datasets

**[Total-Text](total-text.md)** (2017)
Total-Text pioneered curved text evaluation with 1,555 images (1,255 train, 300 test) featuring horizontal, multi-oriented, and curved text instances. Annotations include both polygons and Bezier curve representations, enabling precise curved text localization.

**Key characteristics:**
- Focus: Curved text (circular, wavy, perspective-warped)
- Annotation: Polygon and Bezier curve representations
- Challenge: Arbitrary curvature, complex backgrounds
- Application: Product labels, artistic signage, cylindrical objects

**[CTW1500 (Curved Text in the Wild)](ctw1500.md)** (2017)
CTW1500 contains 1,500 images (1,000 train, 500 test) with 10,751 text instances, including 3,530 curved instances. Annotations use 14-point polygons to approximate curved text regions, balancing precision and computational efficiency.

**Key characteristics:**
- Focus: Long curved text in natural scenes
- Annotation: 14-point polygons
- Challenge: Extreme curvature, variable text length
- Scale: Larger than Total-Text with more curved instances

### Large-Scale and Diverse Datasets

**[COCO-Text](coco-text.md)** (2016)
COCO-Text extends the MS COCO dataset with text annotations, containing 63,686 images with 173,589 text instances. It's the largest scene text dataset by image count, featuring diverse scenes: indoor/outdoor, day/night, various object contexts.

**Key characteristics:**
- Focus: Text in context of objects and scenes
- Annotation: Machine-printed vs. handwritten labels
- Challenge: Extreme scale, diverse contexts, class imbalance
- Unique: Integrates with COCO object detection

**[TextOCR](textocr.md)** (2021)
TextOCR is built on OpenImages and contains 28,134 images with 900,000+ annotated words, making it the largest scene text recognition dataset. Unlike detection-focused datasets, TextOCR provides complete text transcriptions for all instances, enabling end-to-end evaluation.

**Key characteristics:**
- Focus: Recognition at scale with diverse text content
- Annotation: Full transcriptions for all text instances
- Challenge: Massive scale, vocabulary size, real-world diversity
- Application: Training data-hungry deep learning models

## Benchmark Comparison

| Dataset | Images | Text Instances | Year | Orientation | Annotation | Primary Task |
|---------|--------|----------------|------|-------------|------------|--------------|
| [ICDAR 2013](icdar-2013.md) | 462 | ~5,000 | 2013 | Horizontal | Rectangle | Detection |
| [ICDAR 2015](icdar-2015.md) | 1,500 | ~17,000 | 2015 | Multi-oriented | Quadrilateral | Detection |
| [COCO-Text](coco-text.md) | 63,686 | 173,589 | 2016 | Multi-oriented | Polygon | Detection |
| [Total-Text](total-text.md) | 1,555 | ~11,000 | 2017 | Curved | Polygon/Bezier | Detection |
| [CTW1500](ctw1500.md) | 1,500 | 10,751 | 2017 | Curved | 14-point polygon | Detection |
| [TextOCR](textocr.md) | 28,134 | 900,000+ | 2021 | Multi-oriented | Polygon + text | Recognition |

## Task Categories

### 1. Text Detection
**Goal:** Localize all text regions in an image with bounding boxes or polygons.

**Evaluation:**
- Precision: Fraction of detected regions that are correct (IoU ≥ threshold)
- Recall: Fraction of ground truth regions detected
- F1-score: Harmonic mean of precision and recall
- Standard IoU threshold: 0.5

**Benchmarks:** All scene text datasets support detection evaluation

**Challenges:**
- Multi-scale text (large signage vs. small labels)
- Arbitrary orientations and curvature
- Distinguishing text from texture
- Handling dense/overlapping text

### 2. Text Recognition
**Goal:** Transcribe detected text regions into character sequences.

**Evaluation:**
- Word-level accuracy: Percentage of correctly recognized words
- Character Error Rate (CER): Edit distance at character level
- 1 - Normalized Edit Distance (1-NED): Normalized similarity score

**Benchmarks:** ICDAR datasets (cropped words), TextOCR (full transcriptions)

**Challenges:**
- Low resolution and blur
- Perspective distortion
- Artistic/stylized fonts
- Handling irregular orientations

### 3. End-to-End Recognition
**Goal:** Detect and recognize all text in an image without intermediate cropping.

**Evaluation:**
- End-to-end word accuracy: Text must be correctly localized AND recognized
- Often more challenging than isolated detection or recognition
- Some methods allow "generic" matching where any correct detection counts

**Benchmarks:** ICDAR 2013, ICDAR 2015, Total-Text (with recognition annotations)

**Challenges:**
- Joint optimization of detection and recognition
- Computational efficiency for real-time applications
- Handling variable-length text sequences

## Evaluation Protocols

### Detection Evaluation (DetEval)
ICDAR competitions established DetEval protocol:
- **One-to-one matching:** Each detection matches at most one ground truth
- **IoU threshold:** Typically 0.5 for valid match
- **Area-based precision/recall:** Weight matches by area overlap
- **Hmean:** Harmonic mean of precision and recall (F1-score)

**Variants:**
- **TIoU-Hmean:** Total IoU across all matches
- **Polygon IoU:** For curved text, compute IoU of polygons rather than rectangles

### Recognition Evaluation
**Strong matching:** Exact character-by-character match (case-insensitive, ignore punctuation)
**Weak matching:** Allow minor errors using edit distance threshold
**Lexicon-based:** Recognition with predefined vocabulary (easier)
**Lexicon-free:** Open-vocabulary recognition (harder, more realistic)

### End-to-End Evaluation
Combine detection and recognition: a word is correct only if:
1. Detected with IoU ≥ threshold (typically 0.5)
2. Recognized text exactly matches ground truth

Report precision, recall, and F1 at both detection-only and end-to-end levels.

## Selecting the Right Benchmark

**For Baseline Comparison:**
- Start with **ICDAR 2013** for horizontal text
- Progress to **ICDAR 2015** for oriented text
- Standard benchmarks ensure reproducibility

**For Curved Text:**
- **Total-Text** for diverse curved text types
- **CTW1500** for long curved text instances
- Choose based on target application (product labels vs. signage)

**For Large-Scale Training:**
- **TextOCR** for recognition model training (900K annotations)
- **COCO-Text** for detection pre-training (63K images)
- Use to pre-train before fine-tuning on specific benchmarks

**For Comprehensive Evaluation:**
Report results on multiple benchmarks:
- **ICDAR 2013 + 2015:** Standard baselines
- **Total-Text or CTW1500:** Curved text capability
- **TextOCR:** Real-world generalization

**For Specific Applications:**
- **Autonomous driving:** ICDAR 2015 (motion blur, incidental text)
- **AR translation:** Total-Text (curved, perspective-warped)
- **Visual search:** COCO-Text (text in context of objects)

## Common Challenges in Scene Text

### Visual Challenges
- **Low resolution:** Small text, distant capture
- **Blur:** Motion blur, out-of-focus
- **Occlusion:** Partial text visibility
- **Lighting:** Shadows, reflections, glare
- **Perspective distortion:** Viewing angle effects

### Text Characteristics
- **Curvature:** Circular, wavy, perspective-warped
- **Orientation:** Arbitrary rotation, vertical text
- **Stylization:** Artistic fonts, decorative text
- **Multilingual:** Mixed scripts (Latin, Chinese, Arabic)

### Annotation Challenges
- **Ambiguity:** What counts as text? (logos, texture)
- **Boundary definition:** Tight boxes vs. loose boxes
- **Curved text representation:** Polygons vs. Bezier curves
- **Transcription errors:** Human annotation mistakes

### Dataset Biases
- **Geographic bias:** Most datasets from US/China
- **Language bias:** Predominantly English text
- **Context bias:** Street scenes over-represented
- **Quality bias:** High-quality images over-represented

## Historical Evolution

**2003-2010: Early benchmarks**
- Small datasets (hundreds of images)
- Controlled capture conditions
- Focus: Horizontal text, uniform fonts
- Example: ICDAR 2003 (258 training images)

**2011-2015: Multi-oriented text**
- Larger scale (thousands of images)
- Incidental text capture
- Focus: Arbitrary orientation, real-world conditions
- Example: ICDAR 2013 (462 images), ICDAR 2015 (1,500 images)

**2016-2018: Curved text and scale**
- Focus: Complex text shapes, massive scale
- Polygon annotations, curved representations
- Example: COCO-Text (63K images), Total-Text (curved)

**2019-2021: Recognition at scale**
- Massive transcription datasets
- Focus: End-to-end recognition, vocabulary diversity
- Example: TextOCR (900K words)

**2022-2025: VLM-based scene text understanding**
- Beyond detection/recognition to scene understanding
- Integration with vision-language models
- Context-aware text interpretation

## Recent Trends (2024-2025)

**Transformer-Based Detection**
Models like TESTR and DeepSolo achieve state-of-the-art results by treating text detection as a set prediction problem.

**End-to-End Spotters**
Single-stage models that directly output text without separate detection and recognition stages, improving speed and accuracy.

**Synthetic Data Pre-Training**
Large-scale synthetic datasets (SynthText, SynthAdd) used for pre-training before fine-tuning on real benchmarks.

**Multilingual Benchmarks**
Datasets covering non-Latin scripts: Arabic, Chinese, Hindi, enabling cross-lingual evaluation.

**Video Scene Text**
Extending static image benchmarks to video with temporal consistency and tracking requirements.

## Performance Trends

### ICDAR 2013 (Horizontal Text)
- 2013 baseline: ~70% F1
- 2018 SOTA: ~93% F1
- 2023 SOTA: ~96% F1
- Near-saturated, focus shifted to harder datasets

### ICDAR 2015 (Oriented Text)
- 2015 baseline: ~60% F1
- 2020 SOTA: ~88% F1
- 2024 SOTA: ~92% F1
- Still improving, harder than ICDAR 2013

### Total-Text (Curved Text)
- 2017 baseline: ~40% F1
- 2020 SOTA: ~75% detection, ~65% end-to-end
- 2024 SOTA: ~88% detection, ~78% end-to-end
- Curved text remains challenging

### TextOCR (Large-Scale Recognition)
- 2021 baseline: ~50% word accuracy
- 2024 SOTA: ~75% word accuracy
- Large vocabulary and diverse text styles pose ongoing challenges

## See Also

- [Metrics Overview](../metrics/overview.md) — CER, WER, F1, and detection metrics
- [Document Benchmarks Overview](../document-benchmarks/overview.md) — Structured document datasets
- [VLM Benchmarks Overview](../vlm-benchmarks/overview.md) — Vision-language model evaluation
- [Scene Text Leaderboard](../leaderboards/scene-text.md) — Current top models
- [Detection Models](../../models/scene-text/detection/overview.md) — Text detection architectures
- [Recognition Models](../../models/scene-text/recognition/overview.md) — Text recognition architectures
