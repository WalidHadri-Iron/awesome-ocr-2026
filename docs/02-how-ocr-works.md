# How OCR Works

> A technical guide to OCR pipelines — from classical preprocessing to vision-language models.

This document explains **how** different OCR systems work at a technical level. For historical context, see [History of OCR](01-history-of-ocr.md). For choosing the right tool, see [Comparisons](../comparisons/).

---

## 1. Overview

### What OCR Actually Does

OCR transforms images containing text into machine-readable characters:

```
Image → Pixel Analysis → Symbol Detection → Character Mapping → Text Output
```

At its core, OCR answers: **"What characters appear in this image, and where?"**

### What OCR Is Not

OCR by itself does **not** provide:
- **Semantic understanding** — OCR reads "Invoice Total: $500" but doesn't know it's a payment amount
- **Information extraction** — That requires additional Key Information Extraction (KIE) systems
- **Document classification** — Determining document type is a separate task
- **Question answering** — Understanding *meaning* requires Document AI or VLMs

> **Note:** Modern VLM-based OCR blurs these boundaries by combining reading with understanding.

### Two Main Paradigms

| Paradigm | How It Works | Examples |
|----------|--------------|----------|
| **Modular Pipeline** | Separate stages: preprocess → detect → recognize → post-process | Tesseract, PaddleOCR, EasyOCR |
| **End-to-End** | Single model handles detection + recognition jointly | TrOCR, Donut, VLM-based OCR |

### Where OCR Sits in the Stack

```
┌─────────────────────────────────────────────────┐
│           Document Intelligence                  │
│  (Question Answering, Summarization, Reasoning)  │
├─────────────────────────────────────────────────┤
│           Information Extraction                 │
│  (Key-Value Pairs, Entity Recognition, Tables)   │
├─────────────────────────────────────────────────┤
│           Layout Analysis                        │
│  (Regions, Reading Order, Structure)             │
├─────────────────────────────────────────────────┤
│           OCR (Text Recognition)                 │  ← This document
│  (Characters, Words, Lines)                      │
├─────────────────────────────────────────────────┤
│           Text Detection                         │
│  (Bounding Boxes, Polygons)                      │
├─────────────────────────────────────────────────┤
│           Image Preprocessing                    │
│  (Binarization, Deskew, Denoise)                 │
└─────────────────────────────────────────────────┘
```

---

## 2. Classical & Modular OCR Pipeline

The traditional OCR pipeline processes images through discrete stages. This approach dominated from the 1980s through the deep learning era and remains common in production systems.

### 2.1 Image Preprocessing

**Goal:** Improve image quality before text detection/recognition.

#### Binarization (Thresholding)

Converts grayscale/color images to black-and-white (binary). This simplifies subsequent processing.

| Method | Type | How It Works | Best For |
|--------|------|--------------|----------|
| **Otsu** | Global | Finds optimal threshold by maximizing between-class variance | Evenly lit documents |
| **Sauvola** | Local/Adaptive | Calculates threshold for each pixel based on local mean and standard deviation | Uneven lighting, shadows |
| **Niblack** | Local/Adaptive | Similar to Sauvola but without standard deviation normalization | Historical documents |
| **Bradley** | Local/Adaptive | Uses integral images for fast local mean calculation | Real-time applications |

**Otsu** is fast (global threshold) but fails on unevenly illuminated images.  
**Sauvola** handles shadows and lighting variations but is slower.

> **Modern Note:** Deep learning OCR systems (Tesseract 4+, PaddleOCR) often skip explicit binarization — the neural network learns to handle varying image conditions directly.

#### Other Preprocessing Steps

| Step | Purpose | Technique |
|------|---------|-----------|
| **Grayscale conversion** | Reduce color to intensity | RGB → Grayscale (weighted average) |
| **Deskewing** | Correct rotation | Hough transform, projection profile analysis |
| **Noise removal** | Remove speckles, artifacts | Median filter, morphological operations |
| **Resolution normalization** | Ensure consistent DPI | Typically upscale to 300 DPI minimum |
| **Border removal** | Eliminate dark scan borders | Contour detection, cropping |

