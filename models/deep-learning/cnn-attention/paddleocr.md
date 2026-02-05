# PaddleOCR

> Baidu's comprehensive, multilingual OCR toolkit with state-of-the-art accuracy and industry-grade optimization.

| | |
|---|---|
| **Developer** | Baidu (PaddlePaddle team) |
| **GitHub** | [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) |
| **License** | Apache 2.0 |
| **Framework** | PaddlePaddle (PyTorch wrapper available) |
| **First Release** | 2020 |
| **Stars** | 45k+ |

---

## Overview

PaddleOCR is one of the most feature-complete open-source OCR systems available. Developed by Baidu, it provides text detection, recognition, layout analysis, table recognition, and key information extraction in a single package. The PP-OCR series (PP-OCRv1 through v4) has iteratively refined a lightweight, high-accuracy pipeline optimized for both server and mobile deployment.

PaddleOCR achieves competitive or state-of-the-art accuracy across multiple benchmarks while maintaining small model sizes suitable for edge deployment.

---

## Architecture: PP-OCRv4

```
Input Image
      ↓
┌─────────────────────────┐
│  Text Detection          │
│  (DB / DB++)             │
│  Differentiable          │
│  Binarization            │
└─────────────────────────┘
      ↓
Detected Text Regions
      ↓
┌─────────────────────────┐
│  Direction Classifier    │
│  (0° vs 180°)           │
│  (optional)              │
└─────────────────────────┘
      ↓
┌─────────────────────────┐
│  Text Recognition        │
│  (SVTR / SVTR-LCNet)    │
│  ┌────────────────────┐ │
│  │ Lightweight CNN     │ │
│  │ (PP-LCNet/MobileNet)│ │
│  ├────────────────────┤ │
│  │ Global Mixing Block │ │
│  │ (SVTR attention)    │ │
│  ├────────────────────┤ │
│  │ CTC Head           │ │
│  └────────────────────┘ │
└─────────────────────────┘
      ↓
Recognized Text
```

### PP-OCR Version Evolution

| Version | Year | Detection | Recognition | Key Improvement |
|---------|------|-----------|-------------|-----------------|
| **v1** | 2020 | DB | CRNN | Baseline pipeline |
| **v2** | 2021 | DB | CRNN | Knowledge distillation |
| **v3** | 2022 | DB++ | SVTR-LCNet | SVTR attention module |
| **v4** | 2023 | DB++ | SVTR-LCNetV2 | Better feature extraction |

---

## Detection: DB (Differentiable Binarization)

```
Feature Map
      ↓
┌─────────────────┐
│ Probability Map │  → P(pixel is text)
│                 │
│ Threshold Map   │  → Adaptive threshold
└─────────────────┘
      ↓
Binary Map = sigmoid(k × (P - T))

Where k controls sharpness (differentiable approximation)
```

DB advantages over EAST/CRAFT:
- Learnable binarization threshold per pixel
- No NMS post-processing needed
- Handles arbitrary-shaped text

---

## Recognition: SVTR-LCNet

PP-OCRv3+ uses SVTR (Scene Visual Transformer for Recognition):

```
Input (3 × 48 × 320)
      ↓
┌──────────────────────┐
│ PP-LCNet (lightweight│
│ CNN backbone)        │
└──────────────────────┘
      ↓
┌──────────────────────┐
│ SVTR Mixing Blocks   │
│ • Local mixing       │
│   (character features)│
│ • Global mixing      │
│   (context)          │
└──────────────────────┘
      ↓
┌──────────────────────┐
│ CTC or Attention Head│
└──────────────────────┘
      ↓
Text Output
```

---

## Installation

### pip

```bash
# Install PaddleOCR
pip install paddleocr

# PaddlePaddle GPU
pip install paddlepaddle-gpu

# PaddlePaddle CPU only
pip install paddlepaddle
```

### Docker

```bash
docker pull paddlecloud/paddleocr:latest
```

---

## Quick Start

### Python API

```python
from paddleocr import PaddleOCR

# Initialize (downloads models automatically)
ocr = PaddleOCR(use_angle_cls=True, lang='en')

# Full pipeline: detect + classify + recognize
results = ocr.ocr('document.png', cls=True)

for line in results[0]:
    bbox, (text, confidence) = line
    print(f'{text} ({confidence:.2f})')
```

### Multi-Language

```python
# Chinese
ocr = PaddleOCR(lang='ch')

# Japanese
ocr = PaddleOCR(lang='japan')

# Korean
ocr = PaddleOCR(lang='korean')

# Arabic
ocr = PaddleOCR(lang='ar')
```

### Command Line

```bash
# Run OCR on image
paddleocr --image_dir ./imgs/test.jpg --use_angle_cls true --lang en

# Detection only
paddleocr --image_dir ./imgs/test.jpg --rec false

# Recognition only
paddleocr --image_dir ./imgs/test_crop.jpg --det false
```

### Detection Only

```python
ocr = PaddleOCR(rec=False)
results = ocr.ocr('image.png', rec=False)

# results: list of bounding box coordinates
```

### Recognition Only

```python
ocr = PaddleOCR(det=False)
results = ocr.ocr('cropped_text.png', det=False)
```

---

## Model Zoo

### Pre-trained Models

