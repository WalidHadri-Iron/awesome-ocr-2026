# PaddleOCR-VL

> Baidu's vision-language extension to the mature PaddleOCR ecosystem combining traditional OCR strengths with VLM document understanding.

| Property | Value |
|----------|-------|
| **Developer** | Baidu PaddlePaddle |
| **GitHub** | PaddlePaddle/PaddleOCR |
| **License** | Apache 2.0 |
| **Parameters** | ~3B |
| **Release** | Q4 2024 |
| **OCRBench Score** | ~810 |

## Overview

PaddleOCR-VL represents Baidu's evolution of the highly successful PaddleOCR framework into the VLM era. While PaddleOCR v4 remains the fastest traditional OCR system (detection + recognition pipeline), PaddleOCR-VL adds a vision-language model component for tasks requiring deeper document understanding: layout analysis, table structure recognition, key-value extraction, and multilingual document processing with context awareness.

Released in Q4 2024, PaddleOCR-VL bridges two worlds: the speed and reliability of PaddleOCR's mature CNN-based pipeline with the flexibility and understanding of modern VLMs. Users can choose the right tool for the task: PaddleOCR v4 for pure text extraction (fastest), PaddleOCR-VL for structured document understanding (more accurate), or hybrid pipelines combining both.

The model inherits PaddleOCR's legendary Chinese language support while extending to 80+ languages through its VLM backbone. Baidu designed PaddleOCR-VL for production use: comprehensive documentation, extensive pre-trained models, integration with PaddlePaddle ecosystem, and proven deployment at massive scale across Baidu's services.

## Architecture

```
Input Document Image
    |
    v
┌──────────────────────────────────────┐
│ PaddleOCR v4 (Optional Fast Path)   │
│ - DBNet detection                    │
│ - SVTR recognition                   │
│ - <0.1 sec/page                      │
└──────────┬───────────────────────────┘
           |
           v (if structured understanding needed)
┌──────────────────────────────────────┐
│ Vision Encoder (ViT-L)               │
│ - 1024x1024 resolution               │
│ - PaddlePaddle optimized             │
│ - ~1B parameters                     │
└──────────┬───────────────────────────┘
           |
           v
┌──────────────────────────────────────┐
│ Cross-Modal Adapter                  │
│ - Aligns vision and language         │
│ - Layout-aware features              │
└──────────┬───────────────────────────┘
           |
           v
┌──────────────────────────────────────┐
│ Language Model (Qwen2-2B)            │
│ - OCR-specialized fine-tuning        │
│ - Chinese+multilingual focus         │
│ - ~2B parameters                     │
└──────────┬───────────────────────────┘
           |
           v
    Structured Output
    (Text + Layout + Key-Value Pairs)
```

## Hybrid Pipeline: Best of Both Worlds

PaddleOCR-VL offers flexible deployment modes:

### Mode 1: Pure Speed (PaddleOCR v4)

```python
# Traditional pipeline: fastest
from paddleocr import PaddleOCR

ocr = PaddleOCR(use_angle_cls=True, lang='en')
result = ocr.ocr('document.jpg')
# <0.1 sec/page, pure text extraction
```

### Mode 2: Structured Understanding (PaddleOCR-VL)

```python
# VLM pipeline: accurate structure
from paddleocr_vl import PaddleOCRVL

vl_model = PaddleOCRVL(lang='en')
result = vl_model.ocr('document.jpg', mode='structured')
# 0.5-1 sec/page, layout + structure
```

### Mode 3: Hybrid (Best of Both)

```python
# Use v4 for detection, VL for structure
result = vl_model.ocr(
    'document.jpg',
    use_detection='paddleocr',  # Fast detection
    use_structure='vl'           # Accurate structure
)
# Optimal speed/accuracy trade-off
```

## Key Innovations

### 1. Layout-Aware Features

PaddleOCR-VL preserves spatial layout during feature extraction:

```
Traditional OCR:          PaddleOCR-VL:
"Invoice #12345"          ┌─────────────────┐
"Date: 2024-01-15"        │ Invoice #12345  │ (top-right)
"Total: $1,234.56"        │ Date: ...       │ (header)
                          │ Total: ...      │ (summary box)
                          └─────────────────┘

Reading order + spatial relationships preserved
```

### 2. Chinese Language Excellence

Unmatched Chinese OCR performance:

```
Chinese Text:             PaddleOCR-VL:
简体中文 (Simplified)      99.2% accuracy
繁體中文 (Traditional)     98.7% accuracy
混合文本 (Mixed)           99.0% accuracy

Vertical text:            98.5% accuracy
古文 (Classical Chinese)   96.3% accuracy
```

### 3. Key-Value Extraction

