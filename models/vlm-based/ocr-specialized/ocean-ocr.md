# Ocean-OCR

> ByteDance's efficient 3B OCR model with native resolution support and competitive performance against 7B-70B models.

| Property | Value |
|----------|-------|
| **Developer** | ByteDance |
| **GitHub** | bytedance/ocean-ocr |
| **License** | Apache 2.0 |
| **Parameters** | ~3B |
| **Release** | Q3 2024 |
| **OCRBench Score** | ~820 |

## Overview

Ocean-OCR is ByteDance's contribution to the OCR-specialized VLM revolution: a compact 3B-parameter model that achieves performance competitive with much larger models (7B-70B) through document-focused curriculum training and architectural optimizations. Released in Q3 2024, Ocean-OCR targets the sweet spot between efficiency and accuracy, offering near-state-of-the-art OCR quality at a fraction of the computational cost of frontier models.

The model's key insight is that OCR doesn't require the massive parameter counts of general VLMs. Through careful data curation, curriculum learning (progressing from simple to complex documents), and high-resolution support, Ocean-OCR achieves ~820 OCRBench score with only 3B parameters. This makes it ideal for production deployments where GPU resources are constrained but accuracy requirements are high.

Ocean-OCR emphasizes practical deployment considerations: the model fits on consumer GPUs (RTX 4090, A10), processes 1000-2000 pages per hour, and maintains consistent quality across diverse document types (printed, handwritten, scene text, mixed layouts). ByteDance designed it for their own large-scale document processing needs, then open-sourced it for the community.

## Architecture

```
Input Image (up to 2048x2048 native resolution)
    |
    v
┌──────────────────────────────────────┐
│ High-Resolution Vision Encoder       │
│ - ViT-H/14 architecture              │
│ - Native resolution processing       │
│ - Multi-scale feature extraction     │
│ - ~1.2B parameters                   │
└──────────┬───────────────────────────┘
           |
           v
┌──────────────────────────────────────┐
│ Adaptive Resampler                   │
│ - Dynamic token compression          │
│ - Preserves text-critical features   │
│ - Reduces computational cost         │
└──────────┬───────────────────────────┘
           |
           v
┌──────────────────────────────────────┐
│ Language Model (Qwen2-1.5B)          │
│ - OCR-tuned decoder                  │
│ - Structure-aware generation         │
│ - ~1.8B parameters                   │
└──────────┬───────────────────────────┘
           |
           v
    Structured OCR Output
```

## Key Innovation: Document-Focused Curriculum Training

Ocean-OCR employs a three-stage curriculum that progressively increases task difficulty:

### Stage 1: Basic Text Recognition

```
Simple text images:
- Synthetic text (10M samples)
- Clean scanned documents
- Horizontal text only
- High contrast

Goal: Learn character recognition
```

### Stage 2: Complex Layouts

```
Structured documents:
- Multi-column layouts (5M samples)
- Tables and forms
- Mixed text orientations
- Variable quality scans

Goal: Learn layout understanding
```

### Stage 3: Real-World Documents

```
Challenging documents:
- Handwriting mixed with print (3M samples)
- Low-quality scans
- Complex backgrounds
- Real-world noise

Goal: Robust real-world performance
```

This curriculum approach allows the smaller 3B model to achieve performance comparable to larger models trained on randomly sampled data.

## Native Resolution Processing

Unlike tile-based approaches, Ocean-OCR processes images at native resolution up to 2048x2048:

```
Tile-Based (e.g., InternVL):
┌───┬───┬───┬───┐
│ 1 │ 2 │ 3 │ 4 │  Multiple forward passes
├───┼───┼───┼───┤
│ 5 │ 6 │ 7 │ 8 │  Tile boundary artifacts
└───┴───┴───┴───┘

Native Resolution (Ocean-OCR):
┌─────────────────┐
│                 │  Single forward pass
│  Full image     │  No boundary issues
│                 │  Faster inference
└─────────────────┘
```

**Advantages:**

- No tile boundary artifacts
- Single forward pass (faster)
- Better reading order preservation
- Simpler implementation

## Performance

### OCR Benchmarks

| Benchmark | Ocean-OCR-3B | GOT-OCR-1B | OlmOCR-8B | Qwen2-VL-7B | Qwen2-VL-72B |
|-----------|--------------|------------|-----------|-------------|--------------|
| **OCRBench** | 820 | 780 | 795 | 825 | 866 |
| **DocVQA** | 93.1 | 88.5 | 91.2 | 94.5 | 96.3 |
| **TextVQA** | 78.5 | 73.2 | 76.8 | 84.3 | 88.3 |
| **ChartQA** | 84.2 | 79.1 | 82.5 | 83.0 | 88.3 |
| **InfoVQA** | 71.3 | 67.2 | 70.1 | 73.5 | 76.9 |

