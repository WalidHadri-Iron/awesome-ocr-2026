# Mistral OCR

> Mistral AI's dedicated document understanding API that converts PDFs and images to structured markdown at high speed and low cost.

| Property | Value |
|----------|-------|
| **Provider** | Mistral AI |
| **Service Type** | Dedicated OCR API |
| **Release** | March 2025 |
| **API Endpoint** | `api.mistral.ai` |
| **Supported Formats** | PDF, JPEG, PNG, WEBP |
| **Max Pages per Request** | 1,000+ |
| **Output Format** | Structured Markdown |
| **Context Window** | 256K tokens |
| **Free Tier** | Limited free usage on La Plateforme |
| **Documentation** | [Mistral OCR Docs](https://docs.mistral.ai/capabilities/document/) |

## Overview

Mistral OCR is a dedicated document understanding API released by Mistral AI in March 2025. Unlike general-purpose VLMs repurposed for OCR, Mistral OCR was designed from the ground up for document-to-markdown conversion. It processes PDFs and images into structured markdown output, preserving document hierarchy (headings, lists, tables) while extracting text with high fidelity.

The service distinguishes itself through three key advantages: speed, cost, and markdown quality. Mistral OCR processes documents significantly faster than general-purpose VLMs while maintaining competitive accuracy. Its output is clean, well-structured markdown that preserves document formatting, making it particularly suitable for RAG (Retrieval-Augmented Generation) pipelines where document structure matters.

Mistral OCR handles complex document elements including multi-column layouts, tables with merged cells, mathematical equations (output as LaTeX), code blocks, headers/footers, and footnotes. It supports multi-page PDFs natively and maintains cross-page context for documents processed in a single request.

## Architecture

```
Mistral OCR Processing Pipeline
=================================

Input:
  PDF/Image → Native processing (no preprocessing)
       |
       v
┌──────────────────────────────────┐
│ Document Vision Encoder          │
│  → High-resolution page analysis │
│  → Layout detection              │
│  → Element classification        │
└──────────┬───────────────────────┘
           |
           v
┌──────────────────────────────────┐
│ Structure-Aware Decoder          │
│  → Heading hierarchy             │
│  → Table reconstruction          │
│  → List formatting               │
│  → Formula → LaTeX conversion    │
└──────────┬───────────────────────┘
           |
           v
Output:
  Structured Markdown
  (headings, tables, lists, code, LaTeX)
```

## Key Features

### Native PDF Processing
Processes PDFs directly without client-side rendering. Handles scanned PDFs (image-based), native PDFs (text-based), and hybrid PDFs efficiently. Supports documents up to 1,000+ pages in a single request.

### Structured Markdown Output
Produces clean markdown preserving document structure:
- **Headings**: Properly nested `#`, `##`, `###` hierarchy
- **Tables**: Markdown tables with alignment
- **Lists**: Ordered and unordered lists with nesting
- **Code blocks**: Fenced code blocks with language hints
- **Math**: LaTeX equations wrapped in `$` and `$$` delimiters
- **Images**: Placeholder references for embedded figures

### Page-Level Processing
Returns results per page, allowing page-level indexing and retrieval. Each page's markdown is independently accessible, making it ideal for chunking strategies in RAG systems.

### Image Extraction
Extracts embedded images from PDFs and returns them as base64-encoded data alongside the markdown output. Referenced in the markdown as image placeholders.

### Integration with Mistral Chat Models
Combine OCR output with Mistral's chat models (Mistral Large, Mistral Medium) for downstream analysis. The structured markdown output feeds directly into LLM prompts for Q&A, summarization, or extraction.

## Pricing

| Tier | Price per Page |
|------|---------------|
| **Standard** | $1.00 per 1,000 pages |
| **With image extraction** | ~$1.50 per 1,000 pages |

Mistral OCR is one of the most cost-effective OCR APIs available, significantly cheaper than AWS Textract's form extraction ($50/1,000), Azure's layout analysis ($10/1,000), or general-purpose VLMs used for OCR.

Free tier available on La Plateforme with rate limits for development and testing.

## Quick Start

```python
from mistralai import Mistral
import json

client = Mistral(api_key="YOUR_API_KEY")

# OCR from a PDF URL
response = client.ocr.process(
    model="mistral-ocr-latest",
    document={
        "type": "document_url",
        "document_url": "https://example.com/document.pdf"
    }
)

# Access page-level markdown
for page in response.pages:
    print(f"--- Page {page.index} ---")
    print(page.markdown)

# OCR from a local file (base64)
import base64
with open("document.pdf", "rb") as f:
    doc_data = base64.b64encode(f.read()).decode()

response = client.ocr.process(
    model="mistral-ocr-latest",
    document={
        "type": "document_base64",
        "document_base64": doc_data
    }
)

# Get full document markdown
full_markdown = "\n\n".join([page.markdown for page in response.pages])
print(full_markdown)
```

### Combining with Chat Models

```python
# Extract then analyze
ocr_response = client.ocr.process(
    model="mistral-ocr-latest",
    document={"type": "document_url", "document_url": "https://example.com/invoice.pdf"}
)

document_text = "\n\n".join([page.markdown for page in ocr_response.pages])

# Use Mistral Large for structured extraction
chat_response = client.chat.complete(
    model="mistral-large-latest",
    messages=[
        {"role": "system", "content": "Extract invoice data as JSON."},
        {"role": "user", "content": document_text}
    ],
    response_format={"type": "json_object"}
)
print(chat_response.choices[0].message.content)
```

### Image Extraction

```python
response = client.ocr.process(
    model="mistral-ocr-latest",
    document={"type": "document_url", "document_url": "https://example.com/report.pdf"},
    include_image_base64=True
)

# Access extracted images
for page in response.pages:
    for image in page.images:
        print(f"Image ID: {image.id}")
        # image.image_base64 contains the base64 data
```

## Performance

| Metric | Typical Value |
|--------|---------------|
| **Latency** | 0.5-2 seconds per page |
| **Throughput** | ~100 pages/minute |
| **Printed Text Accuracy** | 95-98% |
| **Table Extraction** | 88-95% (structure preserved) |
| **Math/LaTeX** | 85-93% accuracy |
| **Markdown Quality** | Excellent heading/list preservation |

Mistral OCR is notably faster than general-purpose VLMs for document processing. Its markdown output quality is among the best available, with clean formatting that requires minimal post-processing.

## Strengths

- Very competitive pricing ($1/1,000 pages)
- Fast processing (0.5-2 seconds per page)
- Clean, well-structured markdown output
- Native PDF support with multi-page processing
- Page-level results for easy chunking and indexing
- LaTeX math formula extraction
- Image extraction from PDFs
- Ideal for RAG pipeline preprocessing
- Simple API with minimal configuration

## Weaknesses

- Markdown-only output (no bounding boxes or coordinates)
- No custom model training
- Newer service with less proven track record than AWS/Azure/Google
- Limited configuration options (no output format flexibility)
- Handwriting support less documented
- No on-premise deployment
- Ecosystem and tooling less mature than major cloud providers
- Limited language-specific documentation

## Best For

- RAG pipeline document preprocessing
- High-volume document-to-markdown conversion
- Cost-sensitive document processing workloads
- Academic paper and technical document parsing
- Documents with math formulas and complex formatting
- Pairing with Mistral chat models for end-to-end workflows

## See Also

- [Google Gemini](google-gemini.md) for Google's multimodal OCR
- [OpenAI](openai.md) for GPT-4o vision-based OCR
- [Anthropic Claude](anthropic-claude.md) for Claude's document understanding
- [Best Low Cost](../../comparisons/best-low-cost.md) for budget OCR solutions

## Sources

- [Mistral OCR Documentation](https://docs.mistral.ai/capabilities/document/)
- [Mistral AI Platform](https://console.mistral.ai/)
- [Mistral OCR Launch Announcement](https://mistral.ai/news/mistral-ocr)
