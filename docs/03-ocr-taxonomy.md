# OCR Taxonomy

> A classification system for OCR tools and methods — organized by multiple dimensions.

This document provides a structured way to categorize OCR systems. Use it to understand where different tools fit and to choose the right approach for your use case.

---

## 1. Overview

OCR systems can be classified along multiple dimensions:

| Dimension | Question It Answers |
|-----------|---------------------|
| **Input Domain** | Where does the text come from? |
| **Text Type** | What kind of text is it? |
| **Pipeline Architecture** | How is the system structured? |
| **Detection Method** | How does it find text? |
| **Recognition Method** | How does it read text? |
| **Deployment Model** | How do you run it? |
| **Output Type** | What do you get back? |
| **Language Support** | What scripts can it handle? |

These dimensions are orthogonal — a single OCR system can be classified along each one.

---

## 2. By Input Domain

### Document OCR

Text from scanned pages, PDFs, forms, and structured documents.

| Characteristics | Examples |
|-----------------|----------|
| Controlled imaging (scanners) | Scanned contracts, invoices |
| White/uniform backgrounds | Tax forms, receipts |
| Standard fonts, horizontal text | Book pages, newspapers |
| Layout structure matters | Multi-column documents |

**Tools:** Tesseract, ABBYY FineReader, Google Document AI, AWS Textract, PaddleOCR

### Scene Text OCR

Text from photographs of real-world environments.

| Characteristics | Examples |
|-----------------|----------|
| Uncontrolled conditions | Street signs, storefronts |
| Complex backgrounds | Product labels, billboards |
| Arbitrary orientations | License plates, menus |
| Perspective distortion | Posters at angles |

**Tools:** CRAFT + recognition models, EasyOCR, PaddleOCR, scene text research models

### Video OCR

Text extracted from video frames.

| Characteristics | Examples |
|-----------------|----------|
| Temporal redundancy | News tickers, subtitles |
| Motion blur | Sports broadcasts |
| Frame-to-frame tracking | Overlay graphics |
| Lower resolution per frame | Security footage |

**Tools:** Specialized video OCR pipelines, frame extraction + standard OCR

### Handwriting Recognition

Conversion of handwritten text to digital characters.

| Subtype | Input | Description |
|---------|-------|-------------|
| **Online** | Pen strokes (real-time) | Captures stroke sequence, direction, pressure from stylus/tablet |
| **Offline** | Static images | Analyzes completed handwriting from scans or photos |

- **Online** is easier — stroke sequence provides temporal information
- **Offline** is harder — must infer structure from pixels alone

**Tools:** 
- Online: Apple Scribble, Windows Ink, Google Handwriting Input
- Offline: Transkribus, Google Cloud Vision, TrOCR (handwritten variant)

---

## 3. By Text Type

| Type | Description | Difficulty |
|------|-------------|------------|
| **Printed / Typewritten** | Machine-generated text with consistent fonts | Easiest |
| **Handwritten (print-style)** | Block letters, separated characters | Medium |
| **Handwritten (cursive)** | Connected script, personal style | Hard |
| **Mixed** | Printed forms with handwritten entries | Medium-Hard |
| **Stylized / Artistic** | Decorative fonts, logos, creative typography | Hard |
| **Degraded** | Faded, stained, damaged documents | Variable |

### Recognition Difficulty Factors

| Factor | Impact |
|--------|--------|
| Font consistency | Standard fonts easier than variable |
| Character separation | Isolated characters easier than connected |
| Baseline regularity | Straight lines easier than wavy |
| Stroke thickness | Consistent easier than variable |
| Background contrast | High contrast easier than low |

---

## 4. By Pipeline Architecture

### Modular Pipeline

Separate models for each stage, connected in sequence.

```
Image → Preprocess → Detect → Recognize → Post-process → Output
         (separate)   (separate)  (separate)   (separate)
```

| Pros | Cons |
|------|------|
| Each component can be optimized independently | Errors propagate between stages |
| Easier to debug and interpret | More complex system integration |
| Can swap components | Slower end-to-end |

**Examples:** Tesseract, PaddleOCR (PP-OCR), EasyOCR, DocTR

