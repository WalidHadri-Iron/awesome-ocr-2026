# InternVL

> Versatile open-source vision-language model with dynamic resolution and strong OCR capabilities across 1B-78B parameter scales.

| Property | Value |
|----------|-------|
| **Developer** | Shanghai AI Lab & Tsinghua University |
| **GitHub** | OpenGVLab/InternVL |
| **License** | MIT + Apache 2.0 (language model component) |
| **Parameters** | 1B, 2B, 4B, 8B, 26B, 38B, 78B |
| **Latest Release** | InternVL 2.5 (December 2024) |
| **OCRBench Score** | ~828 (26B model) |

## Overview

InternVL is a family of open-source multimodal large language models developed by Shanghai AI Lab and Tsinghua University. The series spans from efficient 1B models suitable for edge devices to powerful 78B models rivaling GPT-4V. InternVL pioneered dynamic resolution processing for VLMs, enabling it to handle images of any size by dividing them into 448×448 tiles, which significantly improves OCR and fine-grained visual understanding.

The InternVL series has evolved through multiple versions: InternVL 1.0 (April 2024) introduced the core architecture, InternVL 1.5 (June 2024) added dynamic resolution support, InternVL 2.0 (July 2024) improved training efficiency, and InternVL 2.5 (December 2024) refined data quality and extended multilingual support. Each iteration has strengthened OCR capabilities while maintaining excellent performance on general multimodal benchmarks.

What distinguishes InternVL from other VLMs is its architectural flexibility and scale diversity. The 1B model runs on mobile devices with 4GB RAM, the 8B model fits comfortably on consumer GPUs, the 26B model offers state-of-the-art accuracy, and the 78B variant competes with proprietary frontier models. This range makes InternVL suitable for deployment scenarios from edge computing to cloud-scale processing.

## Architecture

```
Input Image (any resolution, up to 4K)
    |
    v
┌────────────────────────────────────────┐
│ Dynamic Tile Splitter                  │
│ - Divides image into 448x448 tiles     │
│ - Preserves aspect ratio               │
│ - Handles 256x256 to 4096x4096        │
└──────────┬─────────────────────────────┘
           |
           v
┌────────────────────────────────────────┐
│ Vision Encoder (InternViT-6B)          │
│ - Pre-trained on 6B image-text pairs   │
│ - Processes each tile independently    │
│ - Extracts dense visual features       │
│ - 6B parameters (shared across tiles)  │
└──────────┬─────────────────────────────┘
           |
           v
┌────────────────────────────────────────┐
│ Pixel Shuffle + Projector              │
│ - Reduces token count per tile         │
│ - MLP maps vision to language space    │
│ - Maintains spatial relationships      │
└──────────┬─────────────────────────────┘
           |
           v
┌────────────────────────────────────────┐
│ Language Model (InternLM2.5)           │
│ - Processes visual + text tokens       │
│ - 1B / 8B / 20B / 72B variants         │
│ - Generates text responses             │
└──────────┬─────────────────────────────┘
           |
           v
    OCR Output / Response
```

## Dynamic Resolution Processing

InternVL's key innovation is handling images of any resolution without resizing:

```
Traditional VLM:                    InternVL:
┌──────────────────┐               ┌───┬───┬───┬───┐
│                  │               │ 1 │ 2 │ 3 │ 4 │ 448x448 tiles
│  Resize to       │               ├───┼───┼───┼───┤
│  384x384         │               │ 5 │ 6 │ 7 │ 8 │
│                  │               ├───┼───┼───┼───┤
│  Loss of detail  │               │ 9 │10 │11 │12 │
└──────────────────┘               └───┴───┴───┴───┘

Result: Poor OCR                   Result: Each tile at
on small text                      native resolution
```

**Resolution Adaptation Examples:**

```
Low-res (800x600):
- 2x2 tiles = 4 tiles total
- Fast inference

Medium-res (1920x1080):
- 5x3 tiles = 15 tiles total
- Standard documents

High-res (4096x4096):
- 10x10 tiles = 100 tiles total
- Dense text, charts, diagrams
```

## Model Variants

### InternVL 1.0 (April 2024)

- First release with InternViT-6B encoder
- Fixed 448x448 resolution
- Strong general VLM performance

### InternVL 1.5 (June 2024)

- Added dynamic resolution support
- Improved OCR capabilities significantly
- Tile-based processing introduced

### InternVL 2.0 (July 2024)

- Enhanced training efficiency
- Better multilingual support
- Reduced inference latency

### InternVL 2.5 (December 2024)

