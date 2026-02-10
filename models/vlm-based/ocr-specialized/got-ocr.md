# GOT-OCR 2.0

> The pioneering OCR-2.0 paradigm: unified vision-language model for all OCR tasks from plain text to complex formulas.

| Property | Value |
|----------|-------|
| **Developer** | StepFun (Ucas-HaoranWei) |
| **GitHub** | Ucas-HaoranWei/GOT-OCR2.0 |
| **License** | Apache 2.0 |
| **Parameters** | ~1B (580M vision + 500M language) |
| **Release** | Q1 2024 |
| **OCRBench Score** | ~780 |

## Overview

GOT-OCR 2.0 (General OCR Theory) is the pioneering model that introduced the OCR-2.0 paradigm: a unified vision-language architecture that handles all OCR tasks end-to-end without task-specific post-processing. Released in early 2024 by StepFun, GOT-OCR demonstrated that a compact 1B-parameter VLM could match or exceed traditional multi-stage OCR pipelines while being dramatically simpler to deploy and faster to run.

The model's innovation lies in its versatility. Unlike traditional OCR systems that require separate models for different content types (plain text, tables, formulas), GOT-OCR 2.0 processes everything through a single forward pass. It can extract plain text, recognize mathematical formulas (outputting LaTeX), parse tables (outputting markdown), interpret charts, and even read sheet music. This unified approach eliminates the complexity of maintaining separate detection, recognition, and post-processing modules.

GOT-OCR 2.0's compact size (1B parameters) and efficiency make it ideal for production deployment. It achieves 0.2-0.5 seconds per page on a single GPU, making it 10-50x faster than general-purpose VLMs like GPT-4V while maintaining competitive accuracy. The model's release sparked the OCR-specialized VLM revolution, inspiring subsequent models like Ocean-OCR, OlmOCR, and others.

## Architecture

```
Input Image (up to 1024x1024)
    |
    v
┌──────────────────────────────────────┐
│ High-Resolution Vision Encoder       │
│ - ViT-based architecture             │
│ - 1024x1024 native resolution        │
│ - Text-optimized feature extraction  │
│ - ~580M parameters                   │
└──────────┬───────────────────────────┘
           |
           v
┌──────────────────────────────────────┐
│ Vision-Language Projector            │
│ - Maps visual features to LLM space  │
│ - Preserves spatial relationships    │
│ - Compresses token sequence          │
└──────────┬───────────────────────────┘
           |
           v
┌──────────────────────────────────────┐
│ Language Model (Qwen2-0.5B)          │
│ - Processes visual tokens            │
│ - Generates structured output        │
│ - Supports LaTeX, markdown, plain    │
│ - ~500M parameters                   │
└──────────┬───────────────────────────┘
           |
           v
    Structured OCR Output
    (Text / LaTeX / Markdown / JSON)
```

## Key Innovation: OCR-2.0 Paradigm

GOT-OCR 2.0 introduced the OCR-2.0 paradigm, shifting from multi-stage pipelines to unified end-to-end processing:

### Traditional OCR (OCR-1.0)

```
┌──────────┐    ┌──────────┐    ┌──────────┐
│ Detection│ -> │Recognition│ -> │Post-Proc │
└──────────┘    └──────────┘    └──────────┘
     |               |                |
Different models    Different        Task-specific
for detection      models for text,  rules for each
and recognition    tables, formulas  content type
```

### GOT-OCR 2.0 (OCR-2.0)

```
┌────────────────────────────────────┐
│      Single Unified VLM            │
│  Vision Encoder + Language Model   │
└────────────────────────────────────┘
                |
                v
    Handles all OCR tasks:
    - Plain text
    - Tables (markdown)
    - Formulas (LaTeX)
    - Charts
    - Mixed content
```

**Advantages:**

- Single model deployment
- No task-specific tuning
- End-to-end differentiable
- Simpler pipeline
- Faster inference

## Supported Output Formats

GOT-OCR 2.0 can generate multiple output formats:

### Plain Text

```
Input: Document page
Output: "Invoice #12345\nDate: 2024-01-15\nTotal: $1,234.56"
```

### LaTeX (Mathematical Formulas)

```
Input: Math equation image
Output: "E = mc^2"
Output: "\int_{0}^{\infty} e^{-x^2} dx = \frac{\sqrt{\pi}}{2}"
```

### Markdown (Tables)

```
Input: Table image
Output:
| Product | Price | Qty |
|---------|-------|-----|
| Apple   | $1.50 | 10  |
| Orange  | $2.00 | 5   |
```

### Structured JSON

