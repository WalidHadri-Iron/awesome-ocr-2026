# PP-OCRv4/v5

> Baidu's latest production-optimized OCR pipeline with iterative improvements in detection, recognition, and deployment efficiency.

| | |
|---|---|
| **Developer** | Baidu (PaddlePaddle team) |
| **GitHub** | [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) |
| **License** | Apache 2.0 |
| **Framework** | PaddlePaddle |
| **PP-OCRv4** | 2023 |
| **PP-OCRv5** | 2024 |

---

## Overview

PP-OCRv4 and PP-OCRv5 represent the latest iterations in Baidu's PP-OCR series, each introducing targeted improvements to the detection, recognition, and post-processing stages. These versions focus on maximizing accuracy while keeping models small enough for mobile and edge deployment.

The PP-OCR series has been the most actively developed open-source OCR pipeline, with each version incorporating the latest research findings into a production-ready system.

---

## Evolution

| Version | Year | Detection | Recognition | Key Change |
|---------|------|-----------|-------------|------------|
| **v1** | 2020 | DB + MobileNetV3 | CRNN | Baseline |
| **v2** | 2021 | DB + MobileNetV3 | CRNN | Knowledge distillation |
| **v3** | 2022 | DB++ | SVTR-LCNet | SVTR attention module |
| **v4** | 2023 | DB++ improved | SVTR-LCNetV2 | LCNetV2 backbone |
| **v5** | 2024 | Enhanced DB | SVTR++ | Further refinements |

---

## PP-OCRv4 Architecture

```
Input Image
      ↓
┌──────────────────────────────┐
│  Detection: DB++ (improved)   │
│  ┌────────────────────────┐  │
│  │ LCNetV2 Backbone       │  │
│  │ (lightweight CNN)      │  │
│  ├────────────────────────┤  │
│  │ FPN Neck               │  │
│  │ (multi-scale features) │  │
│  ├────────────────────────┤  │
│  │ DB Head                │  │
│  │ (prob + threshold map) │  │
│  └────────────────────────┘  │
│  Model size: 4.7MB           │
└──────────────────────────────┘
      ↓
Text Regions
      ↓
┌──────────────────────────────┐
│  Direction Classifier         │
│  (0° vs 180° rotation)       │
│  Model size: 900KB           │
└──────────────────────────────┘
      ↓
┌──────────────────────────────┐
│  Recognition: SVTR-LCNetV2   │
│  ┌────────────────────────┐  │
│  │ LCNetV2 Backbone       │  │
│  ├────────────────────────┤  │
│  │ SVTR Mixing Blocks     │  │
│  │ (local + global)       │  │
│  ├────────────────────────┤  │
│  │ CTC Head               │  │
│  └────────────────────────┘  │
│  Model size: 10MB            │
└──────────────────────────────┘
      ↓
Recognized Text
```

### PP-OCRv4 Improvements Over v3

| Component | v3 | v4 | Improvement |
|-----------|----|----|-------------|
| **Det backbone** | LCNet | LCNetV2 | Better features |
| **Det training** | Standard | Teacher-student | +1.5% det F1 |
| **Rec backbone** | LCNet | LCNetV2 | Lighter, faster |
| **Rec attention** | SVTR module | Improved SVTR | +2% word acc |
| **Total size** | ~15MB | ~15MB | Same efficiency |

---

## PP-OCRv5 Improvements

PP-OCRv5 adds:

| Feature | Description |
|---------|-------------|
| **Better detection** | Improved handling of small/dense text |
| **Enhanced recognition** | SVTR++ with improved mixing |
| **Data augmentation** | CopyPaste, TextImage augmentation |
| **Training strategy** | Progressive learning rate, longer training |
| **Unicode** | Better multilingual character support |

---

## Model Variants

### Mobile Models (Lightweight)

| Component | Model Size | Accuracy | Use Case |
|-----------|-----------|----------|----------|
| Det (mobile) | 4.7MB | Good | Phone/edge |
| Cls (mobile) | 900KB | Good | Rotation |
| Rec (mobile) | 10MB | Good | Phone/edge |
| **Total** | **~15MB** | **Good** | **Mobile** |

### Server Models (High-Accuracy)

| Component | Model Size | Accuracy | Use Case |
|-----------|-----------|----------|----------|
| Det (server) | 110MB | Best | Server/GPU |
| Rec (server) | 71MB | Best | Server/GPU |
| **Total** | **~180MB** | **Best** | **Server** |

---

## Installation

```bash
# Install PaddleOCR
pip install paddleocr

# CPU-only
pip install paddlepaddle

# GPU
pip install paddlepaddle-gpu
```

---

## Quick Start

### Python API

