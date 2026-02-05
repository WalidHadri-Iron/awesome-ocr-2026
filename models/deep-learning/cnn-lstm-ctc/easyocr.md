# EasyOCR

> Ready-to-use OCR library supporting 80+ languages with a simple Python API.

| | |
|---|---|
| **Developer** | Jaided AI |
| **GitHub** | [JaidedAI/EasyOCR](https://github.com/JaidedAI/EasyOCR) |
| **License** | Apache 2.0 |
| **Language** | Python (PyTorch) |
| **First Release** | 2020 |
| **Stars** | 25k+ |

---

## Overview

EasyOCR is a Python library that prioritizes ease of use while delivering competitive accuracy across a wide range of languages. It bundles text detection (CRAFT) and text recognition (CRNN) into a single package, making it one of the simplest ways to add OCR to a project.

The project gained rapid adoption due to its straightforward API (as few as 3 lines of code), broad language support, and the ability to handle both document text and scene text in photographs.

---

## Architecture

```
Input Image
      ↓
┌─────────────────────┐
│  Text Detection     │
│  (CRAFT)            │
│  Character Affinity │
│  + Region Score     │
└─────────────────────┘
      ↓
Detected Text Regions
      ↓
┌─────────────────────┐
│  Text Recognition   │
│  ┌────────────────┐ │
│  │ CNN Backbone   │ │
│  │ (ResNet/VGG)   │ │
│  ├────────────────┤ │
│  │ BiLSTM         │ │
│  │ (Sequence)     │ │
│  ├────────────────┤ │
│  │ CTC Decoder    │ │
│  └────────────────┘ │
└─────────────────────┘
      ↓
Recognized Text + Bounding Boxes + Confidence
```

### Detection: CRAFT

CRAFT (Character Region Awareness for Text Detection) produces:

```
Region Score Map:      Affinity Score Map:
┌───────────────┐     ┌───────────────┐
│ ■■  ■■  ■■   │     │  ■■  ■■  ■■  │
│ ■■  ■■  ■■   │     │  ■■  ■■  ■■  │
│               │     │               │
└───────────────┘     └───────────────┘
  Character centers     Gaps between chars

Combined → Word-level bounding boxes
```

### Recognition: CRNN Variants

| Model | Backbone | Notes |
|-------|----------|-------|
| **Standard** | VGG | Default, smaller |
| **ResNet** | ResNet-34 | More accurate |
| **Custom** | User-defined | Fine-tuning |

---

## Installation

```bash
# Basic installation
pip install easyocr

# First run downloads models automatically
# Models cached in ~/.EasyOCR/model/
```

### GPU Requirements

| Setup | Requirements |
|-------|-------------|
| **CPU only** | Works but slower |
| **CUDA GPU** | PyTorch with CUDA |
| **Recommended** | 4GB+ VRAM |

---

## Quick Start

### Minimal Example

```python
import easyocr

# Initialize reader (downloads models on first run)
reader = easyocr.Reader(['en'])

# Read text from image
results = reader.readtext('image.png')

# Each result: [bbox, text, confidence]
for bbox, text, confidence in results:
    print(f'{text} ({confidence:.2f})')
```

### Multi-Language

```python
# English + French + German
reader = easyocr.Reader(['en', 'fr', 'de'])

results = reader.readtext('multilingual_doc.png')
```

### Output Format

```python
results = reader.readtext('image.png')

# results = [
#   ([[x1,y1],[x2,y2],[x3,y3],[x4,y4]], "detected text", 0.95),
#   ([[...], [...], [...], [...]], "more text", 0.87),
# ]

# bbox: four corner points (top-left, top-right, bottom-right, bottom-left)
# text: recognized string
# confidence: float 0-1
```

### Detection Only

```python
# Get bounding boxes without recognition
results = reader.detect('image.png')

# Returns: (horizontal_list, free_form_list)
```

### Recognition Only

```python
# Recognize from pre-cropped images
results = reader.recognize('cropped_text.png')
```

---

## Configuration

### Reader Parameters

```python
reader = easyocr.Reader(
    lang_list=['en', 'fr'],       # Languages
    gpu=True,                      # Use GPU
    model_storage_directory=None,  # Custom model path
    download_enabled=True,         # Auto-download models
    recog_network='standard',      # Recognition model
    detector=True,                 # Enable detection
    recognizer=True,               # Enable recognition
)
```

### readtext Parameters

```python
results = reader.readtext(
    image='image.png',
    decoder='greedy',          # 'greedy', 'beamsearch', 'wordbeamsearch'
    beamWidth=5,               # Beam width for beam search
    batch_size=1,              # Batch size for recognition
    contrast_ths=0.1,          # Contrast threshold
    adjust_contrast=0.5,       # Contrast adjustment
    text_threshold=0.7,        # Text confidence threshold
    low_text=0.4,              # Low text score bound
    link_threshold=0.4,        # Link confidence threshold
    canvas_size=2560,          # Max image dimension
    mag_ratio=1.0,             # Image magnification
    paragraph=False,           # Merge into paragraphs
    min_size=20,               # Min text region size
    rotation_info=None,        # Try rotations [90, 180, 270]
)
```

---

## Supported Languages

### Language Groups

EasyOCR groups languages that share character sets:

| Group | Languages | Script |
|-------|-----------|--------|
| **Latin** | en, fr, de, es, pt, it, nl, ... | Latin |
| **Arabic** | ar, fa, ur | Arabic |
| **CJK** | zh-cn, zh-tw, ja, ko | CJK |
| **Cyrillic** | ru, uk, bg, sr | Cyrillic |
| **Devanagari** | hi, mr, ne | Devanagari |
| **Bengali** | bn, as | Bengali |
| **Thai** | th | Thai |
| **Tamil** | ta | Tamil |

```python
# Languages in same group can be combined freely
reader = easyocr.Reader(['en', 'fr', 'de'])  # All Latin

# Cross-group requires separate readers
reader_en = easyocr.Reader(['en'])
reader_zh = easyocr.Reader(['zh-cn', 'en'])  # Chinese + English
```

---

## Custom Training

### Fine-tuning

```python
# Prepare training data
# Format: images/ directory + labels.txt

# labels.txt:
# image1.jpg\tground truth text
# image2.jpg\tmore text here

# Train
python train.py --train_data ./train/ \
    --valid_data ./valid/ \
    --saved_model pretrained.pth \
    --num_iter 10000
```

### Training Data Format

```
dataset/
├── images/
│   ├── img_001.jpg
│   ├── img_002.jpg
│   └── ...
└── labels.txt
```

---

## Performance

### Accuracy Benchmarks

| Dataset | EasyOCR | Tesseract | PaddleOCR |
|---------|---------|-----------|-----------|
| ICDAR 2013 | 87.2% | 78.5% | 90.1% |
| ICDAR 2015 | 73.8% | 54.2% | 78.3% |
| IIIT5K | 85.1% | 69.3% | 89.7% |
| SVT | 82.4% | 63.1% | 86.2% |

*Word-level accuracy*

### Speed (GPU)

| Image Size | Detection | Recognition | Total |
|------------|-----------|-------------|-------|
| 640×480 | 0.15s | 0.08s | 0.23s |
| 1280×720 | 0.35s | 0.12s | 0.47s |
| 1920×1080 | 0.60s | 0.18s | 0.78s |

*NVIDIA RTX 3060, batch_size=1*

---

## Strengths

1. **Ease of use** — 3 lines of code to start
2. **Language support** — 80+ languages
3. **Scene text** — Handles photos and documents
4. **GPU acceleration** — Fast with CUDA
5. **Detection included** — No separate detector needed
6. **Active community** — Frequent updates, good issue support
7. **Pip installable** — Simple deployment

---

## Weaknesses

1. **Accuracy** — Below PaddleOCR and newer models on benchmarks
2. **Memory** — Multiple language models consume RAM
3. **Speed** — Slower than optimized C++ engines
4. **Layout analysis** — No structural analysis (tables, columns)
5. **Training tools** — Less polished than PaddleOCR
6. **Model size** — Large downloads per language

---

## Best For

- **Quick prototyping** — Fast integration into projects
- **Multi-language apps** — Wide language coverage
- **Scene text** — Signage, product labels, photos
- **Python projects** — Native Python API
- **Moderate accuracy needs** — When speed of development matters more
- **Small to medium volume** — Not optimized for massive batch processing

---

## Comparison

| Feature | EasyOCR | Tesseract | PaddleOCR |
|---------|---------|-----------|-----------|
| **API simplicity** | Best | Good | Good |
| **Languages** | 80+ | 100+ | 80+ |
| **Scene text** | Good | Poor | Best |
| **Document OCR** | Good | Good | Better |
| **GPU support** | Yes | No | Yes |
| **Model size** | Medium | Small | Small |
| **Training** | Basic | Good | Excellent |

---

## See Also

- [CNN-LSTM-CTC Overview](overview.md) — Architecture details
- [PaddleOCR](../cnn-attention/paddleocr.md) — Higher accuracy alternative
- [Tesseract v4-v5](tesseract-v4-v5.md) — CPU-only alternative
- [docTR](../cnn-attention/doctr.md) — Transformer-based alternative
