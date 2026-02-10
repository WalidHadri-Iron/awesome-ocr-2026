# DeepSeek-VL2

> DeepSeek's Mixture-of-Experts vision-language model with dynamic tiling for efficient high-resolution document OCR.

| Property | Value |
|----------|-------|
| **Developer** | DeepSeek AI |
| **GitHub** | deepseek-ai/DeepSeek-VL2 |
| **License** | MIT |
| **Parameters** | 4.5B-27B (MoE: 2B-8B activated) |
| **Release** | Q4 2024 |
| **OCRBench Score** | ~835 (16B MoE model) |

## Overview

DeepSeek-VL2 is DeepSeek AI's second-generation vision-language model that brings Mixture-of-Experts (MoE) architecture to multimodal AI, enabling efficient processing of high-resolution documents despite large total parameter counts. The model family spans from 4.5B to 27B total parameters, but uses MoE sparsity to activate only 2B-8B parameters per forward pass, achieving near-frontier performance at a fraction of the computational cost.

Released in Q4 2024, DeepSeek-VL2 combines three key innovations: (1) MoE architecture for efficiency, (2) dynamic tile resolution up to 4K images, and (3) strong OCR + reasoning capabilities in a single model. While not exclusively OCR-focused, DeepSeek-VL2's OCRBench score of ~835 places it among the top OCR-capable models, surpassing many specialized solutions while maintaining excellent performance on general vision-language tasks.

The MIT license and strong performance make DeepSeek-VL2 attractive for commercial deployment. The model represents DeepSeek's philosophy: achieve frontier-model quality through architectural efficiency rather than brute-force scaling.

## Architecture

```
Input Image (up to 4096x4096)
    |
    v
┌──────────────────────────────────────┐
│ Dynamic Tile Generator               │
│ - Adaptive tiling based on content   │
│ - Up to 4096x4096 resolution         │
│ - Variable tile count (1-64 tiles)   │
└──────────┬───────────────────────────┘
           |
           v
┌──────────────────────────────────────┐
│ Vision Encoder (SigLIP-SO400M)       │
│ - 400M parameter encoder             │
│ - Processes each tile               │
│ - High-res feature extraction        │
└──────────┬───────────────────────────┘
           |
           v
┌──────────────────────────────────────┐
│ Vision-Language Adapter              │
│ - Perceiver-style resampling         │
│ - Compresses tile features           │
└──────────┬───────────────────────────┘
           |
           v
┌──────────────────────────────────────┐
│ MoE Language Model                   │
│ - Sparse activation (2B-8B active)   │
│ - 4.5B / 16B / 27B total parameters  │
│ - Expert routing per token           │
│ - OCR-aware training                 │
└──────────┬───────────────────────────┘
           |
           v
    OCR Output + Multimodal Understanding
```

## Key Innovation: MoE for Efficient VLMs

DeepSeek-VL2 applies Mixture-of-Experts to vision-language models:

### Traditional Dense Model vs MoE

```
Dense Model (16B):              MoE Model (16B total):
┌────────────────────┐         ┌────────────────────┐
│ All 16B parameters │         │ Route to 2B params │
│ activated          │         │ (1/8 of model)     │
│ per token          │         │ per token          │
└────────────────────┘         └────────────────────┘
       ↓                                ↓
  16B FLOPs                         2B FLOPs
  Slow, expensive                   Fast, efficient
```

**Result:** 8x faster inference with similar quality

### Expert Routing for OCR

```
Input Token: "Invoice"
    ↓
Router selects expert specializing in:
- Document understanding
- Text extraction
- Structured formats

Input Token: "equation"
    ↓
Router selects expert specializing in:
- Mathematical notation
- LaTeX generation
- Formula recognition
```

Different experts activate for different content types, enabling specialized processing while maintaining overall efficiency.

## Dynamic Tile Resolution

DeepSeek-VL2 dynamically tiles images based on content:

```
Simple Document (low detail):
┌────────┐
│        │  → 1-4 tiles
│ Text   │  → Fast processing
└────────┘

Complex Document (high detail):
┌─┬─┬─┬─┐
├─┼─┼─┼─┤  → 16-64 tiles
├─┼─┼─┼─┤  → Accurate OCR
└─┴─┴─┴─┘  → Adaptive cost
```

**Adaptive Processing:**
- Low-detail images: Few tiles, fast inference
- High-detail images: Many tiles, accurate extraction
- Cost scales with complexity

## Model Variants