```python
from paddleocr import PaddleOCR

# PP-OCRv4 (default)
ocr = PaddleOCR(use_angle_cls=True, lang='en', ocr_version='PP-OCRv4')

results = ocr.ocr('document.png')
for line in results[0]:
    bbox, (text, confidence) = line
    print(f'{text} ({confidence:.2f})')
```

### Explicitly Select Version

```python
# PP-OCRv4
ocr_v4 = PaddleOCR(ocr_version='PP-OCRv4', lang='en')

# PP-OCRv3 (if needed)
ocr_v3 = PaddleOCR(ocr_version='PP-OCRv3', lang='en')
```

### CLI

```bash
# PP-OCRv4
paddleocr --image_dir document.png --use_angle_cls true --lang en --ocr_version PP-OCRv4

# Server model for higher accuracy
paddleocr --image_dir document.png --det_model_dir PP-OCRv4/det/server --rec_model_dir PP-OCRv4/rec/server
```

---

## Training Strategy

### Knowledge Distillation

PP-OCRv4 uses distillation to compress accuracy into small models:

```
Teacher Model (large, accurate)
      │
      │ Soft labels
      ↓
Student Model (small, fast)
      │
      │ Combined loss:
      │ L = α × L_hard + (1-α) × L_soft
      ↓
Lightweight but accurate model
```

### Data Augmentation Pipeline

```
Original Image
      ↓
┌─────────────────┐
│ Random crop     │
│ Random rotate   │
│ Color jitter    │
│ TextImage blend │  ← New in v4
│ CopyPaste       │  ← New in v4
└─────────────────┘
      ↓
Augmented Image
```

---

## Performance

### Accuracy Comparison

| Model | Chinese Scene | English Scene | Document |
|-------|--------------|---------------|----------|
| PP-OCRv3 Mobile | 74.2% | 78.1% | 87.3% |
| PP-OCRv4 Mobile | 78.5% | 82.3% | 90.1% |
| PP-OCRv4 Server | 82.1% | 86.7% | 94.3% |

*F1-score for detection + word accuracy for recognition*

### Speed Comparison

| Model | CPU (ms) | GPU (ms) | Mobile (ms) |
|-------|----------|----------|-------------|
| PP-OCRv3 Mobile | 50 | 10 | 130 |
| PP-OCRv4 Mobile | 45 | 8 | 120 |
| PP-OCRv4 Server | 200 | 30 | — |

*Per-image inference time*

### vs Other Tools

| Feature | PP-OCRv4 | Tesseract | EasyOCR | Surya |
|---------|----------|-----------|---------|-------|
| **Model size** | 15MB | 20MB/lang | 100MB+ | 1.5GB |
| **Languages** | 80+ | 100+ | 80+ | 90+ |
| **GPU support** | Yes | No | Yes | Yes |
| **Mobile** | Yes | No | No | No |
| **Layout** | Yes | No | No | Yes |
| **Tables** | Yes | No | No | Yes |

---

## Deployment Options

### ONNX

```python
# Export to ONNX
paddle2onnx --model_dir inference/det \
    --model_filename inference.pdmodel \
    --params_filename inference.pdiparams \
    --save_file det.onnx
```

### TensorRT

```python
ocr = PaddleOCR(use_tensorrt=True, precision='fp16')
```

### Paddle Lite (Mobile)

```bash
paddle_lite_opt --model_file=inference.pdmodel \
    --param_file=inference.pdiparams \
    --optimize_out=lite_model \
    --valid_targets=arm
```

### OpenVINO (Intel)

```python
ocr = PaddleOCR(use_openvino=True)
```

---

## Strengths

1. **Tiny models** — 15MB total for mobile pipeline
2. **Production-tested** — Used in Baidu's products
3. **Iterative improvement** — Each version measurably better
4. **Deployment flexibility** — ONNX, TRT, Lite, OpenVINO
5. **Knowledge distillation** — Server accuracy in mobile size
6. **Complete pipeline** — Detection + classification + recognition

---

## Weaknesses

1. **PaddlePaddle** — Less mainstream framework
2. **Documentation** — Best resources in Chinese
3. **Configuration** — Many options to tune
4. **Handwriting** — Not specialized for handwritten text
5. **Version fragmentation** — Many versions, confusing choices

---

## Best For

- **Production deployment** — Optimized for real-world use
- **Mobile/edge OCR** — Ultra-small models
- **Chinese/CJK** — Strong on Chinese text
- **Upgrading** — Replace v3 with v4 for free accuracy gains
- **Multi-device** — Same pipeline across GPU/CPU/mobile

---

## See Also

- [End-to-End Overview](overview.md) — Architecture context
- [PaddleOCR](../cnn-attention/paddleocr.md) — Full toolkit details
- [Surya](surya.md) — Document-focused alternative
- [SVTR](../transformer-based/svtr.md) — Recognition architecture used