### Two-Stage (Shared Backbone)

Detection and recognition share feature extraction, with separate heads.

```
Image → Shared CNN Backbone → Detection Head → Recognition Head → Output
```

| Pros | Cons |
|------|------|
| More efficient than fully separate | Still two distinct tasks |
| Shared features improve both tasks | Training is more complex |

**Examples:** FOTS (Fast Oriented Text Spotting), Mask TextSpotter

### End-to-End

Single model handles detection and recognition jointly.

```
Image → Single Neural Network → Text + Locations
```

| Pros | Cons |
|------|------|
| Jointly optimized | Harder to debug |
| Simpler deployment | Less interpretable |
| No error propagation | Requires more training data |

**Examples:** ABCNet, TESTR, some Donut variants

### VLM-Based

Vision encoder feeds into large language model decoder.

```
Image → Vision Encoder → Projection → LLM Decoder → Structured Output
```

| Pros | Cons |
|------|------|
| Handles complex layouts | Hallucination risk |
| Structured output (JSON, Markdown) | Higher compute cost |
| Reasoning capability | Less deterministic |

**Examples:** GPT-4V, Gemini, Claude, Qwen-VL, GOT-OCR, OmniParser

---

## 5. By Text Detection Method

### Regression-Based

Directly predict bounding box coordinates.

| Model | Year | Key Idea |
|-------|------|----------|
| **EAST** | 2017 | Pixel-level prediction of rotated boxes; fast (~13 FPS) |
| **TextBoxes** | 2017 | Modified SSD with text-specific aspect ratios |
| **TextBoxes++** | 2018 | Added rotation for multi-oriented text |

**Characteristics:**
- Simple post-processing (NMS)
- Fast inference
- Struggles with arbitrary shapes (curved text)

### Segmentation-Based

Predict pixel-level masks, then extract text regions.

| Model | Year | Key Idea |
|-------|------|----------|
| **PSENet** | 2019 | Progressive scale expansion — starts with small kernels, expands outward |
| **PAN** | 2019 | Pixel aggregation network — faster post-processing than PSENet |
| **DBNet** | 2019 | Differentiable binarization — learns adaptive threshold per pixel |
| **DBNet++** | 2022 | Improved DBNet with adaptive scale fusion |

**Characteristics:**
- Better for arbitrary shapes
- More complex post-processing
- Handles curved and irregular text well

### Character-Level

Predict individual character regions and their connections.

| Model | Year | Key Idea |
|-------|------|----------|
| **CRAFT** | 2019 | Predicts character regions + affinity (links between characters) |

**Characteristics:**
- Weakly supervised (trained with word-level labels)
- Good for text with variable spacing
- Naturally handles word grouping

### Boundary-Based

Predict text boundary points directly.

| Model | Year | Key Idea |
|-------|------|----------|
| **TextBPN++** | 2021 | Predicts polygon control points for text boundaries |
| **ABCNet** | 2020 | Uses Bezier curves for curved text boundaries |

**Characteristics:**
- Precise boundary fitting
- Works well for curved text
- More complex than box regression

### Detection Output Formats

| Format | Shape | Best For |
|--------|-------|----------|
| **Axis-aligned box** | Rectangle (x, y, w, h) | Horizontal text |
| **Rotated box** | Rectangle + angle | Multi-oriented text |
| **Quadrilateral** | 4 corner points | Perspective distortion |
| **Polygon** | N points | Curved/irregular text |
| **Mask** | Pixel-level | Arbitrary shapes |

---

## 6. By Text Recognition Method

### CTC-Based

Connectionist Temporal Classification — alignment-free sequence prediction.

```
Image → CNN → BiLSTM/Transformer → CTC Decoder → Text
```

| Model | Year | Architecture |
|-------|------|--------------|
| **CRNN** | 2015 | CNN + BiLSTM + CTC |
| **Rosetta** | 2018 | ResNet + CTC (no RNN) |

**Characteristics:**
- Non-autoregressive (parallel decoding)
- Fast inference
- No explicit alignment needed
- May struggle with very long sequences