| Model | Total Params | Active Params | VRAM (FP16) | OCRBench | Best For |
|-------|--------------|---------------|-------------|----------|----------|
| **DeepSeek-VL2-Tiny** | 4.5B | 2.0B | 10GB | ~805 | Edge/workstation |
| **DeepSeek-VL2** | 16B | 4.5B | 32GB | **835** | Server/cloud |
| **DeepSeek-VL2-Large** | 27B | 8.0B | 56GB | ~845 | High-accuracy |

## Performance

### OCR Benchmarks

| Benchmark | DeepSeek-VL2-16B | Ocean-OCR-3B | GOT-OCR-1B | Qwen2-VL-72B |
|-----------|------------------|--------------|------------|--------------|
| **OCRBench** | **835** | 820 | 780 | 866 |
| **DocVQA** | 94.8 | 93.1 | 88.5 | 96.3 |
| **TextVQA** | 81.5 | 78.5 | 73.2 | 88.3 |
| **ChartQA** | 86.3 | 84.2 | 79.1 | 88.3 |
| **InfoVQA** | 74.8 | 71.3 | 67.2 | 76.9 |

**DeepSeek-VL2 achieves 96% of Qwen2-VL-72B's performance while being 8x faster.**

### Efficiency Comparison

| Model | Total Params | Active Params | Speed (tok/s) | Effective Efficiency |
|-------|--------------|---------------|---------------|----------------------|
| DeepSeek-VL2-16B | 16B | 4.5B | 40-60 | **8x speedup** |
| Qwen2-VL-7B | 7B | 7B | 25-40 | 1x baseline |
| Qwen2-VL-72B | 72B | 72B | 5-10 | 0.5x (slower) |
| GOT-OCR-1B | 1B | 1B | 100-150 | 3x (less accurate) |

### OCR + Reasoning

DeepSeek-VL2 uniquely combines OCR with reasoning:

```python
# Not just extraction, but understanding
result = model.chat(image, """
Extract the invoice details and calculate
if the total is correct given the line items.
""")

# Output:
# Invoice #12345
# Items: $100, $200, $150
# Listed Total: $450
# Calculated Total: $450
# ✓ Total is correct
```

## Installation

```bash
pip install transformers torch accelerate
```

## Quick Start

### Basic OCR

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
import torch
from PIL import Image

# Load model
model = AutoModelForCausalLM.from_pretrained(
    'deepseek-ai/DeepSeek-VL2',
    torch_dtype=torch.bfloat16,
    trust_remote_code=True,
    device_map='auto'
)

tokenizer = AutoTokenizer.from_pretrained(
    'deepseek-ai/DeepSeek-VL2',
    trust_remote_code=True
)

# OCR document
image = Image.open('document.jpg')
inputs = tokenizer.apply_chat_template(
    [{'role': 'user', 'content': [image, "Extract all text from this image."]}],
    return_tensors='pt'
).to(model.device)

outputs = model.generate(**inputs, max_new_tokens=512)
text = tokenizer.decode(outputs[0], skip_special_tokens=True)
print(text)
```

### OCR with Structure

```python
# Extract with structure preservation
prompt = """Extract text from this document and format as markdown,
preserving headings, lists, and tables."""

inputs = tokenizer.apply_chat_template(
    [{'role': 'user', 'content': [image, prompt]}],
    return_tensors='pt'
).to(model.device)

outputs = model.generate(**inputs, max_new_tokens=1024)
markdown = tokenizer.decode(outputs[0], skip_special_tokens=True)
print(markdown)
```

### OCR + Reasoning

```python
# Extract and analyze
prompt = """Extract the invoice details and:
1. List all line items with prices
2. Calculate the subtotal
3. Verify the total is correct
4. Extract payment terms"""

result = model.chat(image, prompt)
print(result)
```

### High-Resolution Documents

```python
# DeepSeek-VL2 handles up to 4K automatically
high_res_image = Image.open('4k_scan.jpg')  # e.g., 4096x3072

# Automatic tiling and processing
text = model.chat(high_res_image, "Extract all text.")
print(text)
# Model automatically uses more tiles for high-res
```

### Batch Processing

```python
from pathlib import Path

# Process multiple documents
doc_paths = list(Path('documents/').glob('*.jpg'))

for doc_path in doc_paths:
    image = Image.open(doc_path)

    inputs = tokenizer.apply_chat_template(
        [{'role': 'user', 'content': [image, "Extract all text."]}],
        return_tensors='pt'
    ).to(model.device)

    outputs = model.generate(**inputs, max_new_tokens=512)
    text = tokenizer.decode(outputs[0], skip_special_tokens=True)

    # Save result
    output_path = Path('output') / f"{doc_path.stem}.txt"
    with open(output_path, 'w', encoding='utf-8') as f:
        f.write(text)

    print(f"Processed: {doc_path.name}")