**Ocean-OCR achieves 94% of Qwen2-VL-72B's OCRBench score with 24x fewer parameters.**

### Efficiency Comparison

| Model | Params | VRAM (FP16) | Speed (pages/hour) | Relative Performance |
|-------|--------|-------------|---------------------|----------------------|
| Ocean-OCR-3B | 3B | 8GB | 1000-2000 | 820 OCRBench |
| GOT-OCR-1B | 1B | 4GB | 2000-4000 | 780 OCRBench |
| OlmOCR-8B | 8B | 18GB | 600-1200 | 795 OCRBench |
| Qwen2-VL-7B | 7B | 16GB | 500-1000 | 825 OCRBench |
| Qwen2-VL-72B | 72B | 150GB | 100-200 | 866 OCRBench |

**Best performance-per-parameter ratio in the 1B-10B range.**

### Document Type Performance

| Document Type | Ocean-OCR | GOT-OCR | OlmOCR |
|---------------|-----------|---------|--------|
| **Printed Documents** | 94.2% | 92.1% | 93.5% |
| **Handwriting** | 87.3% | 83.5% | 86.1% |
| **Scene Text** | 82.1% | 80.3% | 79.5% |
| **Forms/Tables** | 91.5% | 88.2% | 92.3% |
| **Mixed Content** | 89.7% | 86.4% | 90.1% |

## Installation

```bash
pip install transformers torch pillow accelerate
```

## Quick Start

### Basic OCR

```python
from transformers import AutoModel, AutoTokenizer
import torch
from PIL import Image

# Load model
model = AutoModel.from_pretrained(
    'bytedance/ocean-ocr-3b',
    torch_dtype=torch.bfloat16,
    trust_remote_code=True
).cuda()

tokenizer = AutoTokenizer.from_pretrained(
    'bytedance/ocean-ocr-3b',
    trust_remote_code=True
)

# OCR image
image = Image.open('document.jpg')
text = model.ocr(image)
print(text)
```

### Structured Extraction

```python
# Extract with structure preservation
result = model.ocr(
    image,
    mode='structured',
    output_format='markdown'
)

print(result)
# Returns markdown with headings, lists, tables
```

### Batch Processing

```python
from pathlib import Path

# Process multiple images efficiently
images = [Image.open(f) for f in Path('docs/').glob('*.jpg')]

# Batch inference
results = model.batch_ocr(images, batch_size=4)

for i, text in enumerate(results):
    print(f"Document {i+1}:")
    print(text)
    print("="*50)
```

### High-Resolution Documents

```python
# Ocean-OCR handles up to 2048x2048 natively
large_image = Image.open('high_res_scan.jpg')  # e.g., 2000x2000

# No tiling needed, single forward pass
text = model.ocr(large_image)
print(text)
```

### Table Extraction

```python
# Extract tables as markdown
image_with_table = Image.open('financial_report.jpg')

result = model.ocr(
    image_with_table,
    mode='table',
    output_format='markdown'
)

print(result)
# | Quarter | Revenue | Profit |
# |---------|---------|--------|
# | Q1 2024 | $1.2M   | $200K  |
# | Q2 2024 | $1.5M   | $250K  |
```

### Multi-Page PDF

```python
import fitz  # PyMuPDF

def ocr_pdf(pdf_path):
    """OCR entire PDF document"""
    doc = fitz.open(pdf_path)
    pages_text = []

    for page_num in range(len(doc)):
        page = doc[page_num]
        pix = page.get_pixmap(dpi=200)
        image = Image.frombytes("RGB", [pix.width, pix.height], pix.samples)

        text = model.ocr(image, mode='structured')
        pages_text.append(f"# Page {page_num + 1}\n\n{text}")

    return '\n\n---\n\n'.join(pages_text)

# Process PDF
result = ocr_pdf('document.pdf')
with open('output.md', 'w', encoding='utf-8') as f:
    f.write(result)
```

### Production Pipeline

