# ID Document OCR

> Processing identity documents (passports, driver's licenses, national IDs) for KYC, onboarding, and verification workflows.

## Overview

ID document OCR extracts structured information from identity documents: passports, driver's licenses, national ID cards, residence permits, and similar government-issued documents. This is a critical component of Know Your Customer (KYC), customer onboarding, age verification, and identity verification workflows across financial services, travel, healthcare, and e-commerce.

ID OCR goes beyond general document OCR because identity documents have standardized layouts, security features, and machine-readable zones (MRZ) that specialized extractors can leverage for higher accuracy. The extracted data typically includes name, date of birth, document number, expiration date, nationality, and photograph location.

## Requirements

| Requirement | Typical Specification |
|-------------|----------------------|
| **Document types** | Passports, driver's licenses, national IDs, residence permits |
| **Key fields** | Full name, DOB, document number, expiration, nationality, address |
| **MRZ reading** | ICAO 9303 compliant MRZ parsing |
| **Accuracy target** | 98-99.5% field accuracy (critical for compliance) |
| **Fraud detection** | Document tampering, face matching, liveness |
| **Compliance** | GDPR, KYC/AML regulations, data residency |
| **Latency** | < 5 seconds for real-time onboarding |

## Pipeline Architecture

```
ID Document Processing Pipeline
=================================

1. Capture
   Camera / Scanner / Upload → Quality check
        |
        v
2. Document Detection
   Crop ID region → Classify document type → Detect orientation
        |
        v
3. Data Extraction
   ┌──────────────────────────────────────┐
   │ MRZ Reading → Structured MRZ fields  │
   │ Visual Zone OCR → Name, DOB, etc.    │
   │ Barcode/QR → PDF417 (US licenses)    │
   │ NFC Reading → e-Passport chip data   │
   └──────────┬───────────────────────────┘
              |
              v
4. Cross-Validation
   MRZ data ↔ Visual zone data → Consistency check
        |
        v
5. Verification (optional)
   Face matching → Liveness check → Fraud detection
        |
        v
6. Output
   Structured JSON → Compliance audit trail → Integration
```

## Recommended Tools

| Tool | Document Coverage | MRZ | Cost | Best For |
|------|-------------------|-----|------|----------|
| [AWS Textract AnalyzeID](../models/cloud-apis/aws-textract.md) | Passports, US licenses | Yes | $10/1K | AWS orgs |
| [Azure prebuilt-idDocument](../models/cloud-apis/azure-ocr.md) | 200+ countries | Yes | $10/1K | Broadest coverage |
| [Google Document AI Identity](../models/cloud-apis/google-vision.md) | Global passports, IDs | Yes | $30/1K | GCP orgs |
| [ABBYY](../models/cloud-apis/abbyy.md) | Global, on-premises | Yes | Custom | Regulated industries |
| [Baidu OCR](../models/cloud-apis/baidu-ocr.md) | Chinese IDs | Yes | ~$1.40/1K | Chinese documents |
| VLM (Claude/Gemini) | Any document | No | ~$2-10/1K | Flexible, unusual IDs |

## Implementation Guide

### MRZ Parsing

```python
def parse_mrz(mrz_lines: list[str]) -> dict:
    """Parse ICAO 9303 MRZ from passport or ID card."""
    if len(mrz_lines) == 2 and len(mrz_lines[0]) == 44:
        # TD3 format (passport)
        line1, line2 = mrz_lines
        return {
            "document_type": line1[0],
            "country": line1[2:5].replace("<", ""),
            "surname": line1[5:].split("<<")[0].replace("<", " ").strip(),
            "given_names": line1[5:].split("<<")[1].replace("<", " ").strip()
                if "<<" in line1[5:] else "",
            "document_number": line2[0:9].replace("<", ""),
            "nationality": line2[10:13].replace("<", ""),
            "date_of_birth": format_mrz_date(line2[13:19]),
            "sex": line2[20],
            "expiry_date": format_mrz_date(line2[21:27]),
        }
    return {}

def format_mrz_date(date_str: str) -> str:
    """Convert MRZ date (YYMMDD) to readable format."""
    year = int(date_str[0:2])
    year = 1900 + year if year > 50 else 2000 + year
    return f"{year}-{date_str[2:4]}-{date_str[4:6]}"
```

### Using Azure Document Intelligence

```python
from azure.ai.documentintelligence import DocumentIntelligenceClient
from azure.core.credentials import AzureKeyCredential

client = DocumentIntelligenceClient(
    endpoint="https://<resource>.cognitiveservices.azure.com/",
    credential=AzureKeyCredential("<key>")
)

def extract_id(file_path: str) -> dict:
    """Extract ID document fields using Azure."""
    with open(file_path, "rb") as f:
        poller = client.begin_analyze_document(
            "prebuilt-idDocument", body=f
        )
    result = poller.result()

    id_data = {}
    for doc in result.documents:
        for name, field in doc.fields.items():
            id_data[name] = {
                "value": field.content,
                "confidence": field.confidence
            }
    return id_data

# Returns fields like:
# FirstName, LastName, DateOfBirth, DocumentNumber,
# ExpirationDate, Sex, Address, Country, Region, etc.
```

## Best Practices

### Security and Compliance
- Never store raw ID images longer than necessary
- Encrypt PII at rest and in transit
- Implement data residency controls (process in required jurisdiction)
- Maintain audit trails for compliance
- Redact or mask sensitive fields (document number) in logs

### Accuracy
- Cross-validate MRZ data against visual zone OCR
- Use document-specific models, not general OCR
- Implement check digit verification for MRZ fields
- Request re-capture on low-confidence results

### Fraud Prevention
- Compare face photo on ID with selfie (face matching)
- Check for known document templates and security features
- Validate date consistency (DOB vs expiry vs issue date)
- Detect image manipulation artifacts

## See Also

- [Invoice Extraction](invoice-extraction.md) for financial document OCR
- [Azure OCR](../models/cloud-apis/azure-ocr.md) for broadest ID coverage
- [ABBYY](../models/cloud-apis/abbyy.md) for on-premises ID processing
- [Edge and Mobile](../deployment/edge-and-mobile.md) for mobile ID capture