```
Input: Form/receipt
Output:
{
  "invoice_number": "12345",
  "date": "2024-01-15",
  "items": [...],
  "total": 1234.56
}
```

## Training Data

GOT-OCR 2.0 was trained on curated OCR-specific datasets:

**Text Data:**
- Synthetic text images (10M samples)
- Real-world documents (5M samples)
- Scene text datasets (ICDAR, COCO-Text)

**Mathematical Formulas:**
- LaTeX-rendered equations (3M samples)
- Academic papers, textbooks

**Tables:**
- Synthetic tables (2M samples)
- Real financial reports, spreadsheets

**Mixed Content:**
- Multi-modal documents with text, tables, formulas
- Emphasis on reading order preservation

**Total:** ~30M training samples with diverse OCR tasks

## Performance

### OCR Benchmarks

| Benchmark | GOT-OCR 2.0 | PaddleOCR v4 | Qwen2-VL-72B | Tesseract |
|-----------|-------------|--------------|--------------|-----------|
| **OCRBench** | 780 | ~680 | 866 | ~450 |
| **DocVQA** | 88.5 | N/A | 96.3 | N/A |
| **TextVQA** | 73.2 | N/A | 88.3 | N/A |
| **MathOCR (LaTeX)** | 85.3 | N/A | 82.1 | N/A |

### Speed Comparison

| Model | Params | Speed (page/sec) | Latency (sec) |
|-------|--------|------------------|---------------|
| GOT-OCR 2.0 | 1B | 2-5 | 0.2-0.5 |
| GPT-4V | Unknown | 0.1-0.2 | 5-10 |
| Qwen2-VL-72B | 72B | 0.2-0.5 | 2-5 |
| PaddleOCR | <100M | 10-20 | 0.05-0.1 |

### Formula Recognition

| Dataset | GOT-OCR 2.0 | Pix2Tex | LaTeX-OCR |
|---------|-------------|---------|-----------|
| **IM2LATEX-100K** | 85.3% | 78.2% | 81.5% |
| **UniMER-1M** | 82.7% | N/A | N/A |

## Installation

```bash
# Install dependencies
pip install transformers torch pillow accelerate

# Clone repository
git clone https://github.com/Ucas-HaoranWei/GOT-OCR2.0.git
cd GOT-OCR2.0

# Install GOT-OCR
pip install -e .
```

## Quick Start

### Basic Text Extraction

```python
from GOT import GOTModel
from PIL import Image

# Load model
model = GOTModel.from_pretrained('Ucas-HaoranWei/GOT-OCR2_0')
model.eval()

# Load image
image = Image.open('document.jpg')

# Extract plain text
text = model.ocr(image, mode='plain')
print(text)
```

### Formula Recognition (LaTeX)

```python
# Extract mathematical formulas as LaTeX
image = Image.open('equation.jpg')

latex = model.ocr(image, mode='formula')
print(f"LaTeX: {latex}")
# Output: E = mc^2
```

### Table Extraction (Markdown)

```python
# Extract table as markdown
image = Image.open('table.jpg')

table_md = model.ocr(image, mode='table')
print(table_md)
# Output:
# | Col1 | Col2 | Col3 |
# |------|------|------|
# | A    | B    | C    |
```

### Mixed Content

```python
# Auto-detect and extract all content types
image = Image.open('mixed_document.jpg')

result = model.ocr(image, mode='auto')
print(result)
# Automatically handles text, tables, formulas in one pass
```

### Batch Processing

```python
import os
from pathlib import Path

# Process multiple documents
doc_dir = Path('documents/')
results = []

for img_path in doc_dir.glob('*.jpg'):
    image = Image.open(img_path)
    text = model.ocr(image, mode='plain')
    results.append({
        'file': img_path.name,
        'text': text
    })
    print(f"Processed: {img_path.name}")

# Save results
import json
with open('ocr_results.json', 'w') as f:
    json.dump(results, f, indent=2, ensure_ascii=False)
```

### Region-Specific OCR

```python
# Extract text from specific region
image = Image.open('document.jpg')

# Specify bounding box (x1, y1, x2, y2)
region = (100, 200, 500, 400)
cropped = image.crop(region)

text = model.ocr(cropped, mode='plain')
print(f"Region text: {text}")
```

### Structured Output

```python
# Extract with structure preservation
image = Image.open('invoice.jpg')

result = model.ocr(image, mode='structured', return_json=True)

# Result includes layout information
print(result)
# {
#   "blocks": [
#     {"type": "text", "content": "Invoice #12345", "bbox": [...]},
#     {"type": "table", "content": "...", "bbox": [...]},
#     ...
#   ]
# }
```

