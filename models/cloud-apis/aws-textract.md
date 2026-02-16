# AWS Textract

> Amazon's fully managed document analysis service that extracts text, forms, tables, and structured data from scanned documents using deep learning.

| Property | Value |
|----------|-------|
| **Provider** | Amazon Web Services (AWS) |
| **Service Type** | Managed Cloud API |
| **Release** | 2019 (GA) |
| **API Endpoint** | `textract.{region}.amazonaws.com` |
| **Supported Formats** | PDF, JPEG, PNG, TIFF |
| **Max Document Size** | 10 MB (sync), 500 MB (async) |
| **Max Pages** | 1 (sync), 3,000 (async) |
| **Languages** | English, Spanish, German, French, Italian, Portuguese |
| **Free Tier** | 1,000 pages/month (first 3 months) |
| **Documentation** | [AWS Textract Docs](https://docs.aws.amazon.com/textract/) |

## Overview

AWS Textract is Amazon's document analysis service built on the same deep learning technology that powers Amazon's own internal document processing. Unlike simple OCR services that only extract raw text, Textract understands the structure of documents: it identifies form fields and their values, parses tables into rows and columns, and can extract specific data elements from identity documents and expense receipts.

Textract operates through several specialized APIs, each optimized for different document types. The DetectDocumentText API handles basic OCR, while AnalyzeDocument adds structural understanding for forms and tables. Purpose-built APIs for expenses (AnalyzeExpense), identity documents (AnalyzeID), and lending packages (AnalyzeLending) provide domain-specific extraction with pre-trained models that require no configuration.

The service integrates deeply with the AWS ecosystem, supporting S3 for document storage, SNS for async notifications, Lambda for serverless processing, and IAM for access control. This makes it particularly attractive for organizations already invested in AWS infrastructure.

## API Types

```
AWS Textract API Surface
========================

Synchronous (real-time, single page):
┌─────────────────────────────────────────────┐
│ DetectDocumentText     → Raw text + geometry │
│ AnalyzeDocument        → Forms, tables, keys │
│ AnalyzeID              → Identity documents  │
│ AnalyzeExpense         → Receipts, invoices  │
└─────────────────────────────────────────────┘

Asynchronous (batch, multi-page):
┌─────────────────────────────────────────────┐
│ StartDocumentTextDetection → Batch OCR       │
│ StartDocumentAnalysis      → Batch analysis  │
│ StartExpenseAnalysis       → Batch expenses   │
│ StartLendingAnalysis       → Mortgage packets │
└─────────────────────────────────────────────┘
         |
         v
    S3 Input → Textract → SNS Notification
                              → GetResults
```

## Key Features

### Text Detection (DetectDocumentText)
Extracts raw text with word-level and line-level bounding boxes. Returns confidence scores for each detected element. Handles printed text, but limited handwriting support compared to Azure.

### Form Extraction (AnalyzeDocument: FORMS)
Identifies key-value pairs in forms automatically. For example, given a tax form, Textract returns structured pairs like `{"Name": "John Smith", "SSN": "XXX-XX-1234"}`. No template configuration required.

### Table Extraction (AnalyzeDocument: TABLES)
Parses tables into structured rows, columns, and cells. Handles merged cells, headers, and complex table layouts. Returns data that maps directly to spreadsheet structures.

### Signature Detection (AnalyzeDocument: SIGNATURES)
Detects the presence and location of signatures on documents. Returns bounding boxes indicating where signatures appear, useful for document verification workflows.

### Expense Analysis (AnalyzeExpense)
Purpose-built for receipts and invoices. Automatically identifies vendor name, dates, totals, tax amounts, line items, and other expense-specific fields without any configuration.

### Identity Document Analysis (AnalyzeID)
Extracts structured data from passports and driver's licenses. Returns normalized fields like first name, last name, date of birth, document number, and expiration date.

### Lending Document Analysis (AnalyzeLending)
Classifies and extracts data from mortgage document packages. Automatically sorts documents by type (1003 forms, W-2s, pay stubs, bank statements) and extracts relevant fields.

### Queries
Allows natural language questions about documents. Instead of parsing all content, you can ask specific questions like "What is the patient's name?" and get targeted answers.

## Pricing

| API | Price per Page (US East) |
|-----|-------------------------|
| **DetectDocumentText** | $1.50 per 1,000 pages |
| **AnalyzeDocument (Forms)** | $50 per 1,000 pages |
| **AnalyzeDocument (Tables)** | $15 per 1,000 pages |
| **AnalyzeDocument (Queries)** | $15 per 1,000 pages + $1 per query |
| **AnalyzeExpense** | $8 per 1,000 pages |
| **AnalyzeID** | $10 per 1,000 pages |
| **AnalyzeLending** | $7 per 1,000 pages (classification) |

Volume discounts apply above 1M pages/month. Free tier includes 1,000 pages/month for the first 3 months across all APIs.

## Quick Start

```python
import boto3

# Initialize client
textract = boto3.client('textract', region_name='us-east-1')

# Synchronous: Detect text in a local image
with open('document.png', 'rb') as f:
    response = textract.detect_document_text(
        Document={'Bytes': f.read()}
    )

# Extract text lines
for block in response['Blocks']:
    if block['BlockType'] == 'LINE':
        print(f"Text: {block['Text']}")
        print(f"Confidence: {block['Confidence']:.1f}%")

# Analyze forms and tables from S3
response = textract.analyze_document(
    Document={
        'S3Object': {
            'Bucket': 'my-bucket',
            'Name': 'invoice.pdf'
        }
    },
    FeatureTypes=['FORMS', 'TABLES']
)

# Extract key-value pairs
for block in response['Blocks']:
    if block['BlockType'] == 'KEY_VALUE_SET':
        # Process form fields
        pass
```

### Async Processing for Multi-Page PDFs

```python
# Start async job
response = textract.start_document_text_detection(
    DocumentLocation={
        'S3Object': {
            'Bucket': 'my-bucket',
            'Name': 'large-document.pdf'
        }
    },
    NotificationChannel={
        'SNSTopicArn': 'arn:aws:sns:us-east-1:123456789:textract-topic',
        'RoleArn': 'arn:aws:iam::123456789:role/textract-role'
    }
)
job_id = response['JobId']

# Poll or wait for SNS notification, then get results
response = textract.get_document_text_detection(JobId=job_id)
```

## Performance

| Metric | Typical Value |
|--------|---------------|
| **Sync Latency** | 1-3 seconds per page |
| **Async Throughput** | ~50 pages/minute |
| **Text Detection Accuracy** | 95-99% on clean prints |
| **Table Extraction Accuracy** | 85-95% depending on complexity |
| **Form Extraction Accuracy** | 90-97% for standard forms |

Textract performs best on structured business documents (invoices, tax forms, contracts). Accuracy drops on handwritten content, low-resolution scans, and documents with complex multi-column layouts.

## Strengths

- Deep AWS ecosystem integration (S3, Lambda, SNS, Step Functions)
- Purpose-built APIs for common document types (expenses, IDs, lending)
- No ML expertise required; works out of the box
- Strong table and form extraction capabilities
- Async API handles large document batches efficiently
- Query feature allows targeted extraction without full parsing

## Weaknesses

- Limited language support (primarily English and Western European languages)
- No on-premise deployment option
- Handwriting recognition less accurate than Azure or Google
- Form extraction pricing is expensive at $50/1,000 pages
- No custom model training (unlike Azure's custom models)
- Region availability varies; not available in all AWS regions

## Best For

- Organizations already using AWS infrastructure
- Invoice and receipt processing pipelines
- Identity document verification (KYC/AML workflows)
- Mortgage and lending document automation
- Tax form processing with form key-value extraction
- Large-scale async document processing via S3

## See Also

- [Azure OCR](azure-ocr.md) for Microsoft's competing service with custom model support
- [Google Vision](google-vision.md) for Google Cloud's OCR with broader language support
- [Cloud APIs Overview](README.md) for comparison of all cloud OCR services
- [Best for Documents](../../comparisons/best-for-documents.md) for document OCR comparison guide

## Sources

- [AWS Textract Documentation](https://docs.aws.amazon.com/textract/)
- [AWS Textract Pricing](https://aws.amazon.com/textract/pricing/)
- [AWS Textract API Reference](https://docs.aws.amazon.com/textract/latest/dg/API_Reference.html)