### 2.2 Page Layout Analysis (Document OCR)

**Goal:** Understand document structure before recognizing text.

> **Scope:** This applies to **document OCR** (scanned pages, PDFs). Scene text OCR skips this step.

#### Layout Analysis Tasks

| Task | What It Does |
|------|--------------|
| **Page segmentation** | Divide page into regions (text blocks, images, tables) |
| **Text block detection** | Identify rectangular areas containing text |
| **Text line segmentation** | Split blocks into individual lines |
| **Reading order determination** | Establish logical sequence (columns, headers, footnotes) |

#### Classical Algorithms

- **Projection profiles** — Count black pixels horizontally/vertically to find gaps
- **XY-Cut** — Recursively split page at whitespace
- **Docstrum** — Cluster nearby connected components
- **RLSA (Run-Length Smoothing Algorithm)** — Connect horizontally/vertically adjacent pixels

### 2.3 Text Detection (Localization)

**Goal:** Find *where* text appears in the image.

> **Important:** Detection ≠ Recognition. Detection finds text regions; recognition reads them.

#### Classical Approach: Connected Component Analysis

1. Binarize image
2. Find connected regions of foreground pixels
3. Filter by size, aspect ratio, stroke width
4. Group into words/lines based on proximity

**Limitation:** Fails on complex backgrounds, touching characters, or degraded images.

#### Learned Detectors (Deep Learning)

Modern text detection uses neural networks trained on labeled datasets:

| Model | Year | Approach | Key Innovation |
|-------|------|----------|----------------|
| **EAST** | 2017 | Regression | Direct prediction of rotated bounding boxes; ~13 FPS |
| **CRAFT** | 2019 | Character-level | Predicts character regions + affinity (links between characters) |
| **DBNet** | 2019 | Segmentation | Differentiable binarization; learns optimal threshold |
| **PSENet** | 2019 | Segmentation | Progressive scale expansion for touching text |
| **TextBPN++** | 2021 | Boundary | Predicts text boundary points (polygons) |

#### Output Formats

| Format | Shape | Best For |
|--------|-------|----------|
| **Axis-aligned bounding box** | Rectangle (x, y, w, h) | Horizontal text |
| **Rotated bounding box** | Rectangle + angle | Rotated text |
| **Quadrilateral** | 4 corner points | Perspective distortion |
| **Polygon** | N points | Curved/irregular text |
| **Mask** | Pixel-level | Arbitrary shapes |

### 2.4 Text Recognition

**Goal:** Convert detected text regions into character sequences.

#### Classical: Character Segmentation

1. Segment text line into individual characters
2. Extract features (projection profiles, contours, zoning)
3. Classify each character using template matching or statistical models

**Limitation:** Fails on touching characters, variable spacing, cursive/handwriting.

#### Modern: Sequence Recognition

Instead of segmenting characters, treat text recognition as a **sequence-to-sequence** problem:

```
Image (text line) → Feature sequence → Character sequence
```

**CNN → RNN → CTC Architecture:**

```
┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐
│  Image  │ ──► │   CNN   │ ──► │ BiLSTM  │ ──► │   CTC   │ ──► Text
│ (HxWxC) │     │(features)│    │(sequence)│    │(decode) │
└─────────┘     └─────────┘     └─────────┘     └─────────┘
```

**CNN → Transformer → CTC:**

```
┌─────────┐     ┌─────────┐     ┌─────────────┐     ┌─────────┐
│  Image  │ ──► │   CNN   │ ──► │ Transformer │ ──► │   CTC   │ ──► Text
│ (HxWxC) │     │(features)│    │  (encoder)  │     │(decode) │
└─────────┘     └─────────┘     └─────────────┘     └─────────┘
```

