# Surya

> Multi-lingual document OCR toolkit with text detection, recognition, layout analysis, reading order, and table recognition.

| | |
|---|---|
| **Developer** | Vik Paruchuri (Datalab) |
| **GitHub** | [VikParuchuri/surya](https://github.com/VikParuchuri/surya) |
| **License** | GPL-3.0 (code), cc-by-nc-sa-4.0 (weights) |
| **Framework** | PyTorch |
| **First Release** | 2024 |
| **Stars** | 15k+ |

---

## Overview

Surya is a document OCR toolkit designed for multi-lingual text extraction with reading order preservation. Named after the Hindi word for "sun", Surya provides five core capabilities: text line detection, text recognition (90+ languages), layout analysis, reading order detection, and table recognition.

Surya differentiates itself from other OCR tools by focusing on document-level understanding — not just extracting text, but understanding how the document is structured and in what order it should be read.

---

## Architecture

```
Input Image / PDF
      ↓
┌─────────────────────────┐
│  Text Line Detection     │
│  (Segformer-based)       │
│  • Line-level detection  │
│  • Heatmap + regression  │
└─────────────────────────┘
      ↓
┌─────────────────────────┐
│  Layout Analysis         │
│  (Segformer-based)       │
│  • Region types:         │
│    Text, Title, Table,   │
│    Figure, List, etc.    │
└─────────────────────────┘
      ↓
┌─────────────────────────┐
│  Reading Order           │
│  (Custom model)          │
│  • Determines logical    │
│    flow of text          │
└─────────────────────────┘
      ↓
┌─────────────────────────┐
│  Text Recognition        │
│  (Donut/encoder-decoder) │
│  • 90+ languages         │
│  • Line-level input      │
└─────────────────────────┘
      ↓
┌─────────────────────────┐
│  Table Recognition       │
│  • Cell detection        │
│  • Structure extraction  │
└─────────────────────────┘
      ↓
Structured Document Output
```

### Models

| Component | Architecture | Size |
|-----------|-------------|------|
| **Detection** | Segformer | ~100M |
| **Recognition** | Donut-style encoder-decoder | ~200M |
| **Layout** | Segformer | ~100M |
| **Reading order** | Custom | ~50M |
| **Table** | Custom | ~50M |

---

## Capabilities

### 1. Text Detection

Detects text lines (not words) with bounding polygons:

```python
from surya.detection import batch_text_detection
from surya.model.detection.model import load_model, load_processor

model = load_model()
processor = load_processor()

results = batch_text_detection(images, model, processor)
# Returns: bounding polygons for each text line
```

### 2. Text Recognition

Recognizes text in 90+ languages:

```python
from surya.recognition import batch_recognition
from surya.model.recognition.model import load_model
from surya.model.recognition.processor import load_processor

model = load_model()
processor = load_processor()

results = batch_recognition(images, langs, model, processor)
# Returns: text + confidence for each line
```

### 3. Layout Analysis

Identifies document regions:

```python
from surya.layout import batch_layout_detection
from surya.model.layout.model import load_model
from surya.model.layout.processor import load_processor

model = load_model()
processor = load_processor()

results = batch_layout_detection(images, model, processor)
# Returns: regions with type (text, title, table, figure, etc.)
```

### 4. Reading Order

Determines logical reading order:

```python
from surya.ordering import batch_ordering
from surya.model.ordering.model import load_model
from surya.model.ordering.processor import load_processor

model = load_model()
processor = load_processor()

results = batch_ordering(images, bboxes, model, processor)
# Returns: ordered list of text regions
```

### 5. Table Recognition

Extracts table structure:

```python
from surya.table_rec import batch_table_recognition

results = batch_table_recognition(images, table_bboxes, model, processor)
# Returns: rows, columns, cells with positions
```

---

## Installation

```bash
pip install surya-ocr
```

Models are downloaded automatically on first use (~1.5GB total).

---

## Quick Start

### Full Pipeline (CLI)

```bash
# OCR a document
surya_ocr input.pdf --langs en

# Layout analysis
surya_layout input.pdf

# Table recognition
surya_table input.pdf

# Detection only
surya_detect input.pdf
```

### Python API

```python
from surya.ocr import run_ocr
from surya.model.detection.model import load_model as load_det_model
from surya.model.recognition.model import load_model as load_rec_model
from PIL import Image

# Load models
det_model = load_det_model()
rec_model = load_rec_model()

# Load image
image = Image.open('document.png')

# Run full OCR
results = run_ocr(
    [image],
    [['en']],
    det_model,
    rec_model,
)

# Access results
for page in results:
    for line in page.text_lines:
        print(f'{line.text} (conf: {line.confidence:.2f})')
        print(f'  bbox: {line.bbox}')
```

---

## Language Support

Surya supports 90+ languages:

| Group | Languages |
|-------|-----------|
| **European** | English, French, German, Spanish, Portuguese, Italian, Dutch, Polish, ... |
| **CJK** | Chinese, Japanese, Korean |
| **Indic** | Hindi, Bengali, Tamil, Telugu, Marathi, ... |
| **Cyrillic** | Russian, Ukrainian, Bulgarian, ... |
| **Arabic** | Arabic, Persian, Urdu |
| **Southeast Asian** | Thai, Vietnamese, Indonesian, ... |
| **Other** | Turkish, Greek, Hebrew, ... |

```python
# Specify languages for better accuracy
results = run_ocr(images, [['en', 'fr']], det_model, rec_model)
```

---

## Output Formats

### JSON Output

```json
{
  "pages": [{
    "text_lines": [
      {
        "text": "Document Title",
        "confidence": 0.98,
        "bbox": [100, 50, 400, 80],
        "polygon": [[100,50], [400,50], [400,80], [100,80]]
      }
    ],
    "layout": [
      {"type": "title", "bbox": [100, 50, 400, 80]},
      {"type": "text", "bbox": [50, 100, 550, 600]}
    ]
  }]
}
```

### Visualization

```bash
# Save visualization
surya_ocr input.pdf --langs en --images
# Saves annotated images showing detection + recognition
```

---

## Performance

### Detection (compared to Tesseract)

| Dataset | Surya | Tesseract |
|---------|-------|-----------|
| English documents | 95.2% | 88.3% |
| Chinese documents | 93.1% | 72.5% |
| Hindi documents | 92.8% | 76.1% |
| Mixed language | 91.5% | 68.4% |

*Line-level detection F1-score*

### Recognition

| Language | Surya | Tesseract |
|----------|-------|-----------|
| English | 96.1% | 93.2% |
| Chinese | 93.5% | 78.4% |
| Hindi | 91.2% | 72.8% |
| Arabic | 89.8% | 68.3% |
| Japanese | 92.1% | 75.6% |

*Character accuracy*

---

## Strengths

1. **Multi-lingual** — 90+ languages out of the box
2. **Complete pipeline** — Detection + recognition + layout + order + tables
3. **Reading order** — Unique feature for document understanding
4. **Document-focused** — Optimized for structured documents
5. **PDF support** — Native PDF input handling
6. **Active development** — Rapidly improving
7. **Easy to use** — Simple CLI and Python API

---

## Weaknesses

1. **License** — GPL code + non-commercial weights (restrictive)
2. **GPU recommended** — Slow on CPU
3. **Model size** — ~1.5GB total download
4. **Scene text** — Not designed for photos/signs
5. **Fine-tuning** — Limited custom training documentation
6. **Young project** — API may change between versions

---

## Best For

- **Document digitization** — Books, papers, reports
- **Multi-lingual OCR** — Diverse language documents
- **Structured extraction** — When reading order matters
- **PDF processing** — Native PDF support
- **Table extraction** — Structured table data
- **Research** — Document understanding tasks

---

## See Also

- [End-to-End Overview](overview.md) — Architecture context
- [PP-OCRv4/v5](ppocrv4-5.md) — Production alternative
- [PaddleOCR](../cnn-attention/paddleocr.md) — Comprehensive toolkit
- [docTR](../cnn-attention/doctr.md) — Document-focused alternative
