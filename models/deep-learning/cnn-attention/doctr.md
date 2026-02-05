# docTR

> Document Text Recognition library with a focus on clean API design and document-oriented OCR.

| | |
|---|---|
| **Developer** | Mindee |
| **GitHub** | [mindee/doctr](https://github.com/mindee/doctr) |
| **License** | Apache 2.0 |
| **Framework** | PyTorch and TensorFlow |
| **First Release** | 2021 |
| **Stars** | 4k+ |

---

## Overview

docTR (Document Text Recognition) is an OCR library developed by Mindee, a document processing company. It provides a clean, Pythonic API for end-to-end document text extraction with both PyTorch and TensorFlow backends. docTR emphasizes document processing (invoices, receipts, forms) over scene text, and includes built-in support for PDF input.

The library implements modern detection and recognition architectures with a focus on practical deployment, including ONNX export and TensorRT support.

---

## Architecture

```
Input (Image or PDF)
      ↓
┌─────────────────────────┐
│  Preprocessing           │
│  • PDF rendering         │
│  • Resize/normalize      │
└─────────────────────────┘
      ↓
┌─────────────────────────┐
│  Text Detection          │
│  • DBNet (default)       │
│  • LinkNet               │
│  • FAST                  │
└─────────────────────────┘
      ↓
┌─────────────────────────┐
│  Crop Extraction         │
│  (perspective transform) │
└─────────────────────────┘
      ↓
┌─────────────────────────┐
│  Text Recognition        │
│  • CRNN (CTC)           │
│  • SAR (Attention)       │
│  • MASTER (Attention)    │
│  • ViTSTR (Transformer)  │
│  • PARSeq (Transformer)  │
└─────────────────────────┘
      ↓
┌─────────────────────────┐
│  Document Reconstruction │
│  • Words → Lines         │
│  • Lines → Blocks        │
│  • Blocks → Pages        │
└─────────────────────────┘
      ↓
Structured Document Object
```

### Detection Models

| Model | Architecture | Speed | Accuracy |
|-------|-------------|-------|----------|
| **db_resnet50** | DBNet + ResNet-50 | Medium | High |
| **db_mobilenet_v3** | DBNet + MobileNetV3 | Fast | Good |
| **linknet_resnet18** | LinkNet + ResNet-18 | Fast | Good |
| **fast_base** | FAST | Fast | Good |

### Recognition Models

| Model | Architecture | Type | Accuracy |
|-------|-------------|------|----------|
| **crnn_vgg16_bn** | CRNN + VGG16 | CTC | Good |
| **crnn_mobilenet_v3** | CRNN + MobileNetV3 | CTC | Fast |
| **sar_resnet31** | SAR + ResNet-31 | Attention | Better |
| **master** | MASTER | Multi-head Attn | Better |
| **vitstr_small** | ViTSTR | Transformer | Good |
| **parseq** | PARSeq | Transformer | Best |

---

## Installation

```bash
# PyTorch backend
pip install "python-doctr[torch]"

# TensorFlow backend
pip install "python-doctr[tf]"

# With visualization support
pip install "python-doctr[torch,viz]"
```

---

## Quick Start

### Basic Usage

```python
from doctr.io import DocumentFile
from doctr.models import ocr_predictor

# Load model
predictor = ocr_predictor(pretrained=True)

# Read document (supports images and PDFs)
doc = DocumentFile.from_images("document.png")
# or
doc = DocumentFile.from_pdf("document.pdf")

# Run OCR
result = predictor(doc)

# Print text
print(result.render())
```

### Accessing Structured Output

```python
result = predictor(doc)

# Hierarchical access
for page in result.pages:
    for block in page.blocks:
        for line in block.lines:
            for word in line.words:
                print(f'{word.value} (conf: {word.confidence:.2f})')
                print(f'  bbox: {word.geometry}')
```

### Custom Model Selection

```python
from doctr.models import ocr_predictor

# Choose specific detection and recognition models
predictor = ocr_predictor(
    det_arch='db_resnet50',
    reco_arch='parseq',
    pretrained=True,
)
```

### Export to JSON

```python
result = predictor(doc)

# Export as JSON
json_output = result.export()

# Structure:
# {
#   "pages": [{
#     "blocks": [{
#       "lines": [{
#         "words": [{
#           "value": "text",
#           "confidence": 0.95,
#           "geometry": [[x1,y1], [x2,y2]]
#         }]
#       }]
#     }]
#   }]
# }
```

---

## Document Object Model

docTR returns structured output:

```
Document
├── Page 1
│   ├── Block 1
│   │   ├── Line 1
│   │   │   ├── Word 1 ("Invoice", 0.99)
│   │   │   └── Word 2 ("#12345", 0.97)
│   │   └── Line 2
│   │       └── Word 1 ("Date:", 0.98)
│   └── Block 2
│       └── ...
└── Page 2
    └── ...
```

Each element has:
- `geometry`: Bounding box coordinates (relative)
- `confidence`: Recognition confidence
- `value`: Text content (words only)

---

## Configuration

### Predictor Options

```python
predictor = ocr_predictor(
    det_arch='db_resnet50',       # Detection model
    reco_arch='crnn_vgg16_bn',    # Recognition model
    pretrained=True,               # Use pretrained weights
    assume_straight_pages=True,    # Skip rotation detection
    straighten_pages=False,        # Deskew pages
    preserve_aspect_ratio=True,    # Maintain aspect ratio
    symmetric_pad=True,            # Symmetric padding
    export_as_straight_boxes=False,# Rotated → straight boxes
)
```

### Preprocessing

```python
from doctr.transforms import Resize, Normalize

# Custom transforms
transform = T.Compose([
    T.Resize((1024, 1024)),
    T.Normalize(mean=[0.5], std=[0.5]),
])
```

---

## Training

### Recognition Training

```python
from doctr.datasets import CORD
from doctr.models import recognition

# Load dataset
train_set = CORD(train=True, recognition_task=True)
val_set = CORD(train=False, recognition_task=True)

# Build model
model = recognition.crnn_vgg16_bn(pretrained=True)

# Training loop (PyTorch)
optimizer = torch.optim.Adam(model.parameters(), lr=1e-4)
```

### Detection Training

```python
from doctr.models import detection

model = detection.db_resnet50(pretrained=True)

# Fine-tune on custom data
# Requires images + annotation format
```

### Built-in Datasets

| Dataset | Type | Description |
|---------|------|-------------|
| **CORD** | Receipts | Consolidated Receipt Dataset |
| **SROIE** | Receipts | Scanned Receipts OCR |
| **FUNSD** | Forms | Form Understanding |
| **DocArE** | Documents | Document analysis |
| **IIIT5K** | Words | Scene text words |
| **SVT** | Words | Street View Text |
| **SynthText** | Synthetic | Synthetic scene text |

---

## Deployment

### ONNX Export

```python
from doctr.models import ocr_predictor

predictor = ocr_predictor(pretrained=True)

# Export detection model
predictor.det_predictor.model.export_to_onnx("det_model.onnx")

# Export recognition model
predictor.reco_predictor.model.export_to_onnx("reco_model.onnx")
```

### Hugging Face Integration

```python
from doctr.models import ocr_predictor

# Push to Hugging Face Hub
predictor.det_predictor.model.push_to_hf_hub("my-det-model")
predictor.reco_predictor.model.push_to_hf_hub("my-reco-model")

# Load from Hub
from doctr.models import from_hub
model = from_hub("mindee/my-model")
```

---

## Performance

### Benchmarks

| Model | FUNSD (det) | CORD (det) | FUNSD (reco) | CORD (reco) |
|-------|-------------|------------|--------------|-------------|
| db_resnet50 + crnn | 82.1% | 87.3% | 88.5% | 92.1% |
| db_resnet50 + sar | 82.1% | 87.3% | 90.2% | 93.8% |
| db_resnet50 + parseq | 82.1% | 87.3% | 92.4% | 95.1% |

*F1 for detection, word accuracy for recognition*

---

## Strengths

1. **Clean API** — Pythonic, well-designed interface
2. **Dual backend** — PyTorch and TensorFlow support
3. **PDF support** — Native PDF handling
4. **Structured output** — Document object model (pages → blocks → lines → words)
5. **Model variety** — Multiple detection and recognition options
6. **HuggingFace** — Hub integration for model sharing
7. **Active maintenance** — Regular updates by Mindee

---

## Weaknesses

1. **Document focus** — Less optimized for scene text
2. **Language support** — Fewer languages than PaddleOCR/EasyOCR
3. **Community size** — Smaller than PaddleOCR
4. **Speed** — Not as optimized as PaddleOCR for production
5. **Layout analysis** — Basic compared to specialized tools

---

## Best For

- **Document processing** — Invoices, receipts, forms
- **Python projects** — Clean, idiomatic Python API
- **PDF workflows** — Native PDF input support
- **Prototyping** — Quick to set up and evaluate
- **Research** — Easy to swap detection/recognition models
- **Dual framework** — Teams using PyTorch or TensorFlow

---

## See Also

- [CNN-Attention Overview](overview.md) — Architecture details
- [PaddleOCR](paddleocr.md) — More complete production toolkit
- [MMOCR](mmocr.md) — OpenMMLab alternative
- [Tesseract v4-v5](../cnn-lstm-ctc/tesseract-v4-v5.md) — Classic alternative
