# Azure AI Document Intelligence

> Microsoft's comprehensive document analysis platform combining OCR, layout analysis, and custom model training for enterprise document processing.

| Property | Value |
|----------|-------|
| **Provider** | Microsoft Azure |
| **Service Type** | Managed Cloud API |
| **Previous Names** | Azure Form Recognizer, Azure Computer Vision OCR |
| **Release** | 2019 (Form Recognizer), 2023 (rebranded to Document Intelligence) |
| **Current Version** | v4.0 (2024-11-30 GA) |
| **Supported Formats** | PDF, JPEG, PNG, BMP, TIFF, HEIF, DOCX, XLSX, PPTX, HTML |
| **Max Document Size** | 500 MB |
| **Max Pages** | 2,000 per request |
| **Languages** | 300+ languages (print), 100+ (handwriting) |
| **Free Tier** | 500 pages/month |
| **Documentation** | [Azure Doc Intelligence Docs](https://learn.microsoft.com/azure/ai-services/document-intelligence/) |

## Overview

Azure AI Document Intelligence (formerly Azure Form Recognizer) is Microsoft's most comprehensive document analysis platform. It unifies OCR, layout analysis, and structured extraction into a single service with both prebuilt and custom models. The service stands out for its breadth: it supports 300+ languages for printed text, has the strongest handwriting recognition among cloud providers, and offers custom model training for domain-specific documents.

The platform provides prebuilt models for common document types (invoices, receipts, ID documents, tax forms, health insurance cards, bank statements) that work out of the box. For specialized documents, the custom model training capability allows organizations to label their own documents and train extraction models without ML expertise using the Document Intelligence Studio, a web-based annotation and training interface.

Azure's OCR engine has evolved significantly from its Computer Vision OCR origins. The current v4.0 API uses Microsoft's latest neural OCR engine with improved accuracy on handwriting, rotated text, and low-quality scans. It also introduced add-on capabilities like formula extraction, font property detection, and barcode reading.

## Model Architecture

```
Azure Document Intelligence Model Hierarchy
=============================================

Prebuilt Models (no training needed):
┌────────────────────────────────────────────┐
│ prebuilt-read          → OCR + handwriting │
│ prebuilt-layout        → Tables + figures  │
│ prebuilt-invoice       → Invoice fields    │
│ prebuilt-receipt       → Receipt fields    │
│ prebuilt-idDocument    → IDs + passports   │
│ prebuilt-tax.us.*      → US tax forms      │
│ prebuilt-bankStatement → Bank statements   │
│ prebuilt-healthInsurance → Insurance cards  │
│ prebuilt-contract      → Contract clauses  │
└────────────────────────────────────────────┘

Custom Models (trained on your data):
┌────────────────────────────────────────────┐
│ Custom extraction → Key-value + tables     │
│ Custom classification → Document sorting   │
│ Custom generative → GPT-powered extraction │
│ Composed models → Multi-type pipelines     │
└────────────────────────────────────────────┘
```

## Key Features

### Read API (prebuilt-read)
High-quality OCR supporting 300+ printed languages and 100+ handwritten languages. Returns text at page, line, and word levels with bounding polygons and confidence scores. Includes language detection and reading order analysis.

### Layout Analysis (prebuilt-layout)
Extracts document structure including paragraphs, tables, figures, selection marks (checkboxes), headers, footers, and page numbers. Tables include row/column spans and header detection. Figures are identified with their captions.

### Add-on Capabilities (v4.0)
- **Formula extraction**: Detects and converts mathematical formulas to LaTeX
- **Font properties**: Returns font name, size, weight, color, and style for each span
- **Barcode extraction**: Reads QR codes, Code 128, Code 39, and other barcode formats
- **High-resolution mode**: Processes images at higher DPI for small text
- **Query fields**: Ask natural language questions about document content

### Custom Models
Three types of custom models:
- **Custom extraction**: Label fields on sample documents (minimum 5), train a model to extract those fields from similar documents
- **Custom classification**: Train a model to sort documents by type (minimum 5 per class)
- **Custom generative**: Uses Azure OpenAI under the hood for flexible extraction with minimal training data

### Composed Models
Chain multiple custom models together. A classifier model routes incoming documents to the appropriate extraction model, enabling single-endpoint processing for mixed document types.

## Pricing

| Model | Price per Page |
|-------|---------------|
| **Read (OCR)** | $1.50 per 1,000 pages |
| **Layout** | $10.00 per 1,000 pages |
| **Prebuilt (invoice, receipt, etc.)** | $10.00 per 1,000 pages |
| **Custom extraction** | $24.00 per 1,000 pages |
| **Custom classification** | $10.00 per 1,000 pages |
| **Add-on features** | $5.50 per 1,000 pages each |
| **Custom model training** | Free (included) |

Free tier: 500 pages/month for prebuilt models. Commitment-based pricing offers significant discounts for high-volume usage.

## Quick Start

```python
from azure.ai.documentintelligence import DocumentIntelligenceClient
from azure.core.credentials import AzureKeyCredential

# Initialize client
client = DocumentIntelligenceClient(
    endpoint="https://<resource>.cognitiveservices.azure.com/",
    credential=AzureKeyCredential("<api-key>")
)

# Analyze a document with the layout model
with open("document.pdf", "rb") as f:
    poller = client.begin_analyze_document(
        "prebuilt-layout",
        body=f,
        content_type="application/pdf"
    )
result = poller.result()

# Extract text
for page in result.pages:
    for line in page.lines:
        print(f"Line: {line.content}")
        print(f"  Bounding box: {line.polygon}")

# Extract tables
for table in result.tables:
    print(f"Table: {table.row_count} rows x {table.column_count} cols")
    for cell in table.cells:
        print(f"  [{cell.row_index},{cell.column_index}]: {cell.content}")

# Analyze an invoice
with open("invoice.pdf", "rb") as f:
    poller = client.begin_analyze_document("prebuilt-invoice", body=f)
result = poller.result()

for doc in result.documents:
    print(f"Vendor: {doc.fields.get('VendorName', {}).get('content')}")
    print(f"Total: {doc.fields.get('InvoiceTotal', {}).get('content')}")
```

## Performance

| Metric | Typical Value |
|--------|---------------|
| **Read Latency** | 1-5 seconds per page |
| **Layout Latency** | 2-8 seconds per page |
| **Printed Text Accuracy** | 96-99% |
| **Handwriting Accuracy** | 90-96% (best among cloud providers) |
| **Table Extraction** | 88-95% F1 |
| **Invoice Field Extraction** | 92-98% accuracy |

Azure's handwriting recognition is notably stronger than AWS Textract and Google Vision, making it the preferred choice for documents with mixed printed and handwritten content.

## Strengths

- Best-in-class handwriting recognition (100+ languages)
- Broadest language support (300+ printed languages)
- Custom model training without ML expertise via Document Intelligence Studio
- Composed models for multi-document-type workflows
- Add-on features (formulas, fonts, barcodes) in a single API
- Supports widest range of input formats (including DOCX, XLSX, PPTX)
- On-premise deployment via Docker containers (disconnected mode)

## Weaknesses

- Complex pricing structure with add-on fees
- Custom model training requires careful document labeling
- Higher latency compared to simpler OCR APIs
- API versioning can be confusing (multiple deprecated versions)
- Document Intelligence Studio occasionally slow for large annotation projects
- Custom generative model requires Azure OpenAI access

## Best For

- Enterprises needing handwriting recognition
- Multi-language document processing (300+ languages)
- Organizations requiring custom extraction models
- Mixed document workflows (classify and extract in one pipeline)
- Healthcare and government forms with handwritten fields
- Microsoft ecosystem organizations (Azure, Office 365 integration)

## See Also

- [AWS Textract](aws-textract.md) for Amazon's document analysis service
- [Google Vision](google-vision.md) for Google's OCR API
- [Best for Documents](../../comparisons/best-for-documents.md) for document OCR comparison
- [Best for Handwriting](../../comparisons/best-for-handwriting.md) for handwriting OCR comparison

## Sources

- [Azure Document Intelligence Documentation](https://learn.microsoft.com/azure/ai-services/document-intelligence/)
- [Azure Document Intelligence Pricing](https://azure.microsoft.com/pricing/details/ai-document-intelligence/)
- [Azure Document Intelligence REST API](https://learn.microsoft.com/rest/api/aiservices/document-intelligence)