### Attention-Based

Encoder-decoder with attention mechanism.

```
Image → CNN Encoder → Attention → RNN Decoder → Text
```

| Model | Year | Key Idea |
|-------|------|----------|
| **ASTER** | 2018 | Spatial transformer for rectification + attention decoder |
| **SAR** | 2019 | 2D attention over feature map |
| **MORAN** | 2019 | Multi-object rectification + attention |

**Characteristics:**
- Autoregressive (sequential decoding)
- Explicit alignment via attention weights
- Better for irregular/curved text
- Slower than CTC

### Transformer-Based

Full transformer architecture for recognition.

| Model | Year | Architecture | Notes |
|-------|------|--------------|-------|
| **TrOCR** | 2021 | ViT encoder + text transformer decoder | First fully transformer OCR; pretrained on synthetic data |
| **SVTR** | 2022 | Single visual transformer | No separate decoder; uses CTC |
| **PARSeq** | 2022 | ViT + permutation language modeling | Trains on all possible reading orders |
| **ViTSTR** | 2021 | ViT encoder + simple decoder | Simpler than TrOCR |

**Characteristics:**
- Leverages pretraining (ImageNet, language models)
- Better long-range dependencies
- State-of-the-art on many benchmarks
- Higher compute requirements

### Comparison

| Method | Decoding | Speed | Irregular Text | Long Sequences |
|--------|----------|-------|----------------|----------------|
| **CTC** | Parallel | Fast | Moderate | Moderate |
| **Attention** | Sequential | Slow | Good | Good |
| **Transformer** | Sequential | Medium | Excellent | Excellent |

---

## 7. By Deployment Model

### Cloud APIs

Managed services accessed via HTTP API.

| Provider | Service | Strengths |
|----------|---------|-----------|
| **Google** | Document AI, Cloud Vision | Layout analysis, 200+ languages |
| **AWS** | Textract | Forms, tables, handwriting |
| **Microsoft** | Azure AI Document Intelligence | Prebuilt models, custom training |
| **ABBYY** | Cloud OCR | 200+ languages, high accuracy |

**Characteristics:**
- No infrastructure to manage
- Pay-per-page pricing
- Data leaves your network
- Always up-to-date models

### Self-Hosted / On-Premise

Run OCR on your own infrastructure.

| Tool | License | Notes |
|------|---------|-------|
| **Tesseract** | Apache 2.0 | Most widely deployed open-source OCR |
| **PaddleOCR** | Apache 2.0 | PP-OCRv4, multilingual, lightweight models |
| **EasyOCR** | Apache 2.0 | 80+ languages, easy to use |
| **DocTR** | Apache 2.0 | PyTorch/TensorFlow, modular |

**Characteristics:**
- Full control over data
- One-time setup cost
- You manage updates and scaling
- Can customize/fine-tune

### Edge / Mobile

Optimized for on-device inference.

| Approach | Tools |
|----------|-------|
| **Quantized models** | TensorFlow Lite, ONNX Runtime |
| **Mobile-specific** | ML Kit (Google), Vision (Apple) |
| **Lightweight architectures** | PP-OCRv4 mobile, MobileNet-based |

**Characteristics:**
- Low latency (no network round-trip)
- Works offline
- Limited compute/memory
- May sacrifice accuracy for speed

### Commercial vs Open Source

| Aspect | Commercial | Open Source |
|--------|------------|-------------|
| **Cost** | Per-page or license fee | Free |
| **Accuracy** | Often higher out-of-box | Varies; can match with tuning |
| **Support** | Vendor support | Community |
| **Customization** | Limited | Full control |
| **Data privacy** | Check terms | Full control |

---

## 8. By Output Type

| Output Type | Description | Use Case |
|-------------|-------------|----------|
| **Plain text** | Raw character string | Search indexing, simple extraction |
| **Word boxes** | Text + bounding box per word | Highlighting, spatial queries |
| **Line/paragraph boxes** | Grouped text regions | Reading order, layout |
| **Full layout** | Hierarchical structure (page → blocks → lines → words) | Document reconstruction |
| **Key-value pairs** | Structured field extraction | Form processing |
| **Table structure** | Rows, columns, cells | Spreadsheet extraction |
| **Structured document** | JSON, Markdown, HTML | RAG pipelines, LLM input |

