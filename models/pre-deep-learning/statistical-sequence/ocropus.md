# OCRopus

> Google-sponsored open-source OCR system bridging classical and deep learning approaches.

| | |
|---|---|
| **Website** | [github.com/ocropus](https://github.com/ocropus) |
| **Original Author** | Thomas Breuel (Google/DFKI) |
| **License** | Apache 2.0 |
| **First Release** | 2007 |
| **Language** | Python (originally C++) |
| **Status** | Legacy (last major update ~2017) |

---

## Overview

OCRopus (also written as OCRopy or ocropus) is a document analysis and OCR system originally developed by Thomas Breuel at Google and the German Research Center for Artificial Intelligence (DFKI). It represents an important bridge between classical HMM-based OCR and modern deep learning approaches.

The system evolved through several major versions:
- **OCRopus 1.x** (2007–2012): HMM-based recognition
- **OCRopus 2.x / OCRopy** (2013–2017): LSTM neural network recognition

---

## History

| Year | Event |
|------|-------|
| 2006 | Thomas Breuel starts development at Google |
| 2007 | First public release (OCRopus 0.1) |
| 2010 | Transition from C++ to Python begins |
| 2013 | OCRopy released with LSTM recognizer |
| 2014 | Kraken fork begins |
| 2017 | Development slows; community forks active |

---

## Architecture

### OCRopus Pipeline

```
Input Image (document page)
    ↓
1. Binarization (nlbin)
    ↓
2. Layout Analysis
    ├── Page segmentation
    ├── Column detection
    └── Line extraction
    ↓
3. Text Line Images
    ↓
4. Recognition (ocropus-rpred)
    ├── HMM (v1.x) or
    └── LSTM (v2.x/OCRopy)
    ↓
5. Output (text, hOCR)
```

### Components

| Component | Script | Function |
|-----------|--------|----------|
| **Binarization** | `ocropus-nlbin` | Adaptive thresholding |
| **Page segmentation** | `ocropus-gpageseg` | Find text regions |
| **Recognition** | `ocropus-rpred` | LSTM-based OCR |
| **Training** | `ocropus-rtrain` | Train recognition models |

---

## Installation

```bash
# From PyPI
pip install ocropus

# From Source
git clone https://github.com/ocropus/ocropy.git
cd ocropy
python setup.py install
```

---

## Quick Start

```bash
# Binarize image
ocropus-nlbin page.png -o book/

# Segment into lines
ocropus-gpageseg 'book/????.bin.png'

# Recognize text
ocropus-rpred -m en-default.pyrnn.gz 'book/????/??????.bin.png'

# View results
ocropus-hocr 'book/????.bin.png' -o output.html
```

---

## Binarization

OCRopus includes sophisticated adaptive binarization:

### nlbin Algorithm

```
1. Estimate background using morphological operations
2. Compute local threshold using percentile filtering
3. Apply threshold with border handling
4. Clean up using connected component analysis
```

---

## Pre-trained Models

| Model | Description |
|-------|-------------|
| `en-default` | English printed text |
| `fraktur` | German Fraktur script |
| `default-lstm` | Generic model |

---

## Strengths

- **Modular pipeline** — Use individual components as needed
- **Excellent binarization** — nlbin is still competitive
- **Layout analysis** — Good page/line segmentation
- **Training support** — Can train custom models
- **Historical documents** — Good for old prints, Fraktur
- **Influential** — Spawned Kraken and influenced others

---

## Weaknesses

- **Legacy codebase** — Python 2/3 compatibility issues
- **Limited maintenance** — Minimal updates since 2017
- **No GPU support** — CPU-only LSTM inference
- **Documentation** — Sparse and outdated

---

## Forks and Successors

### Kraken

Active fork with significant improvements:

```bash
pip install kraken
kraken -i input.png output.txt binarize segment ocr -m model.mlmodel
```

### Calamari

Modern OCR with attention mechanisms:

```bash
pip install calamari-ocr
calamari-train --files train/*.png
```

---

## Best For

- **Historical documents** — Pre-modern typography
- **Custom training** — Specialized fonts/scripts
- **Preprocessing** — Binarization, layout analysis
- **Research** — Understanding OCR pipelines

---

## Historical Significance

OCRopus was significant for:

1. **Open-source OCR** — Demonstrated viability of open OCR
2. **LSTM adoption** — Early LSTM+CTC for OCR
3. **Modular design** — Influenced later systems
4. **Community building** — Spawned Kraken, influenced Tesseract 4

---

## See Also

- [Statistical Sequence Overview](overview.md) — Framework context
- [Kraken](../../deep-learning/cnn-lstm-ctc/kraken.md) — Active successor
- [Tesseract v4/v5](../../deep-learning/cnn-lstm-ctc/tesseract-v4-v5.md) — Alternative
