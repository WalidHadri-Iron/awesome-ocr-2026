# Invoice Extraction

> Automating invoice data extraction using OCR and structured field parsing for accounts payable workflows.

## Overview

Invoice extraction combines OCR with structured data extraction to automatically pull key fields from invoices: vendor name, invoice number, dates, line items, totals, and tax amounts. This is one of the highest-value OCR use cases, as manual invoice processing costs $12-30 per invoice while automated extraction reduces this to $1-3.

Modern invoice extraction uses three approaches: traditional OCR + template matching, cloud APIs with pre-built invoice models, and VLM-based extraction with natural language prompts. The right choice depends on invoice volume, variability, and accuracy requirements.

## Requirements

| Requirement | Typical Specification |
|-------------|----------------------|
| **Input formats** | PDF (scanned/native), email attachments, images |
| **Key fields** | Vendor, invoice #, date, due date, PO #, line items, subtotal, tax, total |
| **Accuracy target** | 95-99% field-level accuracy |
| **Throughput** | 10-10,000+ invoices/day |
| **Validation** | Business rules, duplicate detection, 3-way matching |

## Pipeline Architecture

```
Invoice Extraction Pipeline
=============================

1. Document Intake
   Email → Scanner → Upload → API
        |
        v
2. Classification
   Is this an invoice? → Route to correct extractor
        |
        v
3. OCR + Extraction
   ┌─────────────────────────────────────┐
   │ Option A: Cloud API (Textract,      │
   │   Azure Invoice, Document AI)       │
   │ Option B: VLM (Gemini, Claude)      │
   │ Option C: OCR + Custom extraction   │
   └─────────┬───────────────────────────┘
             |
             v
4. Validation
   Format checks → Business rules → Confidence scoring
        |
        v
5. Human Review (if needed)
   Low confidence → Manual correction → Feedback loop
        |
        v
6. Export
   ERP → Accounting system → Database → Approval workflow
```

## Recommended Tools

| Approach | Tool | Cost | Accuracy | Best For |
|----------|------|------|----------|----------|
| **Cloud API** | [AWS Textract AnalyzeExpense](../models/cloud-apis/aws-textract.md) | $8/1K | 92-97% | AWS-native orgs |
| **Cloud API** | [Azure prebuilt-invoice](../models/cloud-apis/azure-ocr.md) | $10/1K | 93-98% | High accuracy needs |
| **VLM** | [Google Gemini](../models/cloud-apis/google-gemini.md) | ~$2/1K | 90-96% | Variable formats |
| **VLM** | [Claude](../models/cloud-apis/anthropic-claude.md) | ~$6/1K | 92-97% | Complex invoices |
| **Platform** | [Nanonets](../models/cloud-apis/nanonets.md) | $499/mo | 93-98% | End-to-end workflow |
| **Open source** | PaddleOCR + custom | Free | 85-93% | Cost-sensitive |

## Implementation Guide

### Using AWS Textract AnalyzeExpense

```python
import boto3
import json

textract = boto3.client('textract')

def extract_invoice(file_path: str) -> dict:
    """Extract invoice fields using AWS Textract."""
    with open(file_path, 'rb') as f:
        response = textract.analyze_expense(
            Document={'Bytes': f.read()}
        )

    invoice = {}
    for doc in response['ExpenseDocuments']:
        # Summary fields (vendor, dates, totals)
        for field in doc['SummaryFields']:
            label = field.get('LabelDetection', {}).get('Text', '')
            value = field.get('ValueDetection', {}).get('Text', '')
            confidence = field.get('ValueDetection', {}).get('Confidence', 0)
            invoice[label] = {'value': value, 'confidence': confidence}

        # Line items
        items = []
        for group in doc.get('LineItemGroups', []):
            for item in group['LineItems']:
                line = {}
                for field in item['LineItemExpenseFields']:
                    label = field['Type']['Text']
                    value = field['ValueDetection']['Text']
                    line[label] = value
                items.append(line)
        invoice['line_items'] = items

    return invoice
```

### Using VLM (Claude) with Structured Output

```python
import anthropic
import base64
import json

client = anthropic.Anthropic()

def extract_invoice_vlm(file_path: str) -> dict:
    """Extract invoice data using Claude with tool use."""
    with open(file_path, 'rb') as f:
        data = base64.standard_b64encode(f.read()).decode()

    mime = "application/pdf" if file_path.endswith('.pdf') else "image/png"
    doc_type = "document" if mime == "application/pdf" else "image"

    message = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=4096,
        tools=[{
            "name": "extract_invoice",
            "description": "Extract structured invoice data",
            "input_schema": {
                "type": "object",
                "properties": {
                    "vendor_name": {"type": "string"},
                    "invoice_number": {"type": "string"},
                    "invoice_date": {"type": "string"},
                    "due_date": {"type": "string"},
                    "po_number": {"type": "string"},
                    "subtotal": {"type": "number"},
                    "tax": {"type": "number"},
                    "total": {"type": "number"},
                    "currency": {"type": "string"},
                    "line_items": {
                        "type": "array",
                        "items": {
                            "type": "object",
                            "properties": {
                                "description": {"type": "string"},
                                "quantity": {"type": "number"},
                                "unit_price": {"type": "number"},
                                "total": {"type": "number"}
                            }
                        }
                    }
                },
                "required": ["vendor_name", "total"]
            }
        }],
        messages=[{
            "role": "user",
            "content": [
                {"type": doc_type, "source": {
                    "type": "base64", "media_type": mime, "data": data
                }},
                {"type": "text", "text": "Extract all invoice data."}
            ]
        }]
    )

    for block in message.content:
        if block.type == "tool_use":
            return block.input
    return {}
```

### Validation Layer

```python
def validate_invoice(data: dict) -> list[str]:
    """Validate extracted invoice data."""
    errors = []

    # Required fields
    for field in ['vendor_name', 'invoice_number', 'total']:
        if not data.get(field):
            errors.append(f"Missing required field: {field}")

    # Line item total validation
    if data.get('line_items') and data.get('subtotal'):
        line_total = sum(item.get('total', 0) for item in data['line_items'])
        if abs(line_total - data['subtotal']) > 0.01:
            errors.append(f"Line items sum ({line_total}) != subtotal ({data['subtotal']})")

    # Tax + subtotal = total check
    if data.get('subtotal') and data.get('tax') and data.get('total'):
        expected = data['subtotal'] + data['tax']
        if abs(expected - data['total']) > 0.01:
            errors.append(f"Subtotal + tax ({expected}) != total ({data['total']})")

    return errors
```

## Best Practices

### Accuracy
- Use pre-built invoice models (Textract, Azure) for standard invoices
- Use VLMs for unusual or variable invoice formats
- Implement math validation (line items sum to subtotal, subtotal + tax = total)
- Set confidence thresholds and route low-confidence results to human review

### Workflow
- Implement duplicate detection (invoice number + vendor + amount)
- Support 3-way matching (invoice ↔ purchase order ↔ receipt)
- Store original documents alongside extracted data for audit
- Build feedback loops where human corrections improve future accuracy

### Scaling
- Use batch/async APIs for high volume (Textract async, Claude Batch API)
- Implement queuing with priority lanes (urgent vs batch)
- Cache vendor-specific extraction templates
- Monitor accuracy per vendor and flag degradation

## See Also

- [Document OCR](document-ocr.md) for general document processing
- [ID Document OCR](id-document-ocr.md) for identity document extraction
- [AWS Textract](../models/cloud-apis/aws-textract.md) for AnalyzeExpense API details
- [Best for Documents](../comparisons/best-for-documents.md) for model comparison
