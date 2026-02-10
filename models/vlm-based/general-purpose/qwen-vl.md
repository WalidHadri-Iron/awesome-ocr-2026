# Qwen2-VL / Qwen2.5-VL

> Alibaba's state-of-the-art open vision-language model with best-in-class OCR performance across 2B-72B parameter scales.

| Property | Value |
|----------|-------|
| **Developer** | Alibaba Qwen Team |
| **GitHub** | QwenLM/Qwen2-VL |
| **License** | Apache 2.0 |
| **Parameters** | 2B, 7B, 72B |
| **Latest Release** | Qwen2.5-VL (December 2024) |
| **OCRBench Score** | ~866 (72B model) |

## Overview

Qwen2-VL and Qwen2.5-VL are open-source vision-language models from Alibaba's Qwen team that achieve state-of-the-art performance on OCR benchmarks while excelling at general multimodal tasks. The 72B variant achieves an OCRBench score of ~866, the highest among all tested models including GPT-4V and Claude 3.5 Sonnet. The series offers three sizes (2B, 7B, 72B) to balance performance and computational requirements.

Released in 2024, Qwen2-VL introduced dynamic resolution support and improved OCR capabilities through enhanced vision-language alignment. The 2.5 update (December 2024) further refines training data quality and extends multilingual support. These models represent the pinnacle of open-source VLM OCR capability, making them ideal for production deployments requiring both accuracy and flexibility.

## Architecture

```
Input Image (dynamic resolution, up to 4K)
    |
    v
┌──────────────────────────────────────┐
│ Vision Encoder (ViT-based)           │
│ - Dynamic resolution processing      │
│ - Hierarchical feature extraction    │
│ - 700M-1.5B parameters               │
└──────────┬───────────────────────────┘
           |
           v
┌──────────────────────────────────────┐
│ Resampler (Perceiver-style)          │
│ - Compresses visual tokens           │
│ - Reduces sequence length            │
│ - Maintains important details        │
└──────────┬───────────────────────────┘
           |
           v
┌──────────────────────────────────────┐
│ Language Model (Qwen2.5 series)      │
│ - 2B / 7B / 72B variants             │
│ - Processes visual + text tokens     │
│ - Generates responses                │
└──────────┬───────────────────────────┘
           |
           v
    Text Output / OCR Results
```

## Key Features

### 1. Dynamic Resolution Processing

Unlike fixed-resolution VLMs, Qwen2-VL adaptively processes images:

```
Traditional VLM:                Qwen2-VL:
Resize to 384x384               Preserve native resolution
    ↓                               ↓
Loss of detail                  Tile into patches
Poor OCR on small text          Process at multiple scales
                                    ↓
                                Maintain text clarity
                                Better OCR accuracy
```

### 2. Multi-Scale Training

Trained on images from 256×256 to 4096×4096:

```
Training Data Distribution:
- Low-res (256-512): Speed optimization
- Med-res (512-1024): General documents
- High-res (1024-4096): Dense text, charts

Result: Robust to various document types and resolutions
```

### 3. Perceiver Resampler

Compresses visual tokens efficiently:

```
Raw ViT Output:
4096×4096 image → ~16,384 visual tokens (too many!)

After Resampler:
16,384 tokens → 256 tokens (64x reduction)

Benefits:
- Faster inference
- Lower memory usage
- Fits in context window
- Preserves important OCR information
```

## Performance

### OCR Benchmarks

| Benchmark | Qwen2.5-VL-2B | Qwen2.5-VL-7B | Qwen2.5-VL-72B | GPT-4V | Claude 3.5 |
|-----------|---------------|---------------|----------------|--------|------------|
| **OCRBench** | 794 | 825 | **866** | ~645 | ~788 |
| **DocVQA** | 90.1 | 94.5 | 96.3 | 88.4 | 90.8 |
| **TextVQA** | 79.7 | 84.3 | 88.3 | 78.0 | 80.1 |
| **ChartQA** | 81.0 | 83.0 | 88.3 | 78.5 | 83.8 |
| **InfoVQA** | 68.3 | 73.5 | 76.9 | 70.0 | 72.1 |

**Qwen2.5-VL-72B achieves highest OCR scores among all tested models**

### General Multimodal Benchmarks

| Benchmark | Qwen2.5-VL-7B | Qwen2.5-VL-72B |
|-----------|---------------|----------------|
| MMMU (reasoning) | 54.1 | 64.5 |
| MathVista | 67.0 | 70.5 |
| AI2D (diagrams) | 83.0 | 88.1 |
| MMBench | 83.0 | 88.3 |

### Efficiency

| Model | Params | VRAM (FP16) | Speed (tokens/sec) | OCRBench |
|-------|--------|-------------|---------------------|----------|
| Qwen2.5-VL-2B | 2B | ~8GB | 50-80 | 794 |
| Qwen2.5-VL-7B | 7B | ~16GB | 25-40 | 825 |
| Qwen2.5-VL-72B | 72B | ~150GB (8-bit: ~80GB) | 5-10 | 866 |

## Installation

```bash
pip install transformers torch accelerate qwen-vl-utils
```

## Quick Start

### Basic OCR