Native support for structured data extraction:

```python
# Extract key-value pairs from forms
result = vl_model.extract_key_values('form.jpg')

# Output:
{
  "Name": "John Doe",
  "Date": "2024-01-15",
  "Amount": "$1,234.56",
  "Invoice #": "INV-12345"
}
```

## Performance

### OCR Benchmarks

| Benchmark | PaddleOCR-VL | PaddleOCR v4 | GOT-OCR | Ocean-OCR |
|-----------|--------------|--------------|---------|-----------|
| **OCRBench** | 810 | ~680 | 780 | 820 |
| **DocVQA** | 90.5 | N/A | 88.5 | 93.1 |
| **Chinese Benchmarks** | 96.8 | 95.2 | 89.1 | 92.3 |
| **ReCTS (Chinese Scene)** | 94.3 | 93.1 | 87.5 | 90.2 |

### Speed Comparison

| Mode | Speed (pages/hour) | Use Case |
|------|-------------------|----------|
| **PaddleOCR v4** | 5000-10000 | Pure text extraction |
| **PaddleOCR-VL (full)** | 800-1500 | Structured documents |
| **Hybrid mode** | 2000-3000 | Balance speed/structure |

### Language Support

| Language Category | Languages | Accuracy |
|------------------|-----------|----------|
| **Chinese** | Simplified, Traditional, Classical | 98%+ |
| **Latin** | English, French, German, Spanish, etc. (40+) | 95%+ |
| **Asian** | Japanese, Korean, Thai, Vietnamese (20+) | 93%+ |
| **Others** | Arabic, Hindi, Russian, etc. (20+) | 90%+ |

**Total: 80+ languages**

## Installation

```bash
# Install PaddlePaddle
pip install paddlepaddle-gpu

# Install PaddleOCR (includes v4 and VL)
pip install paddleocr paddleocr-vl

# Optional: install layout analysis
pip install paddlelayout
```

## Quick Start

### Basic OCR (Fast Path)

```python
from paddleocr import PaddleOCR

# Initialize with GPU
ocr = PaddleOCR(use_angle_cls=True, lang='en', use_gpu=True)

# Simple text extraction
result = ocr.ocr('document.jpg', cls=True)

for line in result:
    for word in line:
        box, (text, confidence) = word
        print(f"{text} ({confidence:.2f})")
```

### Structured Document Understanding

```python
from paddleocr_vl import PaddleOCRVL

# Initialize VL model
vl = PaddleOCRVL(lang='en', use_gpu=True)

# Extract with structure
result = vl.ocr('invoice.jpg', mode='structured')

# Result includes layout
print(result['layout'])  # Regions, reading order
print(result['text'])    # Extracted text
print(result['tables'])  # Table structures
```

### Chinese Document Processing

```python
# Excellent Chinese support
ocr_cn = PaddleOCRVL(lang='ch')

# Process Chinese document
result = ocr_cn.ocr('chinese_doc.jpg')

# Handles:
# - Simplified and traditional characters
# - Vertical text
# - Mixed Chinese-English
# - Seals and stamps
```

### Table Extraction

```python
# Extract tables with structure
result = vl.extract_tables('financial_report.jpg')

for table in result['tables']:
    print(f"Table with {len(table['rows'])} rows, {len(table['cols'])} cols")
    print(table['data'])  # Structured table data
```

### Key-Value Extraction (Forms)

```python
# Automatically extract form fields
result = vl.extract_key_values('form.jpg')

# Pre-trained on common form types:
# - Invoices
# - Receipts
# - Identity documents
# - Business cards
# - Forms

print(result['key_values'])
# {'Name': 'John Doe', 'Date': '2024-01-15', ...}
```

### Hybrid Pipeline (Speed + Accuracy)

```python
from paddleocr import PaddleOCR
from paddleocr_vl import PaddleOCRVL

# Fast detection with v4
ocr_v4 = PaddleOCR(lang='en')

# Accurate structure with VL
vl = PaddleOCRVL(lang='en')

def hybrid_ocr(image_path):
    """Fast detection + accurate structure"""
    # Step 1: Fast detection (v4)
    boxes = ocr_v4.ocr(image_path, det=True, rec=False)

    # Step 2: Accurate recognition + structure (VL)
    result = vl.ocr(image_path, detection_boxes=boxes)

    return result

# Best of both worlds
result = hybrid_ocr('document.jpg')
```

### Batch Processing

```python
from pathlib import Path

# Process directory
doc_dir = Path('documents/')
output_dir = Path('output/')
output_dir.mkdir(exist_ok=True)

vl = PaddleOCRVL(lang='en')

for img_path in doc_dir.glob('*.jpg'):
    result = vl.ocr(str(img_path), mode='structured')

    # Save as JSON
    output_file = output_dir / f"{img_path.stem}.json"
    with open(output_file, 'w', encoding='utf-8') as f:
        json.dump(result, f, ensure_ascii=False, indent=2)

    print(f"Processed: {img_path.name}")
```

