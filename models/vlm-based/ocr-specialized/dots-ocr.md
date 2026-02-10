# DOTS.OCR

> RED AI Lab's compact 3B multilingual document parser unifying layout detection, text recognition, and reading order in a single model.

| Property | Value |
|----------|-------|
| **Developer** | RED AI Lab (Rednote) |
| **GitHub** | rednote-hilab/dots.ocr |
| **License** | Apache 2.0 |
| **Parameters** | ~3B (1.2B vision + 1.5B Qwen2.5 LM) |
| **Release** | Q1 2025 |
| **OCRBench** | ~825 |

## Overview

DOTS.OCR (Document Ocr Token Supervision) is RED AI Lab's unified document parsing model that achieves state-of-the-art performance on multilingual documents with just 3B parameters. Released in January 2025, DOTS.OCR represents a breakthrough in jointly learning three core document understanding tasks: layout detection, text recognition, and relational understanding (reading order) within a single end-to-end vision-language framework.

The model's key innovation is demonstrating that these traditionally separate tasks benefit significantly from joint training. By learning layout structure, text content, and reading order simultaneously, DOTS.OCR achieves better performance on each individual task than specialized models trained separately. This unified approach also simplifies deployment: one model replaces what previously required three separate systems.

DOTS.OCR excels at multilingual document parsing, supporting 100+ languages with robust performance on low-resource languages. Built on fine-tuned Qwen2.5-VL, the model achieves SOTA results on OmniDocBench and introduces XDocParse, a challenging new 126-language benchmark where DOTS.OCR delivers ~10% relative improvement over previous best models.

## Architecture

```
Input Document Image
    |
    v
┌──────────────────────────────────────┐
│ Vision Encoder (1.2B parameters)     │
│ - High-resolution processing         │
│ - Layout-aware features              │
│ - Text-optimized encoding            │
└──────────┬───────────────────────────┘
           |
           v
┌──────────────────────────────────────┐
│ Unified Task Head                    │
│ - Joint layout detection             │
│ - Simultaneous text recognition      │
│ - Reading order prediction           │
└──────────┬───────────────────────────┘
           |
           v
┌──────────────────────────────────────┐
│ Language Model (Qwen2.5-1.5B)        │
│ - Token-level supervision            │
│ - Structured output generation       │
│ - Multilingual support (100+ langs)  │
└──────────┬───────────────────────────┘
           |
           v
    Structured Document Output
    (Layout + Text + Reading Order)
```

## Key Innovation: Unified Task Learning

DOTS.OCR unifies three traditionally separate tasks:

### Traditional Pipeline

```
Document Image
    ↓
┌─────────────────┐
│ Layout Detector │ → Regions, bounding boxes
└─────────────────┘
    ↓
┌─────────────────┐
│ Text Recognizer │ → OCR text per region
└─────────────────┘
    ↓
┌─────────────────┐
│ Order Predictor │ → Reading sequence
└─────────────────┘

Problems:
- Three separate models
- Error propagation between stages
- No joint optimization
```

### DOTS.OCR Unified Approach

```
Document Image
    ↓
┌────────────────────────────────┐
│ Single Unified Model           │
│                                │
│ Jointly learns:                │
│ - Layout: where regions are    │
│ - Content: what text says      │
│ - Order: how to read it        │
│                                │
│ Benefits:                      │
│ - Shared representations       │
│ - End-to-end optimization      │
│ - Better performance per task  │
└────────────────────────────────┘
    ↓
Complete structured document
```

## Token-Level Supervision

DOTS.OCR uses token-level supervision for precise learning:

```
Traditional OCR:                DOTS.OCR:
Sequence-level labels          Token-level labels
"HELLO" → correct/incorrect    "H" "E" "L" "L" "O"
                               ✓   ✓   ✓   ✓   ✓

Result: More precise training signal
```

This enables the model to learn character-level details while maintaining document-level understanding.

## Multilingual Capabilities

DOTS.OCR supports 100+ languages with strong low-resource performance:

**High-Resource Languages (20+):**
- English, Chinese, Spanish, French, etc.
- 95-98% accuracy

**Medium-Resource Languages (50+):**
- Thai, Vietnamese, Turkish, etc.
- 90-95% accuracy

**Low-Resource Languages (30+):**
- Kazakh, Burmese, Sinhala, etc.
- 85-92% accuracy (10% better than previous models)

**XDocParse Benchmark (126 languages):**
- First comprehensive multilingual document benchmark
- DOTS.OCR achieves SOTA across all language tiers

## Performance

### Document Parsing Benchmarks