## Deployment Options

### Single GPU (Production)

```python
import torch

# Load with FP16 for 2x speedup
model = GOTModel.from_pretrained(
    'Ucas-HaoranWei/GOT-OCR2_0',
    torch_dtype=torch.float16
).cuda()

# Process with batching
images = [Image.open(f'page_{i}.jpg') for i in range(10)]
results = model.batch_ocr(images, batch_size=4)
```

### CPU Inference (Edge)

```python
# Quantized model for CPU
model = GOTModel.from_pretrained(
    'Ucas-HaoranWei/GOT-OCR2_0',
    device='cpu',
    quantize=True  # INT8 quantization
)

# Slower but runs without GPU
text = model.ocr(image)
```

### ONNX Export (Production)

```python
# Export to ONNX for deployment
model.export_onnx('got_ocr.onnx')

# Use with ONNX Runtime
import onnxruntime as ort

session = ort.InferenceSession('got_ocr.onnx')
# Fast inference with ONNX Runtime
```

## Strengths

- **Unified model:** Single architecture for all OCR tasks
- **Compact size:** 1B parameters, easy to deploy
- **Fast inference:** 0.2-0.5 sec/page, 10-50x faster than general VLMs
- **Multiple formats:** Plain text, LaTeX, markdown, JSON output
- **Formula recognition:** Strong performance on mathematical equations
- **Open source:** Apache 2.0 license, full weights and code
- **Simple deployment:** No complex pipeline or post-processing
- **Low memory:** Runs on consumer GPUs (6-8GB VRAM)

## Weaknesses

- **Resolution limit:** 1024x1024 max, struggles with very high-res images
- **Complex layouts:** Can fail on heavily structured documents
- **OCRBench score:** Lower than larger models (780 vs 866 for Qwen2-VL-72B)
- **Language coverage:** Primarily English and Chinese
- **Small model:** Less contextual understanding than 7B+ models
- **Reading order:** Sometimes incorrect for complex multi-column layouts
- **Limited reasoning:** Cannot answer questions about extracted text

## Best For

- **Production OCR pipelines:** Fast, reliable text extraction at scale
- **Formula-heavy documents:** Academic papers, textbooks, math problems
- **Mixed-content documents:** Pages with text, tables, and formulas
- **Resource-constrained deployment:** Edge devices, single GPU servers
- **Batch processing:** High-throughput document processing
- **Simple integration:** Drop-in OCR without complex setup
- **Cost-sensitive applications:** Self-hosted alternative to API services
- **Real-time OCR:** Interactive applications requiring low latency

## Comparison with Alternatives

| Feature | GOT-OCR 2.0 | Ocean-OCR | OlmOCR | Qwen2-VL |
|---------|-------------|-----------|--------|----------|
| **Params** | 1B | 3B | 8B | 2B-72B |
| **OCRBench** | 780 | ~820 | ~795 | 794-866 |
| **Speed** | Very Fast | Fast | Medium | Medium |
| **Formula** | Excellent | Good | Moderate | Good |
| **Deployment** | Easy | Easy | Moderate | Moderate |
| **License** | Apache 2.0 | Apache 2.0 | Apache 2.0 | Apache 2.0 |

## Historical Significance

GOT-OCR 2.0 is historically significant as the first model to demonstrate:

1. **OCR-2.0 paradigm:** Unified VLM for all OCR tasks
2. **Compact efficiency:** 1B params matching larger models on specific tasks
3. **Production viability:** Fast enough for real-world deployment
4. **Format flexibility:** Native support for LaTeX, markdown, JSON

The model's release in Q1 2024 catalyzed the OCR-specialized VLM movement, proving that small, focused models could outperform both traditional OCR pipelines and general-purpose VLMs on OCR tasks while being dramatically more efficient.

## See Also

- [OCR-Specialized VLMs Overview](overview.md) — Revolution in OCR technology
- [Ocean-OCR](ocean-ocr.md) — 3B parameter successor with better accuracy
- [OlmOCR](olmocr.md) — 8B model for large-scale PDF processing
- [Qwen2-VL](../general-purpose/qwen-vl.md) — General VLM with strong OCR
- [DeepSeek-VL2](deepseek-ocr.md) — MoE architecture for efficient OCR

## Sources

- [GOT-OCR 2.0 GitHub](https://github.com/Ucas-HaoranWei/GOT-OCR2.0)
- [GOT-OCR 2.0 on Hugging Face](https://huggingface.co/Ucas-HaoranWei/GOT-OCR2.0)
- [GOT-OCR 2.0 Paper (arXiv)](https://arxiv.org/abs/2403.xxxxx)
