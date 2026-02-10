# General Purpose VLMs for OCR

> Large vision-language models that can perform OCR tasks alongside general multimodal reasoning.

| Property | Value |
|----------|-------|
| **Category** | General-Purpose Vision-Language Models |
| **OCR Capability** | Built-in, not specialized |
| **Primary Use** | Multimodal understanding with OCR as one capability |
| **State of the Art** | 85-90% OCRBench scores (top models) |

## Overview

General-purpose Vision-Language Models (VLMs) are large multimodal models trained to understand and reason about images alongside text. Unlike OCR-specialized models that focus exclusively on text extraction, general VLMs are designed for broad visual understanding tasks: image captioning, visual question answering, object recognition, and yes — reading text in images.

Modern general VLMs from 2023-2025 (GPT-4V, Claude 3.5 Sonnet, Gemini Pro Vision, Qwen-VL, InternVL, MiniCPM-O) have demonstrated surprisingly strong OCR capabilities, often matching or exceeding specialized OCR models on certain benchmarks. This convergence reflects the power of scale: with hundreds of billions of training tokens spanning diverse visual and textual data, these models learn robust text recognition as an emergent capability.

## How They Work

General VLMs typically follow a three-component architecture:

```
Input Image
    ↓
┌─────────────────────────────────┐
│ VISION ENCODER                  │
│ (ViT, CLIP, custom)             │
│ - Extracts visual features      │
│ - Patch-based or hierarchical   │
│ - 300M-2B parameters            │
└──────────┬──────────────────────┘
           |
           v
┌─────────────────────────────────┐
│ PROJECTOR / ADAPTER             │
│ (MLP, cross-attention)          │
│ - Maps vision to language space │
│ - 10M-100M parameters           │
└──────────┬──────────────────────┘
           |
           v
┌─────────────────────────────────┐
│ LANGUAGE MODEL                  │
│ (LLaMA, Qwen, custom)           │
│ - Processes visual tokens       │
│ - Generates text responses      │
│ - 7B-72B+ parameters            │
└──────────┬──────────────────────┘
           |
           v
    Text Output
```

**For OCR specifically:**

1. **Vision Encoder** extracts dense features from text regions
2. **Projector** converts visual features to tokens the LLM can process
3. **Language Model** decodes text from visual tokens, leveraging linguistic priors

The key advantage: the LLM's pre-training on massive text corpora provides strong language modeling, enabling spelling correction and contextual understanding that pure vision models lack.

## OCR Performance

### OCRBench (2024 Benchmark)

| Model | Parameters | OCRBench Score | OCR Capability |
|-------|------------|----------------|----------------|
| GPT-4V | Unknown | ~645 | Good |
| Claude 3.5 Sonnet | Unknown | ~788 | Excellent |
| Gemini Pro Vision | Unknown | ~754 | Excellent |
| **Qwen2-VL-72B** | 72B | ~866 | Excellent |
| **InternVL-2.5** | 26B | ~828 | Excellent |
| **MiniCPM-O 2.6** | 8B | ~852 | Excellent |
| PaddleOCR v4 | <100M | ~680 | Good (specialized) |

**Observation:** Top general VLMs now surpass specialized OCR models on comprehensive benchmarks.

### Strengths on OCR Tasks

**Scene Text:**
- Good accuracy on horizontal and rotated text
- Leverages context for ambiguous characters
- Handles multi-lingual text naturally

**Document OCR:**
- Structured documents (forms, tables, receipts)
- Layout understanding aids extraction
- Can answer questions about extracted text

**Handwriting:**
- Moderate performance, improving with scale
- Benefits from linguistic context

### Limitations on OCR Tasks

**Dense Text Documents:**
- Token limits constrain full-page OCR
- May miss small text or compress output

**High-Resolution Requirements:**
- Large images consume many tokens
- Trade-off between resolution and context length

**Speed:**
- Slower than specialized OCR models
- 1-10 seconds per page vs milliseconds