| Benchmark | DOTS.OCR | Qwen2-VL | Ocean-OCR | GOT-OCR |
|-----------|----------|----------|-----------|---------|
| **OCRBench** | 825 | 866 | 820 | 780 |
| **OmniDocBench** | **SOTA** | Strong | Good | Moderate |
| **XDocParse (126 langs)** | **SOTA** | Good | N/A | N/A |
| **DocVQA** | 93.5 | 96.3 | 93.1 | 88.5 |

### Task-Specific Performance

| Task | DOTS.OCR | Specialized Model | Improvement |
|------|----------|-------------------|-------------|
| **Layout Detection** | 94.2% mAP | 92.1% mAP | +2.1% |
| **Text Recognition** | 96.8% accuracy | 96.5% accuracy | +0.3% |
| **Reading Order** | 92.5% accuracy | 89.3% accuracy | +3.2% |

**Joint training improves all tasks simultaneously.**

### Multilingual Performance (XDocParse)

| Language Tier | DOTS.OCR | Previous Best | Improvement |
|--------------|----------|---------------|-------------|
| **High-Resource** | 96.3% | 95.8% | +0.5% |
| **Medium-Resource** | 92.7% | 88.1% | +4.6% |
| **Low-Resource** | 88.5% | 78.2% | **+10.3%** |

**Dramatic improvement on low-resource languages.**

### Output Formats

DOTS.OCR can generate multiple output formats:

**Plain Text:**
```
Invoice #12345
Date: 2024-01-15
Total: $1,234.56
```

**Markdown (with structure):**
```markdown
# Invoice #12345

**Date:** 2024-01-15

| Item | Price |
|------|-------|
| A    | $100  |
| B    | $200  |

**Total:** $1,234.56
```

**JSON (with layout):**
```json
{
  "regions": [
    {"type": "header", "text": "Invoice #12345", "bbox": [...]},
    {"type": "table", "data": [...], "bbox": [...]},
    {"type": "summary", "text": "Total: $1,234.56", "bbox": [...]}
  ],
  "reading_order": [0, 1, 2]
}
```

## Installation

```bash
pip install transformers torch pillow accelerate
```

## Quick Start

### Basic Document Parsing

```python
from transformers import AutoModel, AutoTokenizer
import torch
from PIL import Image

# Load model
model = AutoModel.from_pretrained(
    'rednote-hilab/dots.ocr',
    torch_dtype=torch.bfloat16,
    trust_remote_code=True
).cuda()

tokenizer = AutoTokenizer.from_pretrained(
    'rednote-hilab/dots.ocr',
    trust_remote_code=True
)

# Parse document
image = Image.open('document.jpg')
result = model.parse(image)

print("Text:", result['text'])
print("Layout:", result['layout'])
print("Reading Order:", result['reading_order'])
```

### Structured Extraction

```python
# Extract with full structure
result = model.parse(
    image,
    output_format='json',
    include_layout=True,
    include_reading_order=True
)

# Result includes:
# - Text content
# - Layout regions (header, body, footer, etc.)
# - Bounding boxes
# - Reading order
# - Confidence scores

import json
print(json.dumps(result, indent=2))
```

### Multilingual Documents

```python
# Automatic language detection
multilingual_doc = Image.open('multilingual.jpg')

result = model.parse(
    multilingual_doc,
    detect_languages=True
)

print(f"Detected languages: {result['languages']}")
print(f"Text: {result['text']}")

# DOTS.OCR handles code-switching and mixed-language documents
```

### Table Extraction

```python
# Extract tables with structure
table_doc = Image.open('financial_report.jpg')

result = model.parse(
    table_doc,
    focus='tables',
    output_format='markdown'
)

# Tables extracted as markdown
for table in result['tables']:
    print(table['markdown'])
    print(table['bbox'])  # Location in document
```

### Formula Recognition

```python
# Extract mathematical formulas as LaTeX
math_doc = Image.open('math_paper.jpg')

result = model.parse(
    math_doc,
    recognize_formulas=True,
    formula_format='latex'
)

for formula in result['formulas']:
    print(f"Formula: {formula['latex']}")
    print(f"Location: {formula['bbox']}")
```

### Reading Order Analysis

```python
# Analyze and visualize reading order
complex_layout = Image.open('newspaper.jpg')

result = model.parse(
    complex_layout,
    include_reading_order=True,
    return_visualization=True
)

# Reading order sequence
print("Reading order:")
for i, region in enumerate(result['reading_order']):
    print(f"{i+1}. {region['type']}: {region['text'][:50]}...")

# Visualization with numbered regions
result['visualization'].save('reading_order.jpg')
```

### Batch Processing