#### Handling Challenges

| Challenge | Solution |
|-----------|----------|
| **Variable length text** | CTC loss handles alignment automatically |
| **Irregular text (curved)** | Spatial Transformer Network (STN) for rectification |
| **Vertical text** | Rotate input or use vertical-aware models |
| **Multi-line** | Process line by line after detection |

### 2.5 Post-Processing

**Goal:** Improve raw OCR output quality.

#### Language Models & Dictionaries

- **N-gram models** — Correct unlikely character sequences
- **Lexicon lookup** — Match against known word lists
- **Spell checking** — Suggest corrections for invalid words

#### Confidence Scoring

OCR engines typically output confidence values:
- **Character-level** — Probability for each character
- **Word-level** — Aggregated word confidence
- **Line/page-level** — Overall quality estimate

#### Output Formats

| Format | Description | Use Case |
|--------|-------------|----------|
| **Plain text** | Raw character string | Simple extraction |
| **hOCR** | HTML with bounding boxes | Web-compatible, preserves layout |
| **ALTO XML** | Library/archive standard | Digital preservation |
| **PAGE XML** | Research standard | Ground truth, evaluation |
| **JSON** | Structured data | API responses, integration |

---

## 3. Deep Learning OCR (Recognition-Focused)

### 3.1 CNN + LSTM + CTC

The **CRNN (Convolutional Recurrent Neural Network)** architecture, introduced in 2015, became the standard for text recognition.

#### Architecture Breakdown

**1. CNN (Feature Extraction)**
- Input: Text line image (fixed height, variable width)
- Output: Feature map (sequence of feature vectors)
- Typically: VGG-like or ResNet backbone

**2. BiLSTM (Sequence Modeling)**
- Input: Feature sequence from CNN
- Output: Per-timestep predictions
- Captures context in both directions

**3. CTC (Connectionist Temporal Classification)**
- Handles variable-length alignment without explicit segmentation
- Introduces "blank" token for repeated characters and gaps
- Loss function sums over all valid alignments

#### Why CTC Matters

Before CTC, OCR required:
- Manual character segmentation
- Character-level annotations for training
- Fixed-length outputs

CTC enables:
- **Segmentation-free recognition** — No need to pre-segment characters
- **Alignment-free training** — Only need image + transcript pairs
- **Variable-length output** — Handles any text length

#### CTC Decoding Example

```
Network output:  [-, h, h, -, e, -, l, l, l, -, l, -, o, -, -]
After collapse:  [h, e, l, l, o]
Final text:      "hello"
```

The blank token (`-`) separates repeated characters and fills gaps.

### 3.2 Attention-Based Recognition

An alternative to CTC that uses an **encoder-decoder** architecture with attention.

#### How It Works

```
┌─────────┐     ┌─────────────┐     ┌─────────────┐
│ Encoder │ ──► │  Attention  │ ──► │   Decoder   │ ──► Text
│  (CNN)  │     │ (alignment) │     │ (autoregressive)
└─────────┘     └─────────────┘     └─────────────┘
```

- **Encoder:** CNN extracts visual features
- **Attention:** Learns which image regions correspond to each output character
- **Decoder:** Generates text one character at a time (autoregressive)

#### CTC vs Attention

| Aspect | CTC | Attention |
|--------|-----|-----------|
| **Alignment** | Implicit (summed over paths) | Explicit (learned attention weights) |
| **Decoding** | Non-autoregressive (parallel) | Autoregressive (sequential) |
| **Speed** | Faster inference | Slower (sequential generation) |
| **Accuracy** | Good for regular text | Better for irregular/curved text |
| **Training** | Simpler | Requires more data |
| **Failure mode** | May repeat/skip characters | May hallucinate or get stuck |

#### When to Use Each

- **CTC:** Printed text, documents, speed-critical applications
- **Attention:** Scene text, handwriting, curved text, complex layouts

