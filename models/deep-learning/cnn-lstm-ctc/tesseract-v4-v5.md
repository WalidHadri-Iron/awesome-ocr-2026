# Tesseract v4/v5

> The world's most widely-used open-source OCR engine, with LSTM-based neural network recognition in v4+.

| | |
|---|---|
| **Developer** | Google (current maintainer) |
| **GitHub** | [tesseract-ocr/tesseract](https://github.com/tesseract-ocr/tesseract) |
| **License** | Apache 2.0 |
| **Language** | C++ |
| **First LSTM Release** | v4.0.0 (October 2018) |
| **Current Version** | v5.x |
| **Models** | 100+ languages |

---

## Overview

Tesseract v4 marked a fundamental shift from the classical feature-based approach (v1-v3) to LSTM-based neural network recognition. Developed primarily by Ray Smith at Google, the new architecture achieves significantly higher accuracy while maintaining the engine's hallmark broad language support.

Version 5.x continues refinement with better build systems, improved Unicode handling, and performance optimizations.

---

## History

| Version | Year | Key Changes |
|---------|------|-------------|
| **4.0.0** | 2018 | LSTM engine introduced |
| **4.1.0** | 2019 | Improved LSTM performance |
| **4.1.1** | 2020 | Bug fixes, stability |
| **5.0.0** | 2021 | Build system modernization |
| **5.1.0** | 2022 | Performance improvements |
| **5.2.0** | 2022 | Better Unicode support |
| **5.3.0** | 2023 | API refinements |
| **5.4.0** | 2024 | Continued improvements |

---

## Architecture

### LSTM Recognition Pipeline

```
Input Image
      ↓
┌─────────────────┐
│  Preprocessing  │
│  • Binarization │
│  • Deskew       │
│  • Line finding │
└─────────────────┘
      ↓
┌─────────────────┐
│  CNN Feature    │
│  Extraction     │
│  (VGSL network) │
└─────────────────┘
      ↓
┌─────────────────┐
│  Bidirectional  │
│     LSTM        │
│  (2 layers)     │
└─────────────────┘
      ↓
┌─────────────────┐
│  CTC Decoding   │
│  • Greedy/Beam  │
└─────────────────┘
      ↓
┌─────────────────┐
│  Dictionary     │
│  Verification   │
│  (optional)     │
└─────────────────┘
      ↓
Output Text
```

### VGSL Network Specification

Tesseract uses Variable-size Graph Specification Language (VGSL) to define networks:

```
[1,0,0,1 Ct5,5,16 Mp3,3 Lfys64 Lfx128 Lrx128 Lfx256 O1c###]

Breakdown:
[1,0,0,1]    - Input: batch, height, width, depth
Ct5,5,16     - Conv 5×5, 16 outputs, tanh
Mp3,3        - MaxPool 3×3
Lfys64       - LSTM forward-only, y-direction, 64 units, sigmoid
Lfx128       - LSTM forward-only, x-direction, 128 units
Lrx128       - LSTM reversed, x-direction, 128 units
Lfx256       - LSTM forward, x-direction, 256 units
O1c###       - Output layer with ### classes
```

---

## Engine Modes

Tesseract v4+ supports multiple OCR Engine Modes (OEM):

| OEM | Name | Description |
|-----|------|-------------|
| **0** | Legacy | Original Tesseract engine (v3-style) |
| **1** | LSTM only | Neural network engine |
| **2** | Legacy + LSTM | Combined mode |
| **3** | Default | Based on available models |

```bash
# Use LSTM engine only
tesseract image.png output --oem 1

# Use legacy engine
tesseract image.png output --oem 0
```

---

## Installation

### Ubuntu/Debian

```bash
# Install from package manager
sudo apt install tesseract-ocr

# Install language data
sudo apt install tesseract-ocr-eng tesseract-ocr-fra tesseract-ocr-deu

# For all languages
sudo apt install tesseract-ocr-all
```

### macOS

```bash
brew install tesseract
brew install tesseract-lang  # Additional languages
```

### Windows

Download installer from [UB Mannheim](https://github.com/UB-Mannheim/tesseract/wiki) or use:

```powershell
choco install tesseract
```

### Python (pytesseract)

```bash
pip install pytesseract
```

---

## Quick Start

### Command Line

```bash
# Basic usage
tesseract image.png output

# Specify language
tesseract image.png output -l eng

# Multiple languages
tesseract image.png output -l eng+fra+deu

# Output to stdout
tesseract image.png stdout

# Get hOCR output
tesseract image.png output hocr

# Get searchable PDF
tesseract image.png output pdf

# Get TSV with confidence scores
tesseract image.png output tsv
```

### Python

```python
import pytesseract
from PIL import Image

# Basic usage
text = pytesseract.image_to_string(Image.open('image.png'))
print(text)

# With language specification
text = pytesseract.image_to_string(
    Image.open('image.png'),
    lang='eng+fra'
)

# Get detailed data
data = pytesseract.image_to_data(
    Image.open('image.png'),
    output_type=pytesseract.Output.DICT
)

# Get bounding boxes
boxes = pytesseract.image_to_boxes(Image.open('image.png'))

# Get hOCR
hocr = pytesseract.image_to_pdf_or_hocr(
    Image.open('image.png'),
    extension='hocr'
)
```

---

## Configuration

### Page Segmentation Modes (PSM)

| PSM | Description |
|-----|-------------|
| 0 | Orientation and script detection only |
| 1 | Auto page segmentation with OSD |
| 3 | Fully automatic (default) |
| 4 | Single column of variable text |
| 6 | Single uniform block of text |
| 7 | Single text line |
| 8 | Single word |
| 9 | Single word in circle |
| 10 | Single character |
| 11 | Sparse text |
| 12 | Sparse text with OSD |
| 13 | Raw line |

```bash
# Single line mode
tesseract image.png output --psm 7

# Single word mode
tesseract image.png output --psm 8
```

### Config Variables

```bash
# Whitelist characters
tesseract image.png output -c tessedit_char_whitelist=0123456789

# Blacklist characters
tesseract image.png output -c tessedit_char_blacklist=@#$%

# Preserve interword spaces
tesseract image.png output -c preserve_interword_spaces=1
```

---

## Model Types

### Standard Models (tessdata)

```
tessdata/
├── eng.traineddata      # English
├── fra.traineddata      # French
├── deu.traineddata      # German
└── ...
```

- Balance of speed and accuracy
- ~15-20MB per language

### Best Models (tessdata_best)

```
tessdata_best/
├── eng.traineddata      # English (best)
├── fra.traineddata      # French (best)
└── ...
```

- Highest accuracy
- Slower inference
- ~30-40MB per language
- Float-point models

### Fast Models (tessdata_fast)

```
tessdata_fast/
├── eng.traineddata      # English (fast)
├── fra.traineddata      # French (fast)
└── ...
```

- Integer quantized
- Fastest inference
- Lower accuracy
- ~5-10MB per language

---

## Training Custom Models

### Using tesstrain

```bash
# Clone tesstrain
git clone https://github.com/tesseract-ocr/tesstrain.git

# Prepare ground truth
# Format: image.png and image.gt.txt pairs

# Start training
make training MODEL_NAME=mymodel START_MODEL=eng \
    TESSDATA=/usr/share/tesseract-ocr/5/tessdata \
    GROUND_TRUTH_DIR=./ground_truth
```

### Training Data Format

```
ground_truth/
├── line1.png
├── line1.gt.txt     # "This is line one"
├── line2.png
├── line2.gt.txt     # "Another line here"
└── ...
```

### Fine-tuning

```bash
# Fine-tune from existing model
lstmtraining \
    --model_output output/mymodel \
    --continue_from eng.lstm \
    --traineddata eng.traineddata \
    --train_listfile train_list.txt \
    --max_iterations 10000
```

---

## Performance

### Accuracy Benchmarks

| Test Set | tessdata | tessdata_best | tessdata_fast |
|----------|----------|---------------|---------------|
| Clean English | 97% | 98.5% | 95% |
| Newspaper | 94% | 96% | 91% |
| Historical | 88% | 92% | 83% |

*Character accuracy*

### Speed Comparison

| Model Type | Pages/min (A4) | Relative |
|------------|----------------|----------|
| tessdata_fast | 12 | 1.5x |
| tessdata | 8 | 1.0x |
| tessdata_best | 4 | 0.5x |

*Single-threaded, typical document*

---

## Strengths

1. **Language coverage** — 100+ languages with trained models
2. **Open source** — Apache 2.0 license, active community
3. **Mature** — Decades of development, stable API
4. **Flexible output** — Text, hOCR, PDF, TSV, ALTO
5. **Trainable** — Custom model training supported
6. **No GPU required** — CPU-only, works anywhere
7. **Integration** — Bindings for Python, Java, .NET, etc.

---

## Weaknesses

1. **Scene text** — Struggles with curved/artistic text
2. **Layout** — Limited complex layout handling
3. **Speed** — Slower than GPU-accelerated alternatives
4. **Preprocessing** — Often needs image preprocessing
5. **Handwriting** — Poor handwritten text support
6. **Modern formats** — No native PDF parsing

---

## Best For

- **Document digitization** — Books, articles, forms
- **Multi-language projects** — Broad language support
- **Resource-constrained** — CPU-only environments
- **Open-source requirements** — Permissive licensing
- **Historical documents** — With fine-tuning
- **Batch processing** — High-volume document workflows

---

## Comparison with v3

| Aspect | Tesseract v3 | Tesseract v4/v5 |
|--------|--------------|-----------------|
| **Architecture** | Feature-based | LSTM neural network |
| **Accuracy** | ~95% | ~98% |
| **Training** | Box files | Line images |
| **Languages** | 100+ | 100+ |
| **Speed** | Faster | Slower (best models) |
| **Model size** | Smaller | Larger |

---

## See Also

- [CNN-LSTM-CTC Overview](overview.md) — Architecture details
- [Tesseract v1-v3](../../pre-deep-learning/feature-based/tesseract-v1-v3.md) — Legacy version
- [Kraken](kraken.md) — Similar architecture for historical docs
- [EasyOCR](easyocr.md) — Alternative with more scene text focus
