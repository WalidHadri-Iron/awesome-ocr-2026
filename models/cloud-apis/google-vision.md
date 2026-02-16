# Google Cloud Vision OCR

> Google Cloud's OCR service offering text detection in images and full document text extraction with broad language support.

| Property | Value |
|----------|-------|
| **Provider** | Google Cloud Platform |
| **Service Type** | Managed Cloud API |
| **Release** | 2016 (GA) |
| **API Versions** | Vision API v1, Document AI (v1) |
| **Supported Formats** | PDF, JPEG, PNG, GIF, BMP, WEBP, TIFF, ICO |
| **Max File Size** | 20 MB (sync), 2 GB (async/Document AI) |
| **Max Pages** | 5 (sync), 2,000 (async batch) |
| **Languages** | 100+ languages (printed text) |
| **Free Tier** | 1,000 units/month (Vision API) |
| **Documentation** | [Cloud Vision Docs](https://cloud.google.com/vision/docs) |

## Overview

Google Cloud offers two complementary OCR services: the **Vision API** for general-purpose text detection in images, and **Document AI** for structured document processing. The Vision API is one of the oldest cloud OCR services, launched in 2016, and remains popular for its simplicity, broad language support, and competitive pricing.

The Vision API provides two OCR modes: `TEXT_DETECTION` for short text in images (signs, labels, scene text) and `DOCUMENT_TEXT_DETECTION` for dense document pages. The latter uses a more sophisticated model optimized for paragraphs, columns, and full pages, returning structured results with page, block, paragraph, word, and symbol hierarchies.

Document AI extends beyond basic OCR with specialized processors for invoices, receipts, contracts, lending documents, procurement, and identity verification. It also supports custom document extractors trained through a web-based labeling interface, similar to Azure's Document Intelligence Studio. Document AI is positioned as Google's enterprise document processing platform.

## Architecture

```
Google Cloud OCR Services
==========================

Vision API (general-purpose):
┌─────────────────────────────────────┐
│ TEXT_DETECTION                      │
│  → Scene text, signs, short text   │
│  → Returns words + bounding boxes  │
│                                     │
│ DOCUMENT_TEXT_DETECTION             │
│  → Dense document pages            │
│  → Returns page/block/paragraph/   │
│    word/symbol hierarchy           │
└─────────────────────────────────────┘

Document AI (enterprise):
┌─────────────────────────────────────┐
│ OCR Processor      → Raw text       │
│ Layout Parser      → Structure      │
│ Form Parser        → Key-value      │
│ Invoice Parser     → Invoice fields │
│ Receipt Parser     → Receipt fields │
│ Identity Parser    → ID documents   │
│ Custom Extractor   → Your schema    │
│ Custom Classifier  → Doc sorting    │
│ Summarizer         → AI summaries   │
└─────────────────────────────────────┘
```

## Key Features

### Vision API: TEXT_DETECTION
Optimized for short text in natural scenes. Detects text in signs, product labels, license plates, and other real-world images. Returns detected text with language hints, bounding polygons, and confidence scores.

### Vision API: DOCUMENT_TEXT_DETECTION
Full-page OCR with structural understanding. Returns a hierarchical breakdown: pages contain blocks, blocks contain paragraphs, paragraphs contain words, words contain symbols. Each level includes bounding boxes and detected language.

### Document AI: OCR Processor
Enhanced OCR engine with better accuracy on complex documents. Supports quality detection (blur, darkness assessment), language hints, and premium features like math formula OCR and checkbox detection.

### Document AI: Layout Parser
Extracts document structure including headings, tables, figures, lists, and reading order. Returns a structured document representation suitable for downstream NLP or RAG pipelines.

### Document AI: Specialized Processors
Pre-trained processors for common document types extract normalized fields. The invoice processor returns vendor, dates, line items, totals, and tax amounts. The identity processor handles passports and driver's licenses from 200+ countries.

### Document AI: Custom Processors
Train custom extraction models using a web-based labeling interface. Supports both template-based extraction (for fixed-layout forms) and generative extraction (for variable layouts). Minimum 10 labeled documents required.

### Batch Processing
The async batch API processes up to 2,000 pages per request, reading from and writing to Google Cloud Storage. Supports progress tracking and webhook notifications.

## Pricing

### Vision API

| Feature | Price per 1,000 Units |
|---------|----------------------|
| **TEXT_DETECTION** | $1.50 |
| **DOCUMENT_TEXT_DETECTION** | $1.50 |
| **Batch (1,001-5M units/month)** | $1.50 |
| **Batch (5M+ units/month)** | $0.60 |

Free tier: 1,000 units/month.

### Document AI

| Processor | Price per Page |
|-----------|---------------|
| **OCR** | $1.50 per 1,000 pages |
| **Layout Parser** | $10 per 1,000 pages |
| **Invoice / Receipt Parser** | $30 per 1,000 pages |
| **Custom Extractor** | $32 per 1,000 pages |
| **Custom Classifier** | $10 per 1,000 pages |

Free tier: 500 pages/month for most processors.

## Quick Start

### Vision API

```python
from google.cloud import vision

client = vision.ImageAnnotatorClient()

# OCR on a local image
with open('document.png', 'rb') as f:
    image = vision.Image(content=f.read())

response = client.document_text_detection(image=image)
document = response.full_text_annotation

# Full text
print(document.text)

# Structured extraction
for page in document.pages:
    for block in page.blocks:
        for paragraph in block.paragraphs:
            para_text = ''.join([
                ''.join([symbol.text for symbol in word.symbols])
                + ' ' for word in paragraph.words
            ])
            print(f"Paragraph: {para_text.strip()}")
```

### Document AI

```python
from google.cloud import documentai_v1 as documentai

client = documentai.DocumentProcessorServiceClient()

# Process with OCR processor
processor_name = "projects/{project}/locations/{location}/processors/{processor_id}"

with open("invoice.pdf", "rb") as f:
    raw_document = documentai.RawDocument(
        content=f.read(),
        mime_type="application/pdf"
    )

request = documentai.ProcessRequest(
    name=processor_name,
    raw_document=raw_document
)

result = client.process_document(request=request)
document = result.document

print(f"Full text: {document.text[:200]}...")

# Extract entities (for specialized processors)
for entity in document.entities:
    print(f"{entity.type_}: {entity.mention_text} "
          f"(confidence: {entity.confidence:.2f})")
```

## Performance

| Metric | Typical Value |
|--------|---------------|
| **Vision API Latency** | 1-3 seconds per image |
| **Document AI Latency** | 2-6 seconds per page |
| **Printed Text Accuracy** | 95-99% |
| **Scene Text Accuracy** | 90-96% |
| **Handwriting Accuracy** | 85-92% |
| **Table Extraction (Document AI)** | 85-93% F1 |

Google Vision performs particularly well on multi-language documents and scene text. Document AI provides higher accuracy for structured documents compared to the base Vision API.

## Strengths

- Broad language support (100+ languages)
- Two-tier offering: simple Vision API and enterprise Document AI
- Competitive pricing with volume discounts
- Strong scene text detection
- Document AI custom processors for domain-specific extraction
- Integration with Google Cloud ecosystem (GCS, BigQuery, Vertex AI)
- Layout Parser for RAG-ready document structure

## Weaknesses

- Handwriting recognition weaker than Azure
- Vision API limited to 5 pages per sync request
- Document AI only available in limited regions (US, EU)
- Custom processor training less mature than Azure's
- No on-premise deployment option for Vision API
- Two separate products (Vision API vs Document AI) can be confusing

## Best For

- Multi-language OCR (100+ languages with strong quality)
- Scene text detection in natural images
- Google Cloud native organizations
- Mixed workloads combining image and document OCR
- RAG pipelines needing structured document parsing (Layout Parser)
- High-volume batch processing with volume discounts

## See Also

- [Google Gemini](google-gemini.md) for Google's VLM-based OCR approach
- [AWS Textract](aws-textract.md) for Amazon's document analysis service
- [Azure OCR](azure-ocr.md) for Microsoft's document intelligence platform
- [Cloud APIs Overview](README.md) for comparison of all cloud OCR services

## Sources

- [Cloud Vision API Documentation](https://cloud.google.com/vision/docs)
- [Document AI Documentation](https://cloud.google.com/document-ai/docs)
- [Cloud Vision Pricing](https://cloud.google.com/vision/pricing)
- [Document AI Pricing](https://cloud.google.com/document-ai/pricing)
