# MiniCPM-O 2.6

> Efficient 8B multimodal model with GPT-4V-level OCR performance and end-to-end vision-speech-text capabilities.

| Property | Value |
|----------|-------|
| **Developer** | OpenBMB & Tsinghua University |
| **GitHub** | OpenBMB/MiniCPM-o |
| **License** | Apache 2.0 |
| **Parameters** | ~8B (SigLip-400M + Whisper-300M + ChatTTS-200M + Qwen2.5-7B) |
| **Latest Release** | MiniCPM-O 2.6 (December 2024) |
| **OCRBench Score** | ~852 |

## Overview

MiniCPM-O 2.6 is an efficient 8B parameter multimodal model developed by OpenBMB and Tsinghua University that achieves GPT-4V-level performance on OCR tasks while being small enough to run on consumer hardware. The "O" stands for "Omni," reflecting the model's ability to process vision, speech, and text in an end-to-end manner. Despite having only 8B parameters, MiniCPM-O 2.6 surpasses much larger proprietary models like GPT-4o-202405 and Gemini 1.5 Pro on single-image understanding benchmarks.

The model represents a breakthrough in parameter efficiency for multimodal AI. Through careful architecture design, high-quality training data curation, and advanced techniques like RLAIF-V (Reinforcement Learning from AI Feedback for Vision), MiniCPM-O achieves state-of-the-art OCR performance among models under 25B parameters. It supports images up to 1.8 million pixels (1344×1344) with any aspect ratio and handles 30+ languages.

## Architecture

```
Input Image (up to 1.8M pixels, any aspect ratio)
    |
    v
┌────────────────────────────────────┐
│ Vision Encoder: SigLip-400M        │
│ - Pre-trained on large-scale data  │
│ - Robust to various image types    │
└──────────┬─────────────────────────┘
           |
           v
┌────────────────────────────────────┐
│ Vision-Language Projector (MLP)    │
│ - Maps visual tokens to LLM space  │
└──────────┬─────────────────────────┘
           |
           v
┌────────────────────────────────────┐
│ Language Model: Qwen2.5-7B         │
│ - Processes visual + text tokens   │
│ - Generates text responses          │
└──────────┬─────────────────────────┘
           |
           v
    Text Output / OCR Results

Additional Components (MiniCPM-O specific):
┌────────────────────────────────────┐
│ Speech Encoder: Whisper-Medium     │
│ - 300M parameters                   │
│ - For speech input                  │
└─────────────────────────────────────┘

┌────────────────────────────────────┐
│ Speech Decoder: ChatTTS            │
│ - 200M parameters                   │
│ - For speech output                 │
└─────────────────────────────────────┘
```

## Key Innovations

### 1. End-to-End Multimodal Design

Unlike models that bolt together separate components, MiniCPM-O integrates vision, speech, and text processing in a unified architecture:

```
Traditional Approach:        MiniCPM-O Approach:
┌──────────┐                ┌────────────────────┐
│ ASR      │ → Text         │                    │
└──────────┘                │   Unified Model    │
┌──────────┐                │   (8B params)      │
│ Vision   │ → Text         │                    │
└──────────┘                │ Vision + Speech +  │
┌──────────┐                │ Text Processing    │
│ TTS      │ ← Text         │                    │
└──────────┘                └────────────────────┘

Multiple models, higher latency    Single model, lower latency
```

### 2. RLAIF-V Training

Reinforcement Learning from AI Feedback for Vision improves trustworthiness:

```
Training Process:
1. Collect multimodal responses from base model
2. Use GPT-4V to evaluate response quality
3. Generate preference pairs (good vs bad responses)
4. Fine-tune model using PPO/DPO
5. Model learns to avoid hallucinations

Result: Outperforms GPT-4o and Claude 3.5 on MMHal-Bench
```

### 3. Any Aspect Ratio Support

Handles images without distortion:

```
Traditional VLMs:              MiniCPM-O 2.6:
Resize to square (384x384)     Keep native aspect ratio
    ↓                              ↓
Distortion of text             Preserve text geometry
Poor OCR accuracy              Better OCR accuracy

Examples:
- 1344 x 1344 (square)         ✓
- 672 x 1344 (2:1 portrait)    ✓
- 1344 x 672 (1:2 landscape)   ✓
- 896 x 1792 (1:2 tall doc)    ✓
```

## Performance

### OCR Benchmarks

| Benchmark | MiniCPM-O 2.6 (8B) | GPT-4o-202405 | Gemini 1.5 Pro | InternVL-2.5-8B |
|-----------|-------------------|---------------|----------------|-----------------|
| **OCRBench** | **852** | 736 | 754 | 786 |
| **DocVQA** | 90.8 | 88.4 | 87.2 | 92.3 |
| **TextVQA** | 78.1 | 78.0 | 74.1 | 76.5 |
| **ChartQA** | 81.5 | 78.5 | 80.8 | 83.2 |