- Refined data quality (1B high-quality samples)
- Extended to 100+ languages
- Improved instruction following
- Current state-of-the-art in series

## Performance

### OCR Benchmarks

| Benchmark | InternVL 2.5-2B | InternVL 2.5-8B | InternVL 2.5-26B | Qwen2-VL-72B | GPT-4V |
|-----------|-----------------|-----------------|------------------|--------------|--------|
| **OCRBench** | 756 | 786 | **828** | 866 | ~645 |
| **DocVQA** | 88.2 | 92.3 | 94.1 | 96.3 | 88.4 |
| **TextVQA** | 74.3 | 76.5 | 80.1 | 88.3 | 78.0 |
| **ChartQA** | 79.8 | 83.2 | 86.7 | 88.3 | 78.5 |
| **InfoVQA** | 65.2 | 70.1 | 74.3 | 76.9 | 70.0 |

### General Multimodal Benchmarks

| Benchmark | InternVL 2.5-8B | InternVL 2.5-26B | Description |
|-----------|-----------------|------------------|-------------|
| **MMMU** | 51.2 | 58.3 | College-level reasoning |
| **MathVista** | 65.1 | 69.8 | Mathematical reasoning |
| **AI2D** | 81.7 | 86.5 | Diagram understanding |
| **MMBench** | 81.2 | 86.1 | General multimodal QA |
| **MME** | 2210 | 2347 | Perception + cognition |

### Efficiency Metrics

| Model | Params | VRAM (FP16) | VRAM (INT8) | Speed (tok/s) | Best For |
|-------|--------|-------------|-------------|---------------|----------|
| InternVL 2.5-1B | 1B | 4GB | 2GB | 60-100 | Mobile/Edge |
| InternVL 2.5-2B | 2B | 6GB | 3GB | 50-80 | Embedded |
| InternVL 2.5-4B | 4B | 10GB | 5GB | 40-60 | Consumer GPU |
| InternVL 2.5-8B | 8B | 18GB | 10GB | 25-40 | Workstation |
| InternVL 2.5-26B | 26B | 54GB | 28GB | 10-20 | Server |
| InternVL 2.5-78B | 78B | 160GB | 85GB | 5-10 | Cloud/Multi-GPU |

## Installation

### Basic Installation

```bash
pip install transformers torch accelerate pillow
```

### With Optimization

```bash
pip install transformers torch accelerate pillow
pip install flash-attn --no-build-isolation  # Optional: 2x faster
pip install bitsandbytes  # Optional: quantization
```

### Using lmdeploy (Production)

```bash
pip install lmdeploy
```

## Quick Start

### Basic OCR

```python
from transformers import AutoModel, AutoTokenizer
import torch
from PIL import Image

# Load model
model = AutoModel.from_pretrained(
    'OpenGVLab/InternVL2_5-8B',
    torch_dtype=torch.bfloat16,
    trust_remote_code=True,
    device_map='auto'
)

tokenizer = AutoTokenizer.from_pretrained(
    'OpenGVLab/InternVL2_5-8B',
    trust_remote_code=True
)

# Load image
image = Image.open('document.jpg')

# Simple OCR
prompt = "Extract all text from this image."
response = model.chat(tokenizer, image, prompt)
print(response)
```

### Structured Extraction

```python
# Extract specific fields from invoice
image = Image.open('invoice.jpg')

prompt = """Extract the following from this invoice:
- Invoice number
- Date
- Total amount
- Vendor name
Return as JSON."""

response = model.chat(tokenizer, image, prompt)
print(response)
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
    text = model.chat(tokenizer, image, "Extract all text.")
    results.append({
        'file': img_path.name,
        'text': text
    })
    print(f"Processed: {img_path.name}")

# Save results
import json
with open('ocr_results.json', 'w') as f:
    json.dump(results, f, indent=2)
```

### Multi-Turn Conversation

```python
# Interactive document Q&A
image = Image.open('report.jpg')

# First turn: extract
messages = [
    {'role': 'user', 'content': 'What is the main topic of this document?'}
]
response1 = model.chat(tokenizer, image, messages)
print(f"Topic: {response1}")

# Second turn: specific question
messages.append({'role': 'assistant', 'content': response1})
messages.append({'role': 'user', 'content': 'What are the key findings?'})
response2 = model.chat(tokenizer, image, messages)
print(f"Findings: {response2}")
```

### Using lmdeploy for Production

```python
from lmdeploy import pipeline
from lmdeploy.vl import load_image

# More efficient for production deployment
pipe = pipeline('OpenGVLab/InternVL2_5-8B')

image = load_image('document.jpg')
response = pipe(('Extract all text', image))
print(response.text)
```

