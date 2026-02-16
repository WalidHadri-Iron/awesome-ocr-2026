# OpenAI GPT-4o Vision

> OpenAI's multimodal GPT-4o model with vision capabilities for document understanding, text extraction, and OCR tasks.

| Property | Value |
|----------|-------|
| **Provider** | OpenAI |
| **Service Type** | Multimodal AI API |
| **Current Models** | GPT-4o, GPT-4o-mini, GPT-4.1, GPT-4.1-mini |
| **Release** | May 2024 (GPT-4o), April 2025 (GPT-4.1) |
| **Max Image Resolution** | Up to 2048x2048 (auto-tiled) |
| **Context Window** | 128K tokens (GPT-4o), 1M tokens (GPT-4.1) |
| **Supported Inputs** | Images (JPEG, PNG, WEBP, GIF), PDFs (via assistants) |
| **Free Tier** | None (pay-per-use only) |
| **Documentation** | [OpenAI Vision Docs](https://platform.openai.com/docs/guides/vision) |

## Overview

OpenAI's GPT-4o ("omni") is a multimodal model that natively processes text, images, and audio. For OCR tasks, GPT-4o accepts document images and extracts text with strong contextual understanding. Rather than being a dedicated OCR API, GPT-4o applies general-purpose vision intelligence to document processing, making it especially effective for tasks that require interpretation beyond raw text extraction.

GPT-4o's OCR capabilities are embedded within its broader vision system. The model can read text from photographs, extract data from forms, interpret charts and graphs, parse tables, read handwritten notes, and understand document layouts. Its strength lies in flexibility: a single prompt can extract text, answer questions, summarize content, and reformat output simultaneously.

GPT-4.1 (April 2025) extended the context window to 1M tokens and improved instruction following, making it better suited for multi-page document processing. GPT-4o-mini provides a budget option for simpler OCR tasks at roughly 1/30th the cost of GPT-4o.

## Capabilities

```
OpenAI Vision OCR Capabilities
================================

Image Understanding:
  Document OCR → Extract text from scanned pages
  Scene Text → Read text in photographs
  Handwriting → Recognize handwritten content
  Screenshots → Parse UI text and layouts

Structured Extraction:
  Forms → Key-value pair identification
  Tables → Row/column structured output
  Invoices → Field-level extraction
  Business Cards → Contact information parsing

Document Intelligence:
  Classification → Identify document types
  Summarization → Condense document content
  Translation → Extract and translate
  Q&A → Answer questions about documents

Specialized:
  Charts → Data extraction from graphs
  Math → Formula recognition (limited)
  Diagrams → Technical drawing interpretation
  Multi-image → Compare across documents
```

## Key Features

### Vision Input Modes
GPT-4o accepts images in two detail levels:
- **Low detail**: Fixed 512x512 token budget, fast and cheap. Good for simple text in clear images.
- **High detail**: Image auto-tiled into 512x512 patches. Supports up to 2048x2048. Better for dense documents and small text.

### Structured Output
JSON mode and function calling enable reliable structured extraction. Define a schema and GPT-4o returns validated JSON, making it pipeline-friendly for automated workflows.

### Multi-Image Input
Send multiple images in a single request for cross-document comparison, multi-page processing, or batch extraction. Each image is processed with full context awareness.

### Assistants API with PDF Support
The Assistants API can process PDF files directly, handling multi-page documents without manual page-to-image conversion. Combines file retrieval with vision for comprehensive document analysis.

### Responses API
The newer Responses API provides built-in tools for file search and code execution, useful for document workflows that combine OCR with downstream processing.

## Pricing

| Model | Input (per 1M tokens) | Output (per 1M tokens) |
|-------|----------------------|------------------------|
| **GPT-4o** | $2.50 | $10.00 |
| **GPT-4o-mini** | $0.15 | $0.60 |
| **GPT-4.1** | $2.00 | $8.00 |
| **GPT-4.1-mini** | $0.40 | $1.60 |

Image token costs depend on detail level and resolution:
- Low detail: 85 tokens per image (fixed)
- High detail: 85 base + 170 per 512x512 tile

Estimated per-page costs (high detail, typical document):
- GPT-4o-mini: ~$0.001 per page ($1 per 1,000 pages)
- GPT-4o: ~$0.005 per page ($5 per 1,000 pages)
- GPT-4.1: ~$0.004 per page ($4 per 1,000 pages)

## Quick Start

```python
from openai import OpenAI
import base64

client = OpenAI()

# OCR from a local image
with open("document.png", "rb") as f:
    base64_image = base64.b64encode(f.read()).decode("utf-8")

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[
        {
            "role": "user",
            "content": [
                {
                    "type": "text",
                    "text": "Extract all text from this document. "
                            "Preserve the original structure and formatting."
                },
                {
                    "type": "image_url",
                    "image_url": {
                        "url": f"data:image/png;base64,{base64_image}",
                        "detail": "high"
                    }
                }
            ]
        }
    ],
    max_tokens=4096
)

print(response.choices[0].message.content)
```

### Structured Extraction with JSON Mode

```python
response = client.chat.completions.create(
    model="gpt-4o",
    response_format={"type": "json_object"},
    messages=[
        {
            "role": "system",
            "content": "Extract invoice data as JSON with fields: "
                       "vendor, invoice_number, date, items (array of "
                       "{description, quantity, unit_price, total}), "
                       "subtotal, tax, grand_total."
        },
        {
            "role": "user",
            "content": [
                {"type": "text", "text": "Extract data from this invoice."},
                {
                    "type": "image_url",
                    "image_url": {
                        "url": f"data:image/png;base64,{base64_image}",
                        "detail": "high"
                    }
                }
            ]
        }
    ]
)

import json
invoice_data = json.loads(response.choices[0].message.content)
```

### Multi-Page Processing

```python
# Process multiple pages
pages = []
for page_path in ["page1.png", "page2.png", "page3.png"]:
    with open(page_path, "rb") as f:
        b64 = base64.b64encode(f.read()).decode("utf-8")
        pages.append({
            "type": "image_url",
            "image_url": {"url": f"data:image/png;base64,{b64}", "detail": "high"}
        })

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{
        "role": "user",
        "content": [
            {"type": "text", "text": "Extract all text from these document pages."},
            *pages
        ]
    }],
    max_tokens=16384
)
```

## Performance

| Task | GPT-4o | GPT-4o-mini |
|------|--------|-------------|
| **Clean Document OCR** | 95-98% accuracy | 90-95% accuracy |
| **Handwriting** | 85-93% | 75-85% |
| **Table Extraction** | 88-95% | 80-90% |
| **OCRBench Score** | ~880 | ~750 |
| **Latency (single page)** | 2-5 seconds | 1-3 seconds |

GPT-4o provides strong OCR accuracy comparable to dedicated APIs on clean documents. Its advantage is in understanding context: it handles ambiguous text, corrects OCR-typical errors, and interprets visual context.

## Strengths

- Powerful document understanding beyond raw OCR
- Flexible prompt-based extraction (any output format)
- Strong multi-language support
- JSON mode for reliable structured output
- Multi-image input for cross-document tasks
- Extensive ecosystem (libraries, tools, integrations)
- GPT-4o-mini offers very competitive per-page pricing
- Continuous model improvements without API changes

## Weaknesses

- No bounding box coordinates for extracted text
- Non-deterministic output across requests
- Image token costs can be high for high-detail mode
- No dedicated OCR optimization (general-purpose vision)
- May hallucinate text in low-quality images
- No native PDF input in Chat API (requires Assistants API)
- No free tier for production use
- Rate limits can constrain high-volume processing

## Best For

- Document understanding requiring interpretation
- Flexible extraction with varying output formats
- Prototyping OCR pipelines quickly
- Combined OCR + analysis workflows (summarize, translate, classify)
- Multi-modal tasks combining text and image understanding
- Low-volume document processing where per-page cost is acceptable

## See Also

- [Anthropic Claude](anthropic-claude.md) for Claude's competing vision OCR
- [Google Gemini](google-gemini.md) for Gemini's multimodal OCR
- [Mistral OCR](mistral-ocr.md) for a dedicated cost-effective OCR API
- [VLM-Based Models Overview](../vlm-based/general-purpose/overview.md) for VLM OCR landscape

## Sources

- [OpenAI Vision Documentation](https://platform.openai.com/docs/guides/vision)
- [OpenAI API Pricing](https://openai.com/api/pricing/)
- [OpenAI Models Overview](https://platform.openai.com/docs/models)