### Output Formats

| Format | Description | Common Use |
|--------|-------------|------------|
| **Plain text** | Just characters | Simple extraction |
| **hOCR** | HTML with bounding boxes | Web integration |
| **ALTO XML** | Library/archive standard | Digital preservation |
| **PAGE XML** | Research standard | Benchmarking, ground truth |
| **JSON** | Structured data | API responses |
| **Markdown** | Formatted text | LLM input, documentation |

---

## 9. By Language & Script Support

### Script Categories

| Category | Scripts | Challenges |
|----------|---------|------------|
| **Latin** | English, French, German, Spanish, etc. | Well-supported; accents/diacritics |
| **Cyrillic** | Russian, Ukrainian, Bulgarian | Similar to Latin; well-supported |
| **CJK** | Chinese, Japanese, Korean | Large character sets (thousands); dense |
| **Arabic** | Arabic, Persian, Urdu | RTL; connected script; contextual forms |
| **Indic** | Hindi, Bengali, Tamil, etc. | Complex ligatures; diacritics |
| **Southeast Asian** | Thai, Vietnamese, Khmer | No word boundaries (Thai); tones |
| **Other** | Hebrew, Greek, Armenian, etc. | Variable support |

### Language Support by Tool

| Tool | Languages | Notes |
|------|-----------|-------|
| **Tesseract** | 100+ | Quality varies by language |
| **PaddleOCR** | 80+ | Strong CJK support |
| **EasyOCR** | 80+ | Good multilingual coverage |
| **Google Cloud Vision** | 200+ | Broadest coverage |
| **AWS Textract** | Limited | Focused on English + major languages |

### Multilingual Challenges

| Challenge | Description |
|-----------|-------------|
| **Mixed scripts** | Document contains multiple languages |
| **Script detection** | Automatically identify which script |
| **RTL + LTR** | Bidirectional text (Arabic with English) |
| **Vertical text** | CJK traditional vertical layout |
| **Training data scarcity** | Many languages lack labeled data |

---

## 10. Taxonomy Matrix

### Popular Tools by Category

| Tool | Domain | Detection | Recognition | Deployment |
|------|--------|-----------|-------------|------------|
| **Tesseract** | Document | LSTM-based | LSTM + CTC | Self-hosted |
| **PaddleOCR** | Both | DB/DBNet | CRNN/SVTR | Self-hosted |
| **EasyOCR** | Both | CRAFT | CRNN | Self-hosted |
| **DocTR** | Document | DBNet | CRNN/ViTSTR/PARSeq | Self-hosted |
| **TrOCR** | Document | (external) | Transformer | Self-hosted |
| **Google Doc AI** | Document | Proprietary | Proprietary | Cloud |
| **AWS Textract** | Document | Proprietary | Proprietary | Cloud |
| **GPT-4V / Gemini** | Both | VLM | VLM | Cloud |

### Decision Guide

| If you need... | Consider... |
|----------------|-------------|
| Simple document OCR | Tesseract, Google Cloud Vision |
| Scene text in photos | EasyOCR, PaddleOCR, CRAFT |
| Handwriting recognition | TrOCR (handwritten), Transkribus |
| Form/table extraction | AWS Textract, Google Document AI |
| Structured output for LLMs | VLM-based (GPT-4V, Claude), Donut |
| On-device / mobile | ML Kit, PaddleOCR mobile |
| Maximum language coverage | Google Cloud Vision, PaddleOCR |
| Full control / privacy | Tesseract, PaddleOCR, DocTR |

---

## Further Reading

- [How OCR Works](02-how-ocr-works.md) — Technical details of each approach
- [Document vs Scene OCR](04-document-vs-scene-ocr.md) — Detailed comparison
- [Models Overview](../models/) — Individual tool documentation
- [Comparisons](../comparisons/) — Head-to-head tool comparisons

---

*Next: [Document vs Scene OCR →](04-document-vs-scene-ocr.md)*