### Quantized Models

```python
# 8-bit quantization (2x memory reduction)
model = AutoModel.from_pretrained(
    'OpenGVLab/InternVL2_5-26B',
    torch_dtype=torch.float16,
    load_in_8bit=True,
    device_map='auto',
    trust_remote_code=True
)

# 4-bit quantization (4x memory reduction)
model = AutoModel.from_pretrained(
    'OpenGVLab/InternVL2_5-26B',
    torch_dtype=torch.float16,
    load_in_4bit=True,
    device_map='auto',
    trust_remote_code=True
)
```

## Deployment Options

### Edge Deployment (1B-2B)

```python
# Optimized for mobile/edge
model = AutoModel.from_pretrained(
    'OpenGVLab/InternVL2_5-1B',
    torch_dtype=torch.float16,
    load_in_4bit=True,
    device_map='cpu'  # or 'cuda' for edge GPU
)
```

### Workstation (8B)

```python
# Single consumer GPU (RTX 4090, etc.)
model = AutoModel.from_pretrained(
    'OpenGVLab/InternVL2_5-8B',
    torch_dtype=torch.bfloat16,
    device_map='cuda:0'
)
```

### Server/Cloud (26B-78B)

```python
# Multi-GPU or large VRAM
model = AutoModel.from_pretrained(
    'OpenGVLab/InternVL2_5-26B',
    torch_dtype=torch.bfloat16,
    device_map='auto'  # Automatically splits across GPUs
)
```

## Strengths

- **Dynamic resolution:** Handles any image size from 256x256 to 4K without quality loss
- **Scale flexibility:** 1B to 78B models for different deployment constraints
- **Strong OCR:** Top-tier OCRBench scores (828) among open-source models
- **Multilingual:** Native support for 100+ languages
- **Open ecosystem:** MIT/Apache 2.0 license, full weights and code
- **Active development:** Regular updates from Shanghai AI Lab
- **Production-ready:** Deployed by enterprises worldwide
- **Efficient inference:** Optimized with Flash Attention and lmdeploy

## Weaknesses

- **Tile overhead:** Dynamic resolution adds latency for high-res images
- **Memory scaling:** High-resolution images can consume 100+ tiles
- **InternLM dependency:** Less common backbone than LLaMA/Qwen
- **Large models:** 26B+ variants require multi-GPU or significant VRAM
- **Slower than specialized OCR:** 1-10x slower than PaddleOCR/GOT-OCR
- **Complex setup:** Dynamic resolution adds implementation complexity

## Best For

- **Multi-resolution documents:** When input resolution varies widely
- **High-accuracy OCR:** When best-in-class OCR is required
- **Multilingual processing:** Documents in 30+ languages
- **Flexible deployment:** Choose model size based on hardware
- **Production pipelines:** Enterprise document understanding
- **Research:** State-of-the-art open baseline
- **Document Q&A:** Extract text and answer questions
- **Complex layouts:** Forms, receipts, contracts with mixed content

## Comparison with Alternatives

| Feature | InternVL 2.5 | Qwen2-VL | MiniCPM-O | GOT-OCR |
|---------|--------------|----------|-----------|---------|
| **OCRBench** | 828 (26B) | 866 (72B) | 852 (8B) | ~780 (1B) |
| **Model Sizes** | 1B-78B | 2B-72B | 8B only | 1B only |
| **License** | MIT/Apache | Apache 2.0 | Apache 2.0 | Apache 2.0 |
| **Resolution** | Dynamic tiles | Dynamic | Fixed 1024 | Fixed 1024 |
| **Speed** | Medium | Medium | Fast | Very Fast |
| **Deployment** | Flexible | Flexible | Moderate | Easy |

## See Also

- [General Purpose VLMs Overview](overview.md) — VLM landscape and comparisons
- [Qwen2-VL](qwen-vl.md) — Alternative open VLM with highest OCR scores
- [MiniCPM-O](minicpm-o.md) — Efficient 8B alternative
- [OCR-Specialized VLMs](../ocr-specialized/overview.md) — Purpose-built OCR models
- [GOT-OCR 2.0](../ocr-specialized/got-ocr.md) — Fast specialized OCR VLM

## Sources

- [InternVL 2.5 Blog](https://internvl.github.io/blog/2024-12-05-InternVL-2.5/)
- [InternVL GitHub](https://github.com/OpenGVLab/InternVL)
- [InternVL 2.5 Models on Hugging Face](https://huggingface.co/OpenGVLab)
- [InternVL Technical Report](https://arxiv.org/abs/2404.16821)