| Model | Language | Det Model Size | Rec Model Size |
|-------|----------|---------------|----------------|
| **PP-OCRv4** | Chinese+English | 4.7MB | 10MB |
| **PP-OCRv4 Server** | Chinese+English | 110MB | 71MB |
| **en_PP-OCRv4** | English | 4.7MB | 10MB |
| **korean_PP-OCRv4** | Korean | 4.7MB | 11MB |
| **japan_PP-OCRv4** | Japanese | 4.7MB | 11MB |
| **arabic_PP-OCRv4** | Arabic | 4.7MB | 11MB |

### Model Variants

| Variant | Use Case | Speed | Accuracy |
|---------|----------|-------|----------|
| **Mobile** | Edge/mobile | Fast | Good |
| **Server** | High accuracy | Slower | Best |
| **Slim** | Quantized mobile | Fastest | Lower |

---

## Advanced Features

### Layout Analysis (PP-Structure)

```python
from paddleocr import PPStructure

engine = PPStructure(show_log=False)
result = engine('document.pdf')

for item in result:
    print(item['type'])  # 'text', 'table', 'figure', 'title'
    print(item['res'])
```

### Table Recognition

```python
engine = PPStructure(table=True)
result = engine('table_image.png')

# Returns HTML table structure
for item in result:
    if item['type'] == 'table':
        print(item['res']['html'])
```

### Key Information Extraction (KIE)

```python
from paddleocr import PaddleOCR

# Extract structured data from forms/receipts
ocr = PaddleOCR(use_angle_cls=True)
result = ocr.ocr('receipt.jpg')
```

---

## Training Custom Models

### Detection Training

```bash
python tools/train.py -c configs/det/det_mv3_db.yml \
    -o Global.pretrained_model=pretrained/MobileNetV3_large_x0_5 \
    Train.dataset.data_dir=./train_data/
```

### Recognition Training

```bash
python tools/train.py -c configs/rec/PP-OCRv4/en_PP-OCRv4_rec.yml \
    -o Global.pretrained_model=pretrained/en_PP-OCRv4_rec \
    Train.dataset.data_dir=./train_data/
```

### Training Data Format

**Detection:**
```
train_data/
├── images/
│   ├── img_001.jpg
│   └── ...
└── label.txt
# label.txt format:
# img_001.jpg [{"transcription":"text","points":[[x1,y1],[x2,y2],...]}]
```

**Recognition:**
```
train_data/
├── images/
│   ├── word_001.jpg
│   └── ...
└── label.txt
# label.txt format:
# images/word_001.jpg text_content
```

---

## Deployment

### ONNX Export

```python
# Export to ONNX
paddle2onnx --model_dir ./inference/det \
    --model_filename inference.pdmodel \
    --params_filename inference.pdiparams \
    --save_file ./onnx/det.onnx
```

### TensorRT Acceleration

```python
ocr = PaddleOCR(
    use_tensorrt=True,
    precision='fp16',
    gpu_mem=2000,
)
```

### Mobile (Paddle Lite)

```bash
# Convert to Paddle Lite format
paddle_lite_opt --model_file=inference.pdmodel \
    --param_file=inference.pdiparams \
    --optimize_out=lite_model \
    --valid_targets=arm
```

---

## Performance

### Accuracy Benchmarks

| Model | Chinese Scene | English Scene | Document |
|-------|--------------|---------------|----------|
| PP-OCRv4 Mobile | 78.5% | 82.3% | 90.1% |
| PP-OCRv4 Server | 82.1% | 86.7% | 94.3% |
| EasyOCR | 70.2% | 73.8% | 85.6% |
| Tesseract | 55.3% | 78.5% | 88.2% |

*F1-score for detection + word accuracy for recognition*

### Speed (PP-OCRv4 Mobile)

| Device | Inference Time | FPS |
|--------|---------------|-----|
| GPU (V100) | 8ms | 125 |
| CPU (Intel i7) | 45ms | 22 |
| Mobile (Snapdragon 865) | 120ms | 8 |
| Edge (RK3588) | 200ms | 5 |

---

## Strengths

1. **Accuracy** — State-of-the-art across multiple benchmarks
2. **Model size** — Ultra-lightweight mobile models (~15MB total)
3. **Complete pipeline** — Detection + recognition + layout + table + KIE
4. **Language support** — 80+ languages
5. **Deployment** — ONNX, TensorRT, Paddle Lite, mobile
6. **Training tools** — Well-documented training pipeline
7. **Active development** — Frequent releases, large community

---

## Weaknesses

1. **PaddlePaddle dependency** — Less mainstream than PyTorch/TF
2. **Documentation** — Best docs in Chinese, English docs lag
3. **Community** — Most discussion in Chinese forums
4. **Complexity** — Many config options can be overwhelming
5. **Handwriting** — Not specialized for handwritten text

---

## Best For

- **Production OCR** — High accuracy with small models
- **Mobile/edge deployment** — Optimized for resource constraints
- **Chinese/CJK text** — Particularly strong
- **Document intelligence** — Layout, tables, KIE
- **Multi-language** — Broad coverage
- **Custom training** — Well-structured training pipeline

---

## See Also

- [CNN-Attention Overview](overview.md) — Architecture details
- [EasyOCR](../cnn-lstm-ctc/easyocr.md) — Simpler alternative
- [docTR](doctr.md) — PyTorch/TF alternative
- [PP-OCRv4/v5](../end-to-end/ppocrv4-5.md) — Latest end-to-end versions
