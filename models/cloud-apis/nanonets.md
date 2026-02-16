# Nanonets

> AI-powered intelligent document processing platform with automated OCR pipelines, custom model training, and workflow automation.

| Property | Value |
|----------|-------|
| **Provider** | Nanonets (NanoNets Inc.) |
| **Service Type** | IDP Platform + OCR API |
| **Founded** | 2016 |
| **Headquarters** | San Francisco, CA |
| **Supported Formats** | PDF, JPEG, PNG, TIFF, BMP |
| **Deployment** | Cloud (primary), on-premises available |
| **Free Tier** | 500 pages/month (free plan) |
| **Custom Models** | Yes (train with labeled examples) |
| **Integrations** | Zapier, Google Sheets, QuickBooks, Xero, SAP |
| **Documentation** | [Nanonets API Docs](https://nanonets.com/documentation/) |

## Overview

Nanonets is an intelligent document processing (IDP) platform that combines OCR with machine learning-based extraction and workflow automation. Unlike raw OCR APIs that return text and coordinates, Nanonets provides a complete document processing pipeline: upload documents, extract structured data, validate results, and export to downstream systems.

The platform is designed for business users who need to automate document workflows without deep technical expertise. Its web-based interface allows users to define extraction fields, label training documents, train custom models, and set up automated processing rules. For developers, a REST API and Python SDK provide programmatic access to all capabilities.

Nanonets differentiates itself through ease of use and workflow integration. The platform includes pre-built models for common document types (invoices, receipts, purchase orders, bank statements) and offers a human-in-the-loop review interface for handling low-confidence extractions. This combination of AI extraction with human validation makes it practical for production workflows where 100% accuracy is required.

## Architecture

```
Nanonets Document Processing Pipeline
=======================================

Input Sources:
  Email → Watch folders → API upload → Web upload
       |
       v
┌──────────────────────────────────┐
│ Document Classification          │
│  → Route to correct model        │
│  → Auto-detect document type     │
└──────────┬───────────────────────┘
           |
           v
┌──────────────────────────────────┐
│ OCR + Field Extraction           │
│  → Pre-built or custom models    │
│  → Table extraction              │
│  → Key-value pair detection      │
│  → Line item parsing             │
└──────────┬───────────────────────┘
           |
           v
┌──────────────────────────────────┐
│ Validation + Review              │
│  → Confidence thresholds         │
│  → Business rules                │
│  → Human review queue            │
│  → Auto-approve high confidence  │
└──────────┬───────────────────────┘
           |
           v
Output Destinations:
  API → Webhooks → Google Sheets → ERP → Database
```

## Key Features

### Pre-Built Models
Out-of-the-box models for common document types:
- **Invoices**: Vendor, dates, line items, totals, tax
- **Receipts**: Merchant, amounts, dates, payment method
- **Purchase Orders**: PO numbers, items, quantities, prices
- **Bank Statements**: Transactions, balances, account details
- **ID Documents**: Name, DOB, document number, expiration

### Custom Model Training
Train extraction models on custom document types through the web interface:
1. Upload 50-100 sample documents
2. Label fields using the visual annotation tool
3. Train the model (automatic, typically 15-30 minutes)
4. Test and iterate on accuracy
5. Deploy to production

### Table and Line Item Extraction
Specialized table extraction that handles multi-page tables, nested tables, and tables with irregular formatting. Line item extraction is particularly strong for invoices and purchase orders, parsing description, quantity, unit price, and total for each item.

### Human-in-the-Loop Review
Built-in review interface for handling low-confidence extractions:
- Configurable confidence thresholds (auto-approve above threshold)
- Web-based review UI for human reviewers
- Corrections feed back to improve the model over time
- Audit trail for compliance

### Workflow Automation
Automate end-to-end document processing:
- **Email ingestion**: Watch email inboxes for document attachments
- **Approval workflows**: Multi-step approval chains
- **Data export**: Push to Google Sheets, QuickBooks, Xero, SAP, or custom webhooks
- **Conditional routing**: Different processing based on document type or content

### Nanonets OCR Model
Nanonets also released an open-source OCR-specialized VLM model (Nanonets-OCR-s) for developers who want to self-host. See [Nanonets OCR (VLM)](../vlm-based/ocr-specialized/nanonets-ocr.md) for details on the open model.

## Pricing

| Plan | Price | Pages/Month | Features |
|------|-------|-------------|----------|
| **Free** | $0 | 500 | Pre-built models, API access |
| **Pro** | $499/month | 5,000 | Custom models, integrations |
| **Enterprise** | Custom | Unlimited | On-premises, SLA, dedicated support |

Additional pages beyond plan limits are charged per page (rates vary by plan). Custom model training is included in Pro and Enterprise plans.

## Quick Start

```python
import requests

# Nanonets API
API_KEY = "YOUR_API_KEY"
MODEL_ID = "YOUR_MODEL_ID"

# Upload and extract from a document
url = f"https://app.nanonets.com/api/v2/OCR/Model/{MODEL_ID}/LabelFile/"

with open("invoice.pdf", "rb") as f:
    response = requests.post(
        url,
        auth=requests.auth.HTTPBasicAuth(API_KEY, ""),
        files={"file": ("invoice.pdf", f, "application/pdf")}
    )

result = response.json()

# Extract predicted fields
for prediction in result["result"]:
    for field in prediction["prediction"]:
        print(f"{field['label']}: {field['ocr_text']}")
        print(f"  Confidence: {field['score']:.2f}")
```

### Python SDK

```python
from nanonets import NANONETSOCR

model = NANONETSOCR()
model.set_token("YOUR_API_KEY")

# Use a pre-built model
response = model.convert_to_prediction(
    "invoice.pdf",
    model_id="YOUR_MODEL_ID"
)

# Access structured results
for page in response["result"]:
    for field in page["prediction"]:
        print(f"{field['label']}: {field['ocr_text']}")
```

## Performance

| Metric | Typical Value |
|--------|---------------|
| **Processing Latency** | 2-5 seconds per page |
| **Pre-built Model Accuracy** | 90-96% (field-level) |
| **Custom Model Accuracy** | 93-98% (after training) |
| **Table Extraction** | 85-94% |
| **Throughput** | ~30 pages/minute |

Accuracy improves significantly with custom training. The human-in-the-loop feedback mechanism enables models to improve continuously in production.

## Strengths

- Complete IDP platform (not just OCR API)
- Easy custom model training via web interface
- Human-in-the-loop review for production accuracy
- Pre-built models for common document types
- Rich integration ecosystem (Zapier, ERP, accounting)
- Free tier (500 pages/month) for getting started
- Email ingestion for automated document capture
- Corrections improve model over time (active learning)

## Weaknesses

- Less accurate than major cloud providers for raw OCR
- Custom models require 50-100 labeled samples
- Pro plan pricing ($499/month) high for low-volume use
- Limited language support compared to ABBYY or Azure
- On-premises deployment only for Enterprise tier
- Platform lock-in (extraction logic tied to Nanonets)
- API documentation could be more comprehensive
- No desktop or mobile SDK

## Best For

- Small-to-medium businesses automating invoice processing
- Accounts payable teams processing receipts and purchase orders
- Organizations needing human-in-the-loop review for accuracy
- Non-technical teams wanting no-code document automation
- Companies needing ERP/accounting system integrations
- Workflows requiring automated email-to-data pipelines

## See Also

- [AWS Textract](aws-textract.md) for AWS-native document extraction
- [Azure OCR](azure-ocr.md) for enterprise OCR with custom models
- [Nanonets OCR (VLM)](../vlm-based/ocr-specialized/nanonets-ocr.md) for the open-source VLM model
- [Best for Documents](../../comparisons/best-for-documents.md) for document OCR comparison

## Sources

- [Nanonets Documentation](https://nanonets.com/documentation/)
- [Nanonets API Reference](https://nanonets.com/documentation/)
- [Nanonets Pricing](https://nanonets.com/pricing/)