```python
import torch
from concurrent.futures import ThreadPoolExecutor
from pathlib import Path

class OceanOCRPipeline:
    def __init__(self, model_path='bytedance/ocean-ocr-3b'):
        self.model = AutoModel.from_pretrained(
            model_path,
            torch_dtype=torch.bfloat16,
            trust_remote_code=True
        ).cuda()

    def process_image(self, image_path):
        """Process single image"""
        try:
            image = Image.open(image_path)
            text = self.model.ocr(image, mode='structured')
            return {'path': str(image_path), 'text': text, 'success': True}
        except Exception as e:
            return {'path': str(image_path), 'error': str(e), 'success': False}

    def process_directory(self, input_dir, output_dir, num_workers=4):
        """Process directory of images in parallel"""
        input_path = Path(input_dir)
        output_path = Path(output_dir)
        output_path.mkdir(exist_ok=True)

        image_files = list(input_path.glob('*.jpg')) + list(input_path.glob('*.png'))
        print(f"Found {len(image_files)} images")

        with ThreadPoolExecutor(max_workers=num_workers) as executor:
            results = list(executor.map(self.process_image, image_files))

        # Save results
        for result in results:
            if result['success']:
                output_file = output_path / (Path(result['path']).stem + '.txt')
                with open(output_file, 'w', encoding='utf-8') as f:
                    f.write(result['text'])

        return results

# Usage
pipeline = OceanOCRPipeline()
results = pipeline.process_directory('input_images/', 'output_text/')
print(f"Processed {sum(r['success'] for r in results)}/{len(results)} images")
```

## Deployment Options

### Single GPU (Workstation)

```python
# Runs on RTX 4090 (24GB), A10 (24GB), or similar
model = AutoModel.from_pretrained(
    'bytedance/ocean-ocr-3b',
    torch_dtype=torch.bfloat16
).cuda()

# ~8GB VRAM usage
```

### Quantized (Consumer GPU)

```python
# 4-bit quantization for RTX 3080 (10GB)
model = AutoModel.from_pretrained(
    'bytedance/ocean-ocr-3b',
    torch_dtype=torch.float16,
    load_in_4bit=True,
    device_map='auto'
)

# ~4GB VRAM usage, slight quality reduction
```

### CPU Inference

```python
# Slower but works without GPU
model = AutoModel.from_pretrained(
    'bytedance/ocean-ocr-3b',
    torch_dtype=torch.float32,
    device_map='cpu'
)

# ~50-100 pages/hour on modern CPU
```

## Strengths

- **Efficiency:** Best accuracy-per-parameter ratio among 1B-10B models
- **Competitive accuracy:** 94% of Qwen2-VL-72B performance with 24x fewer parameters
- **Native resolution:** No tiling artifacts or boundary issues
- **Fast inference:** 1000-2000 pages/hour on single GPU
- **Practical deployment:** Fits on consumer GPUs (RTX 4090, A10)
- **Document diversity:** Strong performance across printed, handwritten, scene text
- **Open source:** Apache 2.0 license
- **Production-ready:** Battle-tested at ByteDance scale

## Weaknesses

- **Resolution limit:** 2048x2048 max, struggles with larger scans
- **OCRBench score:** Lower than Qwen2-VL-72B (820 vs 866)
- **Smaller model:** Less contextual understanding than 7B+ models
- **Language coverage:** Primarily English and Chinese
- **Limited reasoning:** Cannot answer complex questions about text
- **Documentation:** Less extensive than more established models
- **Community:** Smaller ecosystem than Qwen-VL or InternVL

## Best For

- **Production OCR pipelines:** Balance of accuracy and efficiency
- **Cost-sensitive deployments:** When GPU resources are limited
- **Mid-scale processing:** 100K-10M pages per month
- **Workstation deployment:** Single consumer GPU (RTX 4090, A10)
- **Document digitization:** Libraries, archives, document scanning services
- **Real-time applications:** When sub-second latency is needed
- **Hybrid pipelines:** Fast pre-processing before more expensive analysis
- **Batch processing:** High-throughput document processing

## Comparison: 3B Sweet Spot

| Consideration | Why Ocean-OCR-3B? |
|---------------|-------------------|
| **vs 1B models (GOT-OCR)** | +5% OCRBench, better complex layouts |
| **vs 7B models (Qwen2-VL)** | 2x faster, 2x less VRAM, -1% OCRBench |
| **vs 72B models** | 10x faster, 20x less VRAM, -5% OCRBench |
| **Best Use Case** | Production deployments needing accuracy+speed |

## See Also

- [OCR-Specialized VLMs Overview](overview.md) — OCR-specialized model landscape
- [GOT-OCR 2.0](got-ocr.md) — Smaller 1B alternative
- [OlmOCR](olmocr.md) — Larger 8B alternative
- [Qwen2-VL](../general-purpose/qwen-vl.md) — General VLM with strong OCR
- [InternVL](../general-purpose/internvl.md) — Alternative with dynamic resolution

## Sources

- [Ocean-OCR GitHub](https://github.com/bytedance/ocean-ocr)
- [Ocean-OCR on Hugging Face](https://huggingface.co/bytedance/ocean-ocr-3b)
- [ByteDance AI Blog](https://www.bytedance.com/en/research/ai)