**Best-in-class OCR for 8B parameter models**

### General Multimodal Benchmarks

| Benchmark | MiniCPM-O 2.6 | GPT-4V | Claude 3.5 |
|-----------|---------------|--------|------------|
| OpenCompass (avg) | 70.2 | 69.1 | 68.3 |
| MMHal-Bench (hallucination) | 95.3 | 94.1 | 93.8 |
| MMMU (reasoning) | 45.8 | 56.8 | 53.1 |

Competitive with frontier models despite 10x fewer parameters.

### Efficiency Metrics

| Metric | Value |
|--------|-------|
| **Inference Speed** | 15-25 tokens/sec (A100) |
| **Memory (FP16)** | ~16GB VRAM |
| **Memory (INT4)** | ~5GB VRAM (quantized) |
| **Supported Hardware** | RTX 3090, 4090, M1 Max, M2 |

Can run on consumer GPUs and Apple Silicon.

## Installation

```bash
# Install from PyPI
pip install transformers torch accelerate pillow

# Or install from source
git clone https://github.com/OpenBMB/MiniCPM-o.git
cd MiniCPM-o
pip install -e .
```

## Quick Start

### Basic OCR

```python
from transformers import AutoModel, AutoTokenizer
import torch
from PIL import Image

# Load model
model = AutoModel.from_pretrained(
    'openbmb/MiniCPM-o-2_6',
    trust_remote_code=True,
    torch_dtype=torch.bfloat16
).cuda()

tokenizer = AutoTokenizer.from_pretrained(
    'openbmb/MiniCPM-o-2_6',
    trust_remote_code=True
)

# Load image
image = Image.open('document.jpg')

# Extract text
prompt = "Extract all text from this image."
messages = [
    {'role': 'user', 'content': [image, prompt]}
]

response = model.chat(
    image=None,
    msgs=messages,
    tokenizer=tokenizer
)
print(response)
```

### Structured Document Extraction

```python
# Extract specific fields
prompt = """
Extract the following information from this receipt:
- Store name
- Date
- Total amount
- Items purchased

Return as JSON.
"""

messages = [{'role': 'user', 'content': [image, prompt]}]
response = model.chat(image=None, msgs=messages, tokenizer=tokenizer)
print(response)
```

### Using Quantized Model (INT4)

```python
from transformers import AutoModelForCausalLM

# Load INT4 quantized version (runs on 8GB GPU)
model = AutoModelForCausalLM.from_pretrained(
    'openbmb/MiniCPM-o-2_6',
    trust_remote_code=True,
    load_in_4bit=True
).cuda()

# Same interface as FP16 model
response = model.chat(image=None, msgs=messages, tokenizer=tokenizer)
```

## Strengths

- **Parameter efficiency:** GPT-4V-level OCR with 8B parameters
- **State-of-the-art OCR:** Best OCRBench score among <25B models
- **Consumer hardware:** Runs on RTX 3090, 4090, Apple M1/M2
- **Any aspect ratio:** Preserves document geometry, no distortion
- **Multilingual:** 30+ languages supported
- **Trustworthy:** RLAIF-V reduces hallucinations
- **Open source:** Apache 2.0 license, full weights and code
- **Active development:** Regular updates from OpenBMB/Tsinghua

## Weaknesses

- **Slower than specialized OCR:** 1-5 sec/page vs <100ms for PaddleOCR
- **Limited context:** 8K tokens may not fit very long documents
- **Reasoning limitations:** Trails GPT-4V on complex reasoning (MMMU)
- **Quantization quality loss:** INT4 model loses ~3-5% accuracy
- **Memory for high-res:** 1.8M pixel images need 16GB+ VRAM
- **Smaller than alternatives:** 8B vs 26B (InternVL) or 72B (Qwen-VL)

## Best For

- **Edge deployment:** Running VLMs on consumer hardware
- **Cost-sensitive applications:** Self-hosted inference without API costs
- **Document OCR:** Receipts, forms, invoices with complex layouts
- **Multi-lingual text:** Documents in various languages
- **Prototyping:** Fast iteration without training
- **Research:** Open model for experiments and fine-tuning
- **Privacy-critical use cases:** On-premise deployment
- **Real-time applications:** Lower latency than 70B+ models

## See Also

- [General Purpose VLMs Overview](overview.md) — VLM landscape
- [InternVL](internvl.md) — Alternative open VLM (1B-78B)
- [Qwen2-VL](qwen-vl.md) — Alibaba's VLM series (2B-72B)
- [OCR-Specialized VLMs](../ocr-specialized/overview.md) — Purpose-built OCR models

## Sources

- [MiniCPM-O 2.6 on Hugging Face](https://huggingface.co/openbmb/MiniCPM-o-2_6)
- [MiniCPM-O GitHub](https://github.com/OpenBMB/MiniCPM-o)