### Multi-Language Documents

```python
# Automatic language detection
vl_auto = PaddleOCRVL(lang='auto')

# Handles mixed-language documents
result = vl_auto.ocr('multilingual_doc.jpg')

# Detected languages available in result
print(result['languages'])  # ['en', 'ch', 'fr']
```

## Deployment Options

### Server Deployment (PaddleServing)

```python
# Deploy as REST API
from paddle_serving_server import OpMaker
from paddle_serving_server import OpSeqMaker
from paddle_serving_server import Server

# Create serving config
op_maker = OpMaker()
read_op = op_maker.create('general_reader')
ocr_op = op_maker.create('paddleocr_vl')
response_op = op_maker.create('general_response')

# Start server
server = Server()
server.set_op_sequence([read_op, ocr_op, response_op])
server.load_model_config('paddleocr_vl_model')
server.prepare_server(port=9292)
server.run_server()
```

### Docker Deployment

```bash
# Pull official Docker image
docker pull paddlepaddle/paddleocr:latest-gpu

# Run container
docker run --gpus all -p 8866:8866 \
  paddlepaddle/paddleocr:latest-gpu
```

### Mobile Deployment (PaddleLite)

```python
# Export for mobile
from paddleocr_vl import export

export.to_paddle_lite(
    model_path='paddleocr_vl',
    output_path='paddleocr_vl_mobile',
    optimize_for='mobile'
)

# Deploy on iOS/Android with PaddleLite SDK
```

## Strengths

- **Mature ecosystem:** Built on proven PaddleOCR foundation
- **Chinese excellence:** Best-in-class Chinese OCR performance
- **Hybrid flexibility:** Choose speed (v4) or accuracy (VL) per task
- **80+ languages:** Comprehensive multilingual support
- **Production-ready:** Extensive documentation, deployment tools
- **Key-value extraction:** Native form field extraction
- **Open source:** Apache 2.0 license
- **Active community:** Large user base, regular updates

## Weaknesses

- **OCRBench score:** Lower than Ocean-OCR/Qwen2-VL (810 vs 820-866)
- **PaddlePaddle dependency:** Requires PaddlePaddle framework
- **Model size:** Larger download than pure PyTorch models
- **Documentation:** Primarily in Chinese (English improving)
- **Newer VL component:** VL extension less mature than core PaddleOCR
- **Limited reasoning:** Cannot answer questions about extracted text
- **Complex setup:** More configuration than simpler models

## Best For

- **Chinese documents:** Unmatched Chinese language support
- **Production pipelines:** Mature ecosystem, proven reliability
- **Hybrid workflows:** Need both speed and accuracy
- **Form processing:** Key-value extraction from structured forms
- **Multilingual documents:** 80+ language support
- **Baidu ecosystem:** Integration with other Baidu/Paddle products
- **Large-scale deployment:** PaddleServing for distributed inference
- **Mobile apps:** PaddleLite for on-device OCR

## PaddleOCR Evolution

| Version | Release | Key Feature | Best For |
|---------|---------|-------------|----------|
| **PaddleOCR v1-v3** | 2020-2022 | CNN pipeline | Speed |
| **PaddleOCR v4** | 2023 | SVTR recognition | Accuracy |
| **PaddleOCR-VL** | 2024 | VLM understanding | Structure |

## Integration with PaddlePaddle Ecosystem

PaddleOCR-VL integrates with:

- **PaddleLayout:** Document layout analysis
- **PaddleStructure:** Table structure recognition
- **PaddleNLP:** Text post-processing, NER
- **PaddleServing:** Model serving
- **PaddleLite:** Mobile deployment

## See Also

- [OCR-Specialized VLMs Overview](overview.md) — OCR-specialized model landscape
- [GOT-OCR 2.0](got-ocr.md) — Pure VLM approach
- [Ocean-OCR](ocean-ocr.md) — Higher OCRBench score
- [OlmOCR](olmocr.md) — Academic document focus
- [Traditional PaddleOCR v4](https://github.com/PaddlePaddle/PaddleOCR) — Fast baseline

## Sources

- [PaddleOCR GitHub](https://github.com/PaddlePaddle/PaddleOCR)
- [PaddleOCR-VL Documentation](https://paddlepaddle.github.io/PaddleOCR/)
- [PaddlePaddle Official Site](https://www.paddlepaddle.org.cn/)
- [Baidu Research Blog](https://research.baidu.com/)