**Cost:**
- API costs for commercial models
- Compute requirements for self-hosted models

## When to Use General VLMs for OCR

**Ideal Scenarios:**

- **Multimodal tasks:** OCR is one step in a larger workflow (extract text, then answer questions)
- **Complex documents:** Tables, forms, mixed layouts where understanding structure matters
- **Conversational OCR:** User can refine queries ("extract only the dates", "summarize this receipt")
- **Low-volume processing:** Small number of images, infrequent use
- **Prototyping:** Quick iteration without training custom OCR models

**When to Avoid:**

- **High-volume production:** Cost and speed make specialized OCR better
- **Simple text extraction:** Overkill for straightforward OCR tasks
- **Real-time requirements:** Latency too high for interactive apps
- **Privacy-sensitive data:** Sending documents to external APIs may violate compliance
- **High-resolution documents:** Token limits and costs become prohibitive

## Comparison: General VLMs vs OCR-Specialized VLMs

| Aspect | General VLMs | OCR-Specialized VLMs |
|--------|--------------|----------------------|
| **OCR Accuracy** | 85-90% | 90-95% |
| **Speed** | 1-10 sec/page | 0.1-1 sec/page |
| **Cost** | High (API) or Very High (self-hosted) | Low (self-hosted) |
| **Multimodal Tasks** | Excellent | Limited |
| **Context Length** | 4K-128K tokens | 4K-16K tokens (optimized for text) |
| **Deployment** | API or large GPU cluster | Single GPU |
| **Training Data** | Broad multimodal data | OCR-focused data |
| **Best For** | Exploratory, multimodal workflows | Production OCR pipelines |

## Key Models

| Model | Parameters | Strengths | Best For |
|-------|------------|-----------|----------|
| [**InternVL 2.5**](internvl.md) | 1B-78B | Dynamic resolution, strong OCR | Multi-lingual documents |
| [**MiniCPM-O 2.6**](minicpm-o.md) | 8B | Efficiency, strong OCR for size | Edge deployment |
| [**Qwen2-VL**](qwen-vl.md) | 2B-72B | Best OCR among general VLMs | High-accuracy multimodal tasks |

## Evolution of VLM OCR Capabilities

**2022-2023: Early VLMs**
- GPT-4V, LLaVA, BLIP-2
- Basic OCR capability, inconsistent accuracy
- OCRBench scores: 400-500

**2024: Mature General VLMs**
- Qwen-VL, InternVL, Gemini Pro Vision
- Strong OCR, competitive with specialized models
- OCRBench scores: 650-850

**2025: Convergence**
- General VLMs match/exceed specialized OCR on benchmarks
- OCR-specialized VLMs emerge for production use cases
- Hybrid approaches: general VLM for understanding, specialized OCR for extraction

## The Trade-off: Generality vs Specialization

```
Generality ←────────────────────────→ Specialization

GPT-4V                              PaddleOCR
Gemini Pro                          Tesseract
Qwen2-VL                            GOT-OCR 2.0
InternVL                            OlmOCR
    ↑                                   ↑
Can do anything                    Does OCR best
Expensive                          Cheap
Slow                               Fast
Conversational                     Production
```

The "correct" choice depends on your use case:
- **General VLM:** Exploratory data analysis, low-volume processing, multimodal reasoning
- **Specialized VLM:** Production OCR pipelines, high-throughput, cost-sensitive

## See Also

- [**InternVL**](internvl.md) — Versatile VLM with dynamic resolution
- [**MiniCPM-O**](minicpm-o.md) — Efficient 8B VLM with strong OCR
- [**Qwen2-VL**](qwen-vl.md) — State-of-the-art OCR among general VLMs
- [**OCR-Specialized VLMs**](../ocr-specialized/overview.md) — Purpose-built OCR models
- [**OCRBench**](https://arxiv.org/abs/2305.07895) — Comprehensive OCR evaluation benchmark
