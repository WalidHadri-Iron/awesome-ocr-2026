# Anthropic Claude

> Anthropic's Claude model family with advanced vision capabilities for document understanding, PDF processing, and OCR tasks.

| Property | Value |
|----------|-------|
| **Provider** | Anthropic |
| **Service Type** | Multimodal AI API |
| **Current Models** | Claude Opus 4, Claude Sonnet 4, Claude Haiku 3.5 |
| **Release** | March 2024 (Claude 3), 2025 (Claude 4) |
| **Max Image Resolution** | 8000x8000 (auto-resized) |
| **Max Images per Request** | 20 |
| **Context Window** | 200K tokens |
| **Supported Inputs** | Images (JPEG, PNG, WEBP, GIF), PDFs (native) |
| **Free Tier** | None (pay-per-use), free via claude.ai with limits |
| **Documentation** | [Anthropic Docs](https://docs.anthropic.com/en/docs/build-with-claude/vision) |

## Overview

Anthropic's Claude models have strong vision capabilities that make them highly effective for OCR and document understanding tasks. Claude can process images and PDFs natively, extracting text with high accuracy while understanding document structure, context, and semantics. The model excels at tasks that go beyond simple text extraction: interpreting charts, understanding form layouts, reasoning about document content, and extracting structured data.

Claude's PDF support is native and robust. Users can send PDF documents directly to the API, and Claude processes each page as a rendered image while also extracting any embedded text layer. This dual approach (visual + text) provides superior accuracy compared to vision-only processing. Claude handles multi-page PDFs efficiently within its 200K token context window.

Claude Sonnet 4 offers the best balance of accuracy and speed for OCR workloads, while Claude Opus 4 provides the highest accuracy for complex documents requiring deep reasoning. Claude Haiku 3.5 is the budget option for high-volume simple extraction tasks.

## Capabilities

```
Claude OCR Capability Spectrum
================================

Core OCR:
  Document text → Full page extraction from images/PDFs
  Handwriting → Recognition with contextual correction
  Multi-language → Broad language support
  Mixed content → Text + tables + figures simultaneously

Structured Extraction:
  Tables → Markdown, JSON, or CSV output
  Forms → Key-value pair identification
  Invoices → Automated field extraction
  Contracts → Clause identification and extraction

Document Understanding:
  Summarization → Multi-page document condensation
  Q&A → Answer questions about document content
  Classification → Document type identification
  Comparison → Cross-document analysis

Advanced:
  Charts/Graphs → Data point extraction
  Math formulas → LaTeX conversion
  Diagrams → Technical drawing interpretation
  Redaction → Identify sensitive information
  Citations → Page-level source attribution
```

## Key Features

### Native PDF Processing
Send PDFs directly to the API. Claude renders each page and combines visual analysis with any embedded text layer for maximum accuracy. Supports multi-page PDFs with cross-page context awareness. Each page counts as a separate image in token accounting.

### Extended Thinking
Claude's extended thinking capability (available in Claude 3.5 Sonnet and Claude 4 models) allows the model to reason step-by-step through complex documents, improving accuracy on ambiguous handwriting, damaged text, and documents requiring contextual inference.

### Structured Output with Tool Use
Use Claude's tool use (function calling) to enforce structured output schemas. Define extraction fields as tool parameters, and Claude returns validated structured data that matches the schema.

### Batch API
The Batch API processes large volumes of documents at 50% reduced cost with 24-hour turnaround. Ideal for large-scale document digitization projects where real-time processing isn't required.

### Citations
Claude can provide page-level citations when extracting information from multi-page PDFs, enabling traceability of extracted data back to source pages.

### Vision with Bounding Boxes
Claude can describe spatial locations of text and elements in documents, though it provides approximate coordinates rather than pixel-precise bounding boxes.

## Pricing

| Model | Input (per 1M tokens) | Output (per 1M tokens) |
|-------|----------------------|------------------------|
| **Claude Opus 4** | $15.00 | $75.00 |
| **Claude Sonnet 4** | $3.00 | $15.00 |
| **Claude Haiku 3.5** | $0.80 | $4.00 |

PDF and image token costs:
- Each PDF page: ~1,600 tokens (standard) to ~4,000 tokens (complex)
- Each image: 1,334-6,400 tokens depending on size

Estimated per-page costs:
- Claude Haiku 3.5: ~$0.002 per page ($2 per 1,000 pages)
- Claude Sonnet 4: ~$0.006 per page ($6 per 1,000 pages)
- Claude Opus 4: ~$0.030 per page ($30 per 1,000 pages)

Batch API: 50% discount on all models.

## Quick Start

```python
import anthropic
import base64

client = anthropic.Anthropic()

# OCR from a local image
with open("document.png", "rb") as f:
    image_data = base64.standard_b64encode(f.read()).decode("utf-8")

message = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=4096,
    messages=[
        {
            "role": "user",
            "content": [
                {
                    "type": "image",
                    "source": {
                        "type": "base64",
                        "media_type": "image/png",
                        "data": image_data,
                    },
                },
                {
                    "type": "text",
                    "text": "Extract all text from this document. "
                            "Preserve the original structure and formatting."
                }
            ],
        }
    ],
)
print(message.content[0].text)
```

### PDF Processing

```python
import base64

# Native PDF support
with open("report.pdf", "rb") as f:
    pdf_data = base64.standard_b64encode(f.read()).decode("utf-8")

message = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=8192,
    messages=[
        {
            "role": "user",
            "content": [
                {
                    "type": "document",
                    "source": {
                        "type": "base64",
                        "media_type": "application/pdf",
                        "data": pdf_data,
                    },
                },
                {
                    "type": "text",
                    "text": "Extract all text from this PDF, maintaining "
                            "structure with markdown formatting."
                }
            ],
        }
    ],
)
```

### Structured Extraction with Tool Use

```python
message = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=4096,
    tools=[
        {
            "name": "extract_invoice",
            "description": "Extract structured data from an invoice",
            "input_schema": {
                "type": "object",
                "properties": {
                    "vendor_name": {"type": "string"},
                    "invoice_number": {"type": "string"},
                    "date": {"type": "string"},
                    "total_amount": {"type": "number"},
                    "line_items": {
                        "type": "array",
                        "items": {
                            "type": "object",
                            "properties": {
                                "description": {"type": "string"},
                                "amount": {"type": "number"}
                            }
                        }
                    }
                },
                "required": ["vendor_name", "total_amount"]
            }
        }
    ],
    messages=[{
        "role": "user",
        "content": [
            {"type": "image", "source": {"type": "base64", "media_type": "image/png", "data": image_data}},
            {"type": "text", "text": "Extract the invoice data using the extract_invoice tool."}
        ]
    }]
)
```

## Performance

| Task | Claude Sonnet 4 | Claude Haiku 3.5 |
|------|-----------------|-------------------|
| **Clean Document OCR** | 96-99% accuracy | 92-96% accuracy |
| **Handwriting** | 88-95% | 80-88% |
| **Table Extraction** | 90-96% | 85-92% |
| **OCRBench Score** | ~880 | ~780 |
| **Latency (single page)** | 2-5 seconds | 1-2 seconds |

Claude excels at document understanding tasks requiring reasoning. Its PDF processing is particularly strong due to the dual visual + text layer approach.

## Strengths

- Native PDF support with dual visual + text processing
- Strong document understanding and reasoning capabilities
- Extended thinking for complex document analysis
- Tool use for reliable structured extraction
- Batch API at 50% discount for high-volume processing
- 200K context window for large multi-page documents
- Citations for source traceability in multi-page PDFs
- Consistent, well-structured output formatting

## Weaknesses

- No pixel-precise bounding box coordinates
- Non-deterministic output across requests
- Higher cost than dedicated OCR APIs for simple text extraction
- 20 image limit per request constrains very large documents
- No free API tier (only free via claude.ai with rate limits)
- May occasionally miss small text or watermarks
- Opus pricing prohibitive for high-volume OCR

## Best For

- Document understanding requiring reasoning and context
- PDF processing with native multi-page support
- Structured data extraction from complex documents
- Combined OCR + analysis workflows
- Batch document processing at scale (via Batch API)
- Multi-lingual document processing

## See Also

- [OpenAI](openai.md) for GPT-4o vision-based OCR
- [Google Gemini](google-gemini.md) for Gemini's multimodal OCR
- [Mistral OCR](mistral-ocr.md) for dedicated cost-effective OCR
- [VLM-Based Models Overview](../vlm-based/general-purpose/overview.md) for VLM OCR landscape

## Sources

- [Anthropic Vision Documentation](https://docs.anthropic.com/en/docs/build-with-claude/vision)
- [Anthropic PDF Support](https://docs.anthropic.com/en/docs/build-with-claude/pdf-support)
- [Anthropic API Pricing](https://www.anthropic.com/pricing)