---

## 4. Transformer-Based OCR

Transformers, originally designed for NLP, were adapted for OCR starting around 2021.

### Architecture

**Vision Transformer (ViT) Encoder:**
- Splits image into patches (e.g., 16×16 pixels)
- Flattens patches into sequence of tokens
- Applies transformer encoder (self-attention)

**Text Transformer Decoder:**
- Generates output text autoregressively
- Cross-attention attends to encoder output
- Can be initialized from pretrained language models (e.g., RoBERTa)

```
┌─────────┐     ┌───────────────┐     ┌───────────────┐
│  Image  │ ──► │ ViT Encoder   │ ──► │ Text Decoder  │ ──► Text
│ patches │     │(self-attention)│    │(cross-attention)│
└─────────┘     └───────────────┘     └───────────────┘
```

### Key Models

| Model | Year | Architecture | Notes |
|-------|------|--------------|-------|
| **TrOCR** | 2021 | ViT + RoBERTa decoder | First fully transformer OCR |
| **SVTR** | 2022 | Single visual transformer | No separate decoder |
| **PARSeq** | 2022 | ViT + permutation training | State-of-the-art scene text |
| **Donut** | 2022 | Swin Transformer + decoder | Document understanding without OCR |

### Self-Attention vs Recurrence

| Aspect | LSTM (Recurrent) | Transformer (Self-Attention) |
|--------|------------------|------------------------------|
| **Long-range dependencies** | Difficult (vanishing gradients) | Easy (direct attention) |
| **Parallelization** | Sequential (slow training) | Fully parallel |
| **Positional awareness** | Implicit in recurrence | Explicit positional encoding |
| **Memory** | Fixed hidden state | Attends to full sequence |

### Strengths and Limitations

**Strengths:**
- Better handling of long text sequences
- More parallelizable training
- Strong pretrained initializations available
- Superior on irregular/artistic text

**Limitations:**
- Higher computational cost
- Quadratic memory in sequence length
- Requires more training data
- Larger model sizes

---

## 5. VLM-Based OCR (Multimodal OCR)

Vision-Language Models represent the latest paradigm shift in OCR.

### What Makes VLM OCR Different

| Traditional OCR | VLM OCR |
|-----------------|---------|
| Separate detection → recognition pipeline | Unified perception + generation |
| Explicit "text recognition" module | No dedicated OCR component |
| Character/word-level output | Structured output (Markdown, JSON, HTML) |
| Rule-based post-processing | Language model handles corrections |
| Task-specific training | General visual understanding |

