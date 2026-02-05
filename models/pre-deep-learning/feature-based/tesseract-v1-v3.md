# Tesseract v1–v3

> HP's pioneering open-source OCR engine using adaptive feature-based recognition.

| | |
|---|---|
| **Website** | [github.com/tesseract-ocr](https://github.com/tesseract-ocr/tesseract) |
| **License** | Apache 2.0 |
| **Original Developer** | Hewlett-Packard Labs (1985–1995) |
| **Maintainer** | Google (2006–present) |
| **Language** | C++ |
| **Versions Covered** | 1.0 (2006) – 3.05 (2017) |

---

## Overview

Tesseract is arguably the most influential open-source OCR engine ever developed. Originally created at HP Labs between 1985–1994, it was open-sourced in 2005 and subsequently sponsored by Google. Versions 1.x through 3.x used a traditional feature-based pipeline with adaptive classification, representing the state of the art in classical OCR.

**Note:** This page covers the legacy feature-based engine (v1–v3). For the LSTM-based engine, see [Tesseract v4/v5](../../deep-learning/cnn-lstm-ctc/tesseract-v4-v5.md).

---

## History

| Year | Event |
|------|-------|
| 1985 | HP Labs begins Tesseract development |
| 1994 | Development pauses; engine complete but not released |
| 1995 | Tesseract ranks in top 3 at UNLV OCR accuracy competition |
| 2005 | HP open-sources Tesseract |
| 2006 | Google sponsors development; v1.0 released |
| 2007 | v2.0 — Unicode support, multiple languages |
| 2010 | v3.0 — Training tools, improved accuracy |
| 2017 | v3.05 — Last purely feature-based release |
| 2018 | v4.0 — LSTM engine becomes default (new architecture) |

---

## Architecture (v3.x)

```
Input Image
    ↓
Adaptive Thresholding (Otsu's method)
    ↓
Connected Component Analysis
    ↓
Line Finding (baseline detection)
    ↓
Word Segmentation
    ↓
┌─── First Pass Recognition ───┐
│   Character Classification   │
│   (static classifier)        │
└──────────────────────────────┘
    ↓
Adaptive Classifier Training
(learns from high-confidence results)
    ↓
┌─── Second Pass Recognition ──┐
│   Character Classification   │
│   (adaptive classifier)      │
└──────────────────────────────┘
    ↓
Word Recognition (dictionary + language model)
    ↓
Output Text
```

### Key Innovation: Adaptive Classification

Tesseract's distinctive feature was its **two-pass recognition**:

1. **First pass:** Use static classifier trained on generic fonts
2. **Adaptation:** Learn font-specific features from high-confidence characters
3. **Second pass:** Re-recognize with adapted classifier

This allowed Tesseract to adapt to document-specific fonts without retraining.

---

## Feature Extraction

### Polygon Approximation

Tesseract converts character outlines to polygons:

```
1. Trace character outline
2. Approximate with line segments
3. Extract features from polygon vertices
```

### Feature Types

| Feature | Description |
|---------|-------------|
| **Outline features** | Direction changes in character boundary |
| **Picofeat** | Small features capturing local shape |
| **Character normalization** | Size and position normalization |
| **Aspect ratio** | Width-to-height ratio |

### Classifier

Tesseract v3 uses a modified **k-NN classifier**:
- Training samples stored as prototypes
- Classification by nearest prototype matching
- Adaptive prototypes added during recognition

---

## Installation

### Package Managers

```bash
# Debian/Ubuntu (legacy version)
sudo apt-get install tesseract-ocr

# Note: Most distros now provide v4+
# For v3.x specifically, build from source
```

### Building v3.x from Source

```bash
# Clone specific version
git clone https://github.com/tesseract-ocr/tesseract.git
cd tesseract
git checkout 3.05.02

# Build
./autogen.sh
./configure
make
sudo make install
```

---

## Quick Start

### Basic Usage

```bash
# Simple OCR
tesseract image.png output

# Specify language
tesseract image.png output -l eng

# Multiple languages
tesseract image.png output -l eng+fra

# Output formats
tesseract image.png output pdf      # Searchable PDF
tesseract image.png output hocr     # hOCR (HTML + coordinates)
tesseract image.png output tsv      # Tab-separated values
```

### Configuration Options

```bash
# Page segmentation modes (--psm)
tesseract image.png output --psm 6   # Assume single uniform block
tesseract image.png output --psm 7   # Treat as single text line
tesseract image.png output --psm 8   # Treat as single word
tesseract image.png output --psm 10  # Treat as single character

# OCR Engine Mode (--oem) [v3.05+]
tesseract image.png output --oem 0   # Legacy engine only
tesseract image.png output --oem 1   # LSTM engine only (v4+)
tesseract image.png output --oem 2   # Legacy + LSTM
tesseract image.png output --oem 3   # Default (auto)
```

### Language Data

```bash
# Download language data
# For v3.x, use tessdata repository
wget https://github.com/tesseract-ocr/tessdata/raw/3.04.00/eng.traineddata
sudo mv eng.traineddata /usr/share/tesseract-ocr/tessdata/
```

---

## Training Custom Models

Tesseract v3 supports training on custom fonts:

### Training Pipeline

```bash
# 1. Generate training images
text2image --text=training_text.txt --outputbase=eng.font --font="Arial"

# 2. Generate box files (character coordinates)
tesseract eng.font.tif eng.font batch.nochop makebox

# 3. Edit box files to correct errors

# 4. Extract features
tesseract eng.font.tif eng.font nobatch box.train

# 5. Cluster features
mftraining -F font_properties -U unicharset eng.font.tr
cntraining eng.font.tr

# 6. Combine into traineddata
combine_tessdata eng.
```

---

## Page Segmentation Modes

| Mode | Description | Use Case |
|------|-------------|----------|
| 0 | Orientation and script detection only | Pre-processing |
| 1 | Automatic page segmentation with OSD | General documents |
| 3 | Fully automatic (default) | Standard documents |
| 4 | Assume single column | Single-column text |
| 6 | Assume single uniform block | Simple layouts |
| 7 | Single text line | Captions, headers |
| 8 | Single word | Isolated words |
| 10 | Single character | Character recognition |
| 11 | Sparse text | Scattered text on image |
| 13 | Raw line | Single line, no preprocessing |

---

## Strengths

- **Open source** — Fully auditable, free to use
- **Multi-language** — 100+ languages supported
- **Adaptive recognition** — Learns from each document
- **Multiple output formats** — Plain text, hOCR, PDF, TSV
- **Page segmentation** — Automatic layout analysis
- **Well documented** — Extensive community resources
- **Trainable** — Custom fonts and languages

---

## Weaknesses

- **Segmentation-dependent** — Poor on complex layouts
- **Preprocessing required** — Sensitive to image quality
- **No handwriting** — Printed text only
- **Slow training** — Complex multi-step process
- **Character-level** — No word/line-level context during recognition
- **Accuracy ceiling** — Outperformed by deep learning approaches

---

## Accuracy Benchmarks

| Dataset | Tesseract v3 | Notes |
|---------|--------------|-------|
| UNLV benchmark (1995) | Top 3 | Original competition ranking |
| Clean printed text | 95–98% | High-quality scans |
| Mixed fonts | 85–92% | Multiple typefaces |
| Degraded scans | 70–85% | Noise, blur, artifacts |
| Complex layouts | 60–80% | Tables, multi-column |

---

## Best For

- **Document digitization** — Books, articles, reports
- **Batch processing** — Large-scale scanning projects
- **Multilingual projects** — Wide language coverage
- **Open-source requirements** — No licensing concerns
- **Training custom fonts** — Specialized typography

---

## Not Recommended For

- Handwriting recognition
- Scene text (signs, photos)
- Real-time applications
- Complex layouts without preprocessing
- Low-quality mobile captures

---

## Comparison: v3 vs v4+

| Feature | Tesseract v3 | Tesseract v4+ |
|---------|--------------|---------------|
| Engine | Feature-based | LSTM neural network |
| Accuracy | Good | Better |
| Speed | Faster | Slower |
| Training | Complex | More complex |
| Memory | Lower | Higher |
| Handwriting | No | Limited |

---

## See Also

- [Tesseract v4/v5](../../deep-learning/cnn-lstm-ctc/tesseract-v4-v5.md) — LSTM-based successor
- [Feature-Based OCR Overview](overview.md) — Technical background
- [EasyOCR](../../deep-learning/cnn-lstm-ctc/easyocr.md) — Modern alternative
- [How OCR Works](../../../docs/02-how-ocr-works.md) — Pipeline explanation