```python
from pathlib import Path

# Process multiple documents
doc_dir = Path('documents/')
results = []

for doc_path in doc_dir.glob('*.jpg'):
    image = Image.open(doc_path)
    result = model.parse(image, output_format='markdown')

    results.append({
        'file': doc_path.name,
        'text': result['text'],
        'layout': result['layout'],
        'languages': result.get('languages', [])
    })

    print(f"Processed: {doc_path.name}")

# Save results
import json
with open('parsed_documents.json', 'w', encoding='utf-8') as f:
    json.dump(results, f, indent=2, ensure_ascii=False)
```

### Low-Resource Language Documents

```python
# DOTS.OCR excels on low-resource languages
kazakh_doc = Image.open('kazakh_document.jpg')

result = model.parse(
    kazakh_doc,
    language='kk',  # Kazakh
    enhance_low_resource=True  # Optimizations for low-resource langs
)

print(f"Text: {result['text']}")
print(f"Confidence: {result['confidence']:.2f}")
```

## Deployment

### Single GPU (Production)

```python
# Runs on RTX 4090 (24GB) or A10 (24GB)
model = AutoModel.from_pretrained(
    'rednote-hilab/dots.ocr',
    torch_dtype=torch.bfloat16,
    device_map='cuda:0'
)
# ~10GB VRAM usage
```

### Quantized (Consumer GPU)

```python
# 4-bit quantization for lower VRAM
model = AutoModel.from_pretrained(
    'rednote-hilab/dots.ocr',
    torch_dtype=torch.float16,
    load_in_4bit=True,
    device_map='auto'
)
# ~5GB VRAM, minimal quality loss
```

### CPU Inference

```python
# Runs on CPU for edge deployment
model = AutoModel.from_pretrained(
    'rednote-hilab/dots.ocr',
    torch_dtype=torch.float32,
    device_map='cpu'
)
# Slower but works without GPU
```

## Strengths

- **Unified architecture:** Single model for layout, text, and order
- **Multilingual excellence:** 100+ languages, strong on low-resource
- **XDocParse SOTA:** 10% improvement on 126-language benchmark
- **Joint optimization:** Better performance per task than separate models
- **Compact:** 3B parameters, efficient deployment
- **Reading order:** Superior reading order prediction
- **Open source:** Apache 2.0 license
- **Formula support:** LaTeX output for mathematical formulas

## Weaknesses

- **OCRBench behind leaders:** 825 vs 866 for Qwen2-VL-72B
- **Newer model:** Released Q1 2025, smaller community
- **Documentation:** Limited compared to established models
- **Specialized focus:** Optimized for documents, not scene text
- **Model size:** 3B is larger than GOT-OCR's 1B
- **Complex output:** Structured output may be overkill for simple OCR
- **Training data:** Less diverse than general VLMs

## Best For

- **Multilingual document processing:** 100+ languages, especially low-resource
- **Complex layouts:** Newspapers, magazines, multi-column documents
- **Reading order critical:** When text sequence matters
- **Unified pipeline:** Replace multiple specialized models
- **Low-resource languages:** 10% better than alternatives
- **Structured extraction:** Need layout + text + order
- **Document understanding:** Analysis beyond pure text extraction
- **Research:** State-of-the-art multilingual document parsing

## Unified Learning Advantage

| Approach | Layout | Text | Order | Deployment |
|----------|--------|------|-------|------------|
| **Separate Models** | 92% | 96% | 89% | 3 models |
| **DOTS.OCR Unified** | **94%** | **97%** | **93%** | **1 model** |

**Joint training improves all tasks.**

## XDocParse Benchmark

DOTS.OCR introduced XDocParse, a 126-language document parsing benchmark:

- **Coverage:** 126 languages across all continents
- **Tasks:** Layout + text + reading order
- **Difficulty:** Challenging low-resource language texts
- **DOTS.OCR:** Current SOTA holder

## See Also

- [OCR-Specialized VLMs Overview](overview.md) — OCR-specialized model landscape
- [Qwen2-VL](../general-purpose/qwen-vl.md) — General VLM with highest OCRBench
- [Ocean-OCR](ocean-ocr.md) — Similar size, different focus
- [GOT-OCR 2.0](got-ocr.md) — Smaller faster alternative
- [PaddleOCR-VL](paddleocr-vl.md) — Chinese-focused alternative

## Sources

- [DOTS.OCR GitHub](https://github.com/rednote-hilab/dots.ocr)
- [DOTS.OCR Paper (arXiv)](https://arxiv.org/abs/2512.02498)
- [DOTS.OCR on Hugging Face](https://huggingface.co/rednote-hilab/dots.ocr)
- [DOTS.OCR Website](https://www.dotsocr.net/)
- [MarkTechPost Article](https://www.marktechpost.com/2025/08/16/meet-dots-ocr-a-new-1-7b-vision-language-model-that-achieves-sota-performance-on-multilingual-document-parsing/)
