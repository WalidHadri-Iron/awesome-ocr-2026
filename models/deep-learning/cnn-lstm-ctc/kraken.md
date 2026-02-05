# Kraken

> OCR engine optimized for historical documents, manuscripts, and non-Latin scripts.

| | |
|---|---|
| **Developer** | Benjamin Kiessling (Leipzig University) |
| **GitHub** | [mittagessen/kraken](https://github.com/mittagessen/kraken) |
| **License** | Apache 2.0 |
| **Language** | Python (PyTorch backend) |
| **First Release** | 2015 |
| **Current Version** | 5.x |

---

## Overview

Kraken is an OCR engine specifically designed for challenging text recognition scenarios: historical documents, manuscripts, non-Latin scripts, and right-to-left languages. Originally derived from OCRopus, Kraken was rebuilt with modern deep learning and has become the go-to tool for digital humanities and library digitization projects.

Unlike general-purpose OCR engines, Kraken excels at materials that others struggle with — medieval manuscripts, Arabic texts, Hebrew documents, and degraded historical prints.

---

## History

| Year | Development |
|------|-------------|
| 2015 | Initial release (OCRopus fork) |
| 2016 | LSTM-based recognition |
| 2017 | VGSL network specification |
| 2019 | PyTorch backend |
| 2020 | Reading order detection |
| 2021 | Baseline/bounding polygon segmentation |
| 2022 | Transformer experiments |
| 2023 | Version 4.x improvements |
| 2024 | Version 5.x with enhanced layout |

---

## Architecture

### Recognition Pipeline

```
Input Image
      ↓
┌─────────────────────┐
│  Binarization       │
│  (optional)         │
└─────────────────────┘
      ↓
┌─────────────────────┐
│  Segmentation       │
│  • Baseline detection│
│  • Bounding polygons │
└─────────────────────┘
      ↓
┌─────────────────────┐
│  Line Extraction    │
│  (polygon masking)  │
└─────────────────────┘
      ↓
┌─────────────────────┐
│  VGSL Network       │
│  • CNN layers       │
│  • LSTM layers      │
└─────────────────────┘
      ↓
┌─────────────────────┐
│  CTC Decoding       │
└─────────────────────┘
      ↓
┌─────────────────────┐
│  Reading Order      │
│  (neural or rule)   │
└─────────────────────┘
      ↓
Structured Output (PageXML/ALTO)
```

### VGSL Network Specification

Kraken uses VGSL (Variable-size Graph Specification Language):

```
# Example network spec
[1,48,0,1 Cr3,3,32 Mp2,2 Cr3,3,64 Mp2,2 S1(1x0)1,3 Lbx200 Do0.5 O1c103]

Components:
[1,48,0,1]  - Input: 1 batch, 48 height, variable width, 1 channel
Cr3,3,32    - Conv 3×3, 32 filters, ReLU
Mp2,2       - MaxPool 2×2
S1(1x0)1,3  - Reshape for sequence
Lbx200      - Bidirectional LSTM, 200 units
Do0.5       - Dropout 50%
O1c103      - Output, 103 classes
```

---

## Installation

### pip

```bash
pip install kraken
```

### With GPU support

```bash
pip install kraken[cuda]
```

### Development

```bash
git clone https://github.com/mittagessen/kraken.git
cd kraken
pip install -e .
```

---

## Quick Start

### Basic Recognition

```bash
# Recognize with default model
kraken -i image.png output.txt binarize segment ocr

# With specific model
kraken -i image.png output.txt segment -bl ocr -m model.mlmodel
```

### Using Pre-trained Models

```bash
# List available models
kraken list

# Download a model
kraken get 10.5281/zenodo.2577813

# Use downloaded model
kraken -i image.png output.txt segment ocr -m en_best.mlmodel
```

### Python API

```python
from kraken import blla, rpred
from kraken.lib import vgsl, models
from PIL import Image

# Load image
img = Image.open('document.png')

# Load segmentation model
seg_model = vgsl.TorchVGSLModel.load_model('blla.mlmodel')

# Segment
baseline_seg = blla.segment(img, model=seg_model)

# Load recognition model
rec_model = models.load_any('en_best.mlmodel')

# Recognize
for record in rpred.rpred(rec_model, img, baseline_seg):
    print(record.prediction)
```

---

## Segmentation

### Baseline Segmentation

Kraken uses baseline detection rather than bounding boxes:

```
Traditional:          Kraken baselines:
┌──────────────┐     _______________
│ text line    │     text line
└──────────────┘     ───────────────
                          baseline

Benefits:
- Better for curved text
- Handles marginal notes
- Works with complex layouts
```

### Segmentation Modes

| Mode | Description |
|------|-------------|
| **blla** | Baseline + bounding polygons (default) |
| **legacy** | Bounding boxes (older method) |

```bash
# Baseline segmentation
kraken -i image.png output.txt segment -bl

# Legacy box segmentation
kraken -i image.png output.txt segment -x
```

---

## Training

### Ground Truth Format

Kraken uses ALTO or PageXML with baselines:

```xml
<!-- PageXML format -->
<TextLine id="line_1">
    <Baseline points="100,200 500,200"/>
    <Coords points="100,180 500,180 500,220 100,220"/>
    <TextEquiv><Unicode>Sample text</Unicode></TextEquiv>
</TextLine>
```

### Training Recognition Model

```bash
# Train from scratch
ketos train -f alto *.xml -o mymodel

# With specific architecture
ketos train -f alto *.xml -o mymodel -s '[1,48,0,1 Cr3,3,32 ...]'

# Fine-tune existing model
ketos train -f alto *.xml -o mymodel -i existing.mlmodel
```

### Training Segmentation Model

```bash
# Train baseline segmentation
ketos segtrain -f alto *.xml -o seg_model
```

### Training Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `-N` | 100 | Number of training epochs |
| `-B` | 32 | Batch size |
| `-r` | 0.001 | Learning rate |
| `--augment` | off | Data augmentation |
| `-q` | early | Stopping condition |

---

## Output Formats

### Supported Formats

| Format | Description |
|--------|-------------|
| **ALTO** | XML standard for layout + OCR |
| **PageXML** | Page-level XML with regions |
| **hOCR** | HTML-based OCR output |
| **Text** | Plain text |

```bash
# Output as ALTO
kraken -i image.png -o output.xml -f alto segment ocr

# Output as PageXML
kraken -i image.png -o output.xml -f page segment ocr

# Output as hOCR
kraken -i image.png -o output.html -f hocr segment ocr
```

---

## Pre-trained Models

### Model Repository

Models available from Zenodo and other sources:

| Model | Script | Training Data |
|-------|--------|---------------|
| **en_best** | Latin | English prints |
| **arabic_best** | Arabic | Historical Arabic |
| **hebrew_best** | Hebrew | Hebrew manuscripts |
| **german_print** | Latin | German Fraktur |
| **greek_medieval** | Greek | Byzantine manuscripts |

### Model Management

```bash
# List installed models
kraken list

# Get model info
kraken show model.mlmodel

# Download from Zenodo
kraken get 10.5281/zenodo.XXXXXXX
```

---

## Special Features

### Right-to-Left Support

```bash
# Process RTL document (Arabic, Hebrew)
kraken -i arabic.png output.txt segment --text-direction horizontal-rl ocr
```

### Multi-Script Documents

```python
# Handle documents with mixed scripts
from kraken.lib.segmentation import detect_scripts

scripts = detect_scripts(image, model)
# Returns: [('Arabic', region1), ('Latin', region2), ...]
```

### Reading Order

Kraken can determine logical reading order:

```bash
# Enable reading order detection
kraken -i image.png output.txt segment --reading-order ocr
```

---

## Performance

### Accuracy on Historical Materials

| Material | Kraken | Tesseract |
|----------|--------|-----------|
| Medieval manuscripts | 95% | 60% |
| Arabic prints | 97% | 85% |
| German Fraktur | 98% | 92% |
| Hebrew manuscripts | 94% | 70% |
| Degraded prints | 93% | 82% |

*Character accuracy with appropriate models*

### Processing Speed

| Document Type | Pages/hour |
|---------------|------------|
| Simple layout | 120 |
| Complex layout | 60 |
| Manuscripts | 40 |

*GPU-accelerated, typical academic digitization*

---

## Strengths

1. **Historical documents** — Designed for challenging materials
2. **Non-Latin scripts** — Excellent Arabic, Hebrew, Greek support
3. **Baseline segmentation** — Better than boxes for manuscripts
4. **Model ecosystem** — Many specialized pre-trained models
5. **Standards compliance** — ALTO/PageXML output
6. **Active development** — Regular updates, responsive maintainer
7. **Research-oriented** — Used in digital humanities

---

## Weaknesses

1. **Modern documents** — Overkill for clean prints
2. **Scene text** — Not designed for photos
3. **Learning curve** — More complex than Tesseract
4. **Speed** — Slower than optimized engines
5. **Documentation** — Can be sparse in places

---

## Best For

- **Historical digitization** — Libraries, archives, museums
- **Manuscript recognition** — Medieval and early modern texts
- **Non-Latin scripts** — Arabic, Hebrew, Greek, Syriac
- **Digital humanities** — Research projects
- **Complex layouts** — Multi-column, marginalia
- **Custom training** — Domain-specific applications

---

## Integration with eScriptorium

Kraken powers [eScriptorium](https://gitlab.com/scripta/escriptorium), a web-based transcription platform:

```
eScriptorium
     │
     ├── Document upload
     ├── Automatic segmentation (Kraken)
     ├── OCR recognition (Kraken)
     ├── Manual correction interface
     └── Ground truth export
```

---

## See Also

- [CNN-LSTM-CTC Overview](overview.md) — Architecture details
- [Tesseract v4-v5](tesseract-v4-v5.md) — General-purpose alternative
- [OCRopus](../../pre-deep-learning/statistical-sequence/ocropus.md) — Kraken's ancestor
- [Calamari](calamari.md) — Similar research focus