### Architecture

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│   Vision    │ ──► │  Projection  │ ──► │     LLM     │ ──► Text
│  Encoder    │     │    Layer     │     │   Decoder   │
│ (ViT/CLIP)  │     │  (adapter)   │     │(7B-70B params)│
└─────────────┘     └──────────────┘     └─────────────┘
```

- **Vision Encoder:** Extracts visual features (often frozen CLIP or SigLIP)
- **Projection Layer:** Maps visual features to LLM embedding space
- **LLM Decoder:** Generates text based on visual input + text prompt

### Prompt-Based OCR

VLMs use natural language instructions:

```
User: "Extract all text from this image in Markdown format"
VLM: "# Invoice\n\n**Date:** January 15, 2025\n**Total:** $1,234.56\n\n| Item | Qty | Price |..."
```

### Structured Output Capabilities

| Output Type | Description |
|-------------|-------------|
| **Plain text** | Raw transcription |
| **Markdown** | Preserves headers, lists, formatting |
| **HTML** | Table structure with tags |
| **JSON** | Key-value extraction |
| **LaTeX** | Mathematical equations |

### Hallucination Risk

VLMs can generate plausible but incorrect text — a critical concern for OCR.

**Mitigation strategies:**
- Lower temperature during generation
- Constrained decoding (limit vocabulary)
- Confidence thresholding
- Human verification for critical applications
- Ensemble with traditional OCR

> **Trade-off:** VLM OCR trades deterministic accuracy for flexibility and reasoning capability.

---

## 6. Multilingual & Writing Systems

OCR difficulty varies dramatically by writing system.

### Writing System Challenges

| Writing System | Examples | Challenges |
|----------------|----------|------------|
| **Latin** | English, French, German | Relatively simple; good OCR support |
| **Cyrillic** | Russian, Bulgarian | Similar to Latin; well-supported |
| **CJK** | Chinese, Japanese, Korean | Large character sets (thousands); variable density |
| **Arabic** | Arabic, Persian, Urdu | Right-to-left; connected script; contextual forms |
| **Devanagari** | Hindi, Sanskrit | Complex ligatures; diacritics above/below |
| **Thai** | Thai | No word boundaries; tone marks |

### Specific Challenges

**Right-to-Left (RTL) Scripts:**
- Text direction must be detected
- Mixed RTL/LTR (e.g., Arabic with English) requires bidirectional handling
- Examples: Arabic, Hebrew, Persian

**Vertical Text:**
- Common in CJK documents (traditional Japanese, Chinese)
- Requires rotation or vertical-aware models

**Ligatures & Diacritics:**
- Arabic: Characters change shape based on position (initial, medial, final, isolated)
- Indic scripts: Complex consonant clusters
- Accented characters: May be separate glyphs or combined

**Handwriting vs Print:**
- Printed text: Consistent, limited variation
- Handwriting: Highly variable, personal style, connected strokes

### Why Multilingual OCR Is Hard

1. **Training data scarcity** — Many languages lack labeled OCR datasets
2. **Character set size** — Chinese has 50,000+ characters vs 26 for English
3. **Contextual shaping** — Some scripts require context-aware rendering
4. **Mixed scripts** — Documents may contain multiple languages/scripts

---

## 7. Document OCR vs Scene Text OCR

These are fundamentally different problems despite sharing the "OCR" label.

### Comparison

| Aspect | Document OCR | Scene Text OCR |
|--------|--------------|----------------|
| **Environment** | Controlled (scanned pages) | Uncontrolled (real-world photos) |
| **Background** | White/uniform | Complex, cluttered |
| **Text orientation** | Horizontal (usually) | Any angle, curved |
| **Font variety** | Limited, standard fonts | Unlimited, artistic |
| **Image quality** | High resolution, clean | Variable, blur, noise |
| **Perspective** | None (2D scan) | Perspective distortion common |
| **Examples** | PDFs, forms, books | Signs, products, license plates |

### Document OCR Challenges

- **Layout complexity** — Multi-column, tables, forms
- **Low-quality scans** — Faded, stained, crumpled
- **Handwritten annotations** — Mixed print/handwriting
- **Historical documents** — Old fonts, degraded paper

### Scene Text Challenges

- **Perspective distortion** — Text at angles
- **Background clutter** — Text among other objects
- **Partial occlusion** — Text behind objects
- **Motion blur** — Moving camera or subject
- **Illumination variation** — Shadows, highlights, reflections
- **Artistic fonts** — Stylized, decorative text

### Different Model Requirements

**Document OCR:**
- Layout analysis is critical
- High accuracy on standard fonts
- Fast batch processing
- Structured output (preserving layout)

**Scene Text OCR:**
- Robust detection in complex backgrounds
- Handle arbitrary orientations
- Work with low-resolution/blurry images
- Single-word or short-phrase focus

---

## 8. Failure Modes & Error Sources

Understanding where OCR fails helps choose the right approach.

### Detection Errors

| Error Type | Cause | Impact |
|------------|-------|--------|
| **Missed text** | Low contrast, small size, unusual font | Words not extracted |
| **False positives** | Texture/patterns mistaken for text | Garbage in output |
| **Split detections** | Large spacing, multi-line | Words broken apart |
| **Merged detections** | Tight spacing | Multiple words joined |
| **Wrong boundaries** | Complex layouts | Partial words, extra characters |

### Recognition Errors

| Error Type | Common Confusions | Examples |
|------------|-------------------|----------|
| **Similar characters** | 0/O, 1/l/I, rn/m, cl/d | "hello" → "he11o" |
| **Missing characters** | Thin strokes, low contrast | "hello" → "helo" |
| **Extra characters** | Noise, artifacts | "hello" → "helllo" |
| **Wrong characters** | Ambiguous shapes | "hello" → "hella" |
| **Word substitution** | Language model bias | "teh" → "the" (over-correction) |

### Layout Errors

| Error Type | Cause | Result |
|------------|-------|--------|
| **Wrong reading order** | Complex multi-column layout | Text jumbled |
| **Missed columns** | Narrow gutters | Columns merged |
| **Table destruction** | Cell boundaries unclear | Data misaligned |
| **Header/footer mixing** | Not separated from body | Repeated in output |

### Language Model Bias

Post-processing language models can:
- **Over-correct** — Change correct but unusual words
- **Introduce bias** — Prefer common words over rare ones
- **Hallucinate** — Generate plausible but wrong text

### VLM-Specific Issues

| Issue | Description |
|-------|-------------|
| **Hallucination** | Generating text not present in image |
| **Repetition** | Getting stuck in loops |
| **Omission** | Skipping parts of the document |
| **Format confusion** | Wrong interpretation of tables/structure |
| **Inconsistency** | Different outputs for same input |

### Choosing OCR Based on Failure Tolerance

| Application | Failure Tolerance | Recommended Approach |
|-------------|-------------------|----------------------|
| **Legal documents** | Very low | Traditional OCR + human verification |
| **Financial data** | Low | High-accuracy OCR + validation rules |
| **Search indexing** | Medium | Fast OCR, errors acceptable |
| **Accessibility** | Medium | Balance speed/accuracy |
| **Research/exploration** | High | VLM-based for flexibility |

---

## 9. Summary: OCR Architectures Compared

### Visual Comparison

```
MODULAR PIPELINE OCR
┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│ Preproc. │ → │ Layout   │ → │ Detect   │ → │Recognize │ → │  Post-   │ → Text
│          │   │ Analysis │   │          │   │          │   │ Process  │
└──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘

END-TO-END DEEP LEARNING OCR
┌──────────┐   ┌────────────────────────────────┐   ┌──────────┐
│  Image   │ → │  Neural Network (detect+recog) │ → │  Output  │ → Text
│          │   │  CNN + LSTM/Transformer + CTC  │   │          │
└──────────┘   └────────────────────────────────┘   └──────────┘

VLM-BASED OCR
┌──────────┐   ┌──────────┐   ┌────────────────────────────────┐
│  Image   │ → │  Vision  │ → │         LLM Decoder            │ → Structured
│          │   │  Encoder │   │  (prompted text generation)    │   Output
└──────────┘   └──────────┘   └────────────────────────────────┘
```

### When to Use What

| Approach | Best For | Trade-offs |
|----------|----------|------------|
| **Modular Pipeline** | Control, interpretability, specific optimizations | Complex setup, error propagation |
| **End-to-End DL** | General text recognition, scene text | Requires training data, black box |
| **VLM-Based** | Structured output, reasoning, flexibility | Hallucination risk, slower, expensive |

---

## Further Reading

- [OCR Taxonomy](03-ocr-taxonomy.md) — Classification of all OCR approaches
- [Document vs Scene OCR](04-document-vs-scene-ocr.md) — Detailed comparison
- [Benchmarks and Metrics](09-benchmarks-and-metrics.md) — How to evaluate OCR
- [Failure Modes](11-failure-modes-and-evaluation.md) — Detailed error analysis

---

*Next: [OCR Taxonomy →](03-ocr-taxonomy.md)*