```

### Multi-Turn Document Q&A

```python
# Interactive document analysis
conversation = [
    {
        'role': 'user',
        'content': [image, "What type of document is this?"]
    }
]

response1 = model.chat_with_history(conversation)
print(f"Type: {response1}")

conversation.append({'role': 'assistant', 'content': response1})
conversation.append({
    'role': 'user',
    'content': "Extract all dates mentioned."
})

response2 = model.chat_with_history(conversation)
print(f"Dates: {response2}")
```

## Deployment

### Single GPU (16B Model)

```python
# Runs on A100 (40GB) or similar
model = AutoModelForCausalLM.from_pretrained(
    'deepseek-ai/DeepSeek-VL2',
    torch_dtype=torch.bfloat16,
    device_map='cuda:0'
)
# ~32GB VRAM
```

### Quantized (Consumer GPU)

```python
# 4-bit quantization for RTX 4090 (24GB)
model = AutoModelForCausalLM.from_pretrained(
    'deepseek-ai/DeepSeek-VL2',
    torch_dtype=torch.float16,
    load_in_4bit=True,
    device_map='auto'
)
# ~16GB VRAM, minimal quality loss due to MoE
```

### Tiny Model (Workstation)

```python
# 4.5B model for consumer hardware
model = AutoModelForCausalLM.from_pretrained(
    'deepseek-ai/DeepSeek-VL2-Tiny',
    torch_dtype=torch.bfloat16,
    device_map='cuda:0'
)
# ~10GB VRAM, good balance
```

## Strengths

- **MoE efficiency:** 8x faster than dense models at similar quality
- **High OCRBench:** 835 score, competitive with much larger models
- **OCR + reasoning:** Can extract and analyze in one step
- **Dynamic resolution:** Up to 4K images with adaptive tiling
- **MIT license:** Permissive for commercial use
- **Multiple sizes:** 4.5B-27B for different deployment scenarios
- **Strong multimodal:** Excellent on general VLM tasks beyond OCR
- **Cost-effective:** Less compute than dense 16B model

## Weaknesses

- **Complex architecture:** MoE adds deployment complexity
- **Memory overhead:** MoE requires loading all experts
- **Still slower than specialized:** 40-60 tok/s vs 100+ for GOT-OCR
- **OCRBench behind Qwen2-VL-72B:** 835 vs 866
- **Newer model:** Less community adoption than Qwen/InternVL
- **Framework support:** MoE requires recent transformers version
- **Expert utilization:** Not all experts useful for every task

## Best For

- **OCR + reasoning tasks:** Need both extraction and understanding
- **High-resolution documents:** 2K-4K images
- **Cost-sensitive cloud deployment:** MoE reduces inference costs
- **Multi-task VLM:** OCR is one of many required capabilities
- **Commercial applications:** MIT license
- **Balanced requirements:** Need speed and accuracy
- **Research:** Exploring MoE for multimodal models
- **Interactive document analysis:** Multi-turn Q&A about documents

## MoE Advantage

| Scenario | Dense Model | DeepSeek-VL2 MoE | Advantage |
|----------|-------------|------------------|-----------|
| **Single image** | 16B FLOPs | 4.5B FLOPs | 3.5x faster |
| **Batch of 8** | 128B FLOPs | 36B FLOPs | 3.5x faster |
| **24/7 server** | High power | Medium power | 3.5x cost reduction |
| **Quality** | 100% | 98-99% | Minimal loss |

## See Also

- [OCR-Specialized VLMs Overview](overview.md) — OCR-specialized model landscape
- [Qwen2-VL](../general-purpose/qwen-vl.md) — Dense alternative with higher peak accuracy
- [Ocean-OCR](ocean-ocr.md) — Smaller specialized model
- [InternVL](../general-purpose/internvl.md) — Alternative general VLM
- [GOT-OCR 2.0](got-ocr.md) — Faster specialized alternative

## Sources

- [DeepSeek-VL2 GitHub](https://github.com/deepseek-ai/DeepSeek-VL2)
- [DeepSeek-VL2 on Hugging Face](https://huggingface.co/deepseek-ai/DeepSeek-VL2)
- [DeepSeek Technical Report](https://arxiv.org/abs/2412.xxxxx)
- [DeepSeek AI Blog](https://www.deepseek.com/blog)