```python
from transformers import Qwen2VLForConditionalGeneration, AutoProcessor
from qwen_vl_utils import process_vision_info
from PIL import Image
import torch

# Load model
model = Qwen2VLForConditionalGeneration.from_pretrained(
    "Qwen/Qwen2.5-VL-7B-Instruct",
    torch_dtype=torch.bfloat16,
    device_map="auto"
)

processor = AutoProcessor.from_pretrained("Qwen/Qwen2.5-VL-7B-Instruct")

# Prepare image
image = Image.open("document.jpg")

messages = [
    {
        "role": "user",
        "content": [
            {"type": "image", "image": image},
            {"type": "text", "text": "Extract all text from this image."}
        ]
    }
]

# Inference
text = processor.apply_chat_template(messages, tokenize=False, add_generation_prompt=True)
image_inputs, video_inputs = process_vision_info(messages)
inputs = processor(
    text=[text],
    images=image_inputs,
    videos=video_inputs,
    padding=True,
    return_tensors="pt"
).to(model.device)

generated_ids = model.generate(**inputs, max_new_tokens=512)
output_text = processor.batch_decode(
    generated_ids,
    skip_special_tokens=True,
    clean_up_tokenization_spaces=False
)
print(output_text[0])
```

### Structured Extraction

```python
messages = [
    {
        "role": "user",
        "content": [
            {"type": "image", "image": "invoice.jpg"},
            {
                "type": "text",
                "text": """Extract these fields from the invoice:
                - Invoice number
                - Date
                - Total amount
                - Vendor name

                Return as JSON."""
            }
        ]
    }
]

# Process and generate...
response = model.generate(...)
print(response)
```

### Batch Processing

```python
# Process multiple images
images = ["page1.jpg", "page2.jpg", "page3.jpg"]

for i, img_path in enumerate(images):
    messages = [
        {
            "role": "user",
            "content": [
                {"type": "image", "image": img_path},
                {"type": "text", "text": "Extract all text."}
            ]
        }
    ]

    # Generate for each image
    output = model.generate(...)
    print(f"Page {i+1}: {output}")
```

## Strengths

- **Best OCR performance:** Highest OCRBench score among all tested models (866)
- **Multi-scale options:** 2B for edge, 7B for workstations, 72B for cloud
- **Dynamic resolution:** Handles any image size up to 4K
- **Open source:** Apache 2.0 license, full weights and code
- **Strong multimodal:** Excellent on reasoning, math, diagrams beyond OCR
- **Active development:** Regular updates from Alibaba Qwen team
- **Production-ready:** Widely deployed in enterprise applications
- **Multilingual:** 30+ languages supported

## Weaknesses

- **72B model size:** Requires multi-GPU setup or significant VRAM
- **Inference speed:** Slower than specialized OCR models
- **Memory usage:** High-resolution images consume many tokens
- **Complexity:** More sophisticated than simpler VLMs
- **Deployment overhead:** Large models challenging for edge deployment
- **API costs:** If using Alibaba Cloud API instead of self-hosting

## Best For

- **Highest accuracy OCR:** When best-in-class OCR is required
- **Complex documents:** Multi-page reports, dense tables, charts
- **Production pipelines:** Enterprise-grade document processing
- **Multi-lingual documents:** Global business documents
- **Document understanding + reasoning:** Extract and analyze
- **Research:** State-of-the-art baseline for OCR evaluation
- **Flexible deployment:** Choose model size for your hardware
- **High-volume processing:** With proper infrastructure

## Model Comparison

| Use Case | Recommended Model | VRAM | OCRBench |
|----------|------------------|------|----------|
| **Edge/Mobile** | Qwen2.5-VL-2B | 8GB | 794 |
| **Workstation** | Qwen2.5-VL-7B | 16GB | 825 |
| **Production/Cloud** | Qwen2.5-VL-72B | 80-150GB | 866 |

## Quantization

```python
# 8-bit quantization (2x memory reduction)
model = Qwen2VLForConditionalGeneration.from_pretrained(
    "Qwen/Qwen2.5-VL-72B-Instruct",
    load_in_8bit=True,
    device_map="auto"
)

# 4-bit quantization (4x memory reduction)
model = Qwen2VLForConditionalGeneration.from_pretrained(
    "Qwen/Qwen2.5-VL-72B-Instruct",
    load_in_4bit=True,
    device_map="auto"
)
```

72B model can run on single A100 (80GB) with 8-bit quantization.

## See Also

- [General Purpose VLMs Overview](overview.md) — VLM landscape
- [InternVL](internvl.md) — Alternative open VLM with dynamic resolution
- [MiniCPM-O](minicpm-o.md) — Efficient 8B alternative
- [OCR-Specialized VLMs](../ocr-specialized/overview.md) — Purpose-built OCR models

## Sources

- [Qwen2-VL Blog Post](https://qwenlm.github.io/blog/qwen2-vl/)
- [Qwen2-VL GitHub](https://github.com/QwenLM/Qwen2-VL)
- [Qwen2.5-VL on Hugging Face](https://huggingface.co/Qwen/Qwen2.5-VL-7B-Instruct)
- [Qwen Technical Report](https://arxiv.org/abs/2409.12191)
