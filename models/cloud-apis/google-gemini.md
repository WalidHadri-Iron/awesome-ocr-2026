# Google Gemini

> Google's multimodal AI model family with native vision capabilities for document understanding and OCR tasks.

| Property | Value |
|----------|-------|
| **Provider** | Google (DeepMind) |
| **Service Type** | Multimodal AI API |
| **Release** | December 2023 (1.0), February 2024 (1.5), December 2024 (2.0) |
| **Current Models** | Gemini 2.0 Flash, 2.5 Pro, 2.5 Flash |
| **Max Image Resolution** | No fixed limit (auto-tiled) |
| **Max Pages per Request** | ~1,000+ (via PDF upload) |
| **Context Window** | 1M tokens (Pro), 1M tokens (Flash) |
| **Supported Inputs** | Images (JPEG, PNG, WEBP, GIF), PDFs, video |
| **Free Tier** | 15 RPM, 1,500 RPD (Gemini API) |
| **Documentation** | [Gemini API Docs](https://ai.google.dev/gemini-api/docs) |

## Overview

Google Gemini is a family of multimodal AI models that process text, images, audio, and video natively. For OCR tasks, Gemini models accept document images or PDFs directly and extract text through their vision capabilities, combining OCR with deep document understanding. Unlike traditional OCR APIs that return raw text and coordinates, Gemini understands document semantics and can extract, summarize, translate, and answer questions about document content.

Gemini 2.0 Flash is the current workhorse model for OCR workloads, offering fast inference at low cost with strong accuracy on document text. Gemini 2.5 Pro provides the highest accuracy for complex documents requiring reasoning (charts, financial statements, multi-page analysis). The 1M token context window allows processing of very large documents in a single request.

Gemini's native PDF support is particularly notable: users can upload PDFs directly (up to 1,000+ pages), and the model processes them natively without client-side conversion. This simplifies pipelines significantly compared to image-per-page approaches used by other VLMs.

## Capabilities

```
Gemini OCR Capability Spectrum
===============================

Basic OCR:
  Text extraction → Full page OCR from images/PDFs
  Handwriting → Recognition with contextual understanding
  Multi-language → 100+ languages supported natively

Structured Extraction:
  Tables → Markdown or JSON table output
  Forms → Key-value pair extraction
  Lists → Hierarchical list parsing

Document Understanding:
  Summarization → Condense multi-page documents
  Q&A → Answer specific questions about content
  Classification → Categorize document types
  Translation → Extract and translate simultaneously

Advanced:
  Charts/Graphs → Data extraction from visualizations
  Math/Formulas → LaTeX output from equations
  Comparison → Cross-document analysis
  Reasoning → Multi-step inference over document content
```

## Key Features

### Native PDF Processing
Upload PDFs directly to the API without preprocessing. Gemini processes each page natively, maintaining cross-page context. Supports both scanned (image-based) and native (text-based) PDFs.

### Flexible Output Formats
Unlike traditional OCR APIs that return fixed schemas, Gemini output is prompt-controlled. Request plain text, markdown, JSON, structured key-value pairs, or any custom format through natural language instructions.

### Multi-Document Analysis
Process multiple documents in a single request and perform cross-document tasks: compare invoices, consolidate data from multiple forms, or verify consistency across related documents.

### Structured Output Mode
Use JSON schema mode to enforce structured output. Define an extraction schema and Gemini returns validated JSON matching the schema, enabling reliable pipeline integration.

### Grounding with Bounding Boxes
Gemini 2.0+ can return bounding box coordinates for extracted text, enabling spatial awareness similar to traditional OCR APIs. Useful for highlighting or redacting specific content.

## Model Comparison for OCR

| Model | Speed | Accuracy | Cost | Best For |
|-------|-------|----------|------|----------|
| **Gemini 2.5 Flash** | Fast | High | Low | High-volume document OCR |
| **Gemini 2.5 Pro** | Moderate | Highest | High | Complex documents, reasoning |
| **Gemini 2.0 Flash** | Fastest | Good | Lowest | Simple text extraction |

## Pricing

| Model | Input (per 1M tokens) | Output (per 1M tokens) |
|-------|----------------------|------------------------|
| **Gemini 2.5 Flash** | $0.15 | $0.60 |
| **Gemini 2.5 Pro** | $1.25 | $10.00 |
| **Gemini 2.0 Flash** | $0.10 | $0.40 |

A typical document page consumes 250-700 tokens as an image. For a 10-page PDF:
- Gemini 2.0 Flash: ~$0.001 (roughly $1 per 1,000 pages)
- Gemini 2.5 Pro: ~$0.01 (roughly $10 per 1,000 pages)

Free tier available via Google AI Studio with rate limits (15 RPM, 1,500 requests/day).

## Quick Start

```python
import google.generativeai as genai

genai.configure(api_key="YOUR_API_KEY")

model = genai.GenerativeModel("gemini-2.5-flash")

# OCR from an image
image = genai.upload_file("document.png")
response = model.generate_content([
    "Extract all text from this document image. "
    "Preserve the original formatting and structure.",
    image
])
print(response.text)

# Structured extraction from PDF
pdf = genai.upload_file("invoice.pdf")
response = model.generate_content([
    "Extract the following fields from this invoice as JSON: "
    "vendor_name, invoice_number, date, line_items (description, "
    "quantity, unit_price, total), subtotal, tax, grand_total.",
    pdf
])
print(response.text)

# Multi-page document analysis
large_pdf = genai.upload_file("report.pdf")
response = model.generate_content([
    "Extract all text from this document, maintaining the structure "
    "with markdown headings and tables.",
    large_pdf
])
print(response.text)
```

### With Structured Output

```python
import json

response = model.generate_content(
    ["Extract invoice data as JSON.", pdf],
    generation_config=genai.GenerationConfig(
        response_mime_type="application/json",
        response_schema={
            "type": "object",
            "properties": {
                "vendor": {"type": "string"},
                "total": {"type": "number"},
                "date": {"type": "string"},
                "items": {
                    "type": "array",
                    "items": {
                        "type": "object",
                        "properties": {
                            "description": {"type": "string"},
                            "amount": {"type": "number"}
                        }
                    }
                }
            }
        }
    )
)
data = json.loads(response.text)
```

## Performance

| Task | Gemini 2.5 Flash | Gemini 2.5 Pro |
|------|------------------|----------------|
| **Clean Document OCR** | 95-98% accuracy | 97-99% accuracy |
| **Handwriting** | 85-92% | 90-95% |
| **Table Extraction** | 88-94% | 92-97% |
| **OCRBench Score** | ~850 | ~900 |
| **Latency (single page)** | 1-3 seconds | 3-8 seconds |

Gemini excels at document understanding tasks where context matters. For pure text extraction accuracy on clean documents, traditional OCR APIs may match or exceed Gemini, but for understanding, reasoning, and flexible extraction, Gemini provides clear advantages.

## Strengths

- Native PDF support (upload directly, no preprocessing)
- Massive context window (1M tokens) for large documents
- Flexible output formats via prompting (no fixed schema)
- Combined OCR + understanding in one API call
- Structured output mode for reliable JSON extraction
- Multi-document analysis in a single request
- Competitive pricing, especially Gemini 2.0 Flash
- Free tier for prototyping

## Weaknesses

- No bounding box coordinates by default (must specifically request)
- Non-deterministic output (may vary between calls)
- Latency higher than specialized OCR APIs for simple text extraction
- Token-based pricing can be unpredictable for image-heavy documents
- May hallucinate or miss text in poor-quality scans
- Not suitable for workflows requiring pixel-precise text localization
- Rate limits on free tier can restrict development

## Best For

- Document understanding beyond raw text extraction
- Flexible extraction where output format varies by use case
- Multi-page document analysis requiring cross-page context
- Rapid prototyping of document processing pipelines
- Combined OCR + summarization + translation workflows
- Processing documents with mixed content (text, tables, charts, images)

## See Also

- [Google Vision](google-vision.md) for traditional OCR API with bounding boxes
- [OpenAI](openai.md) for GPT-4o vision-based OCR
- [Anthropic Claude](anthropic-claude.md) for Claude's document understanding
- [VLM-Based Models Overview](../vlm-based/general-purpose/overview.md) for VLM OCR landscape

## Sources

- [Gemini API Documentation](https://ai.google.dev/gemini-api/docs)
- [Gemini API Pricing](https://ai.google.dev/pricing)
- [Google AI Studio](https://aistudio.google.com/)
