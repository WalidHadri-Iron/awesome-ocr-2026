# Baidu OCR

> Baidu's cloud OCR service optimized for Chinese language recognition with specialized APIs for Chinese-specific document types.

| Property | Value |
|----------|-------|
| **Provider** | Baidu (Baidu AI Cloud) |
| **Service Type** | Cloud API |
| **Platform** | Baidu AI Open Platform (ai.baidu.com) |
| **Primary Strength** | Chinese language OCR |
| **Languages** | Chinese (Simplified/Traditional), English, Japanese, Korean, French, German, and others |
| **Supported Formats** | JPEG, PNG, BMP, PDF |
| **Max Image Size** | 4 MB (base64), 10 MB (URL) |
| **Free Tier** | 1,000 calls/day (basic OCR) |
| **Deployment** | Cloud, on-premises (EasyDL) |
| **Documentation** | [Baidu OCR Docs](https://ai.baidu.com/tech/ocr) |

## Overview

Baidu OCR is one of China's leading cloud OCR services, built on Baidu's extensive AI research and optimized specifically for Chinese language documents. While it supports multiple languages, its primary advantage is in Chinese character recognition, where it consistently outperforms international OCR services due to Baidu's large-scale training data from Chinese web content and document processing.

The service offers a comprehensive set of specialized APIs beyond general text recognition. These include dedicated endpoints for Chinese ID cards, bank cards, business licenses, vehicle plates, train tickets, tax invoices (fapiao), and other document types common in Chinese business and government workflows. Each specialized API returns structured fields specific to the document type, not just raw text.

Baidu OCR is part of the broader Baidu AI Open Platform, which provides a unified SDK and billing system across all Baidu AI services (NLP, speech, vision, knowledge graph). This makes it convenient for Chinese enterprises already using Baidu's ecosystem, similar to how AWS Textract benefits from AWS ecosystem integration.

## API Structure

```
Baidu OCR API Hierarchy
========================

General OCR:
┌────────────────────────────────────────────┐
│ General Text (标准版)   → Basic OCR         │
│ General Text (高精度版) → High-accuracy OCR  │
│ Handwriting (手写体)    → Handwriting OCR    │
│ Web Image (网络图片)    → Scene text OCR     │
│ Table (表格文字)        → Table extraction   │
│ Document (文档)         → Full doc analysis  │
│ Formula (公式)          → Math formula OCR   │
│ Seal (印章)             → Stamp/seal OCR     │
└────────────────────────────────────────────┘

Chinese Document APIs (卡证文字):
┌────────────────────────────────────────────┐
│ ID Card (身份证)        → Name, ID number   │
│ Bank Card (银行卡)      → Card number, bank │
│ Business License (营业执照) → Company info   │
│ Passport (护照)         → Passport fields    │
│ Vehicle Plate (车牌)    → Plate recognition  │
│ VIN (车辆识别号)        → Vehicle ID         │
└────────────────────────────────────────────┘

Financial Document APIs:
┌────────────────────────────────────────────┐
│ VAT Invoice (增值税发票) → Tax invoice data  │
│ Receipt (票据)           → Receipt fields    │
│ Quota Invoice (定额发票) → Fixed invoices    │
│ Train Ticket (火车票)    → Ticket details    │
│ Taxi Receipt (出租车票)  → Fare details      │
└────────────────────────────────────────────┘
```

## Key Features

### Chinese Character Recognition
Baidu's OCR engine is trained on billions of Chinese text samples, providing superior recognition for:
- Simplified and Traditional Chinese
- Chinese handwriting (cursive and print)
- Mixed Chinese-English text
- Vertical Chinese text
- Classical Chinese characters
- Chinese seals and stamps

### Specialized Document APIs
Over 20 dedicated APIs for Chinese-specific document types. Each returns structured fields rather than raw text. For example, the VAT Invoice API returns invoice number, date, buyer/seller info, item lines, and tax amounts in structured JSON.

### High-Accuracy Mode
Two tiers for general OCR: standard (faster, cheaper) and high-accuracy (slower, more expensive). The high-accuracy mode uses a more complex model with multi-pass recognition, achieving 99%+ accuracy on clean Chinese text.

### Table Recognition
Dedicated table OCR API that detects table boundaries, parses rows and columns, and returns structured data. Supports both bordered and borderless tables commonly found in Chinese documents.

### Custom Training (EasyDL)
Baidu's EasyDL platform allows custom OCR model training for specialized document types. Users upload labeled samples through a web interface and train domain-specific extraction models without coding.

### On-Premises Deployment
Enterprise customers can deploy Baidu's OCR engine on-premises using the EasyEdge platform. Available as Docker containers or dedicated hardware appliances for organizations with data residency requirements.

## Pricing

| API | Free Tier | Paid Price |
|-----|-----------|------------|
| **General Text (Standard)** | 50,000 calls/day | ¥0.0035/call (~$0.50/1,000) |
| **General Text (High-accuracy)** | 500 calls/day | ¥0.0050/call (~$0.70/1,000) |
| **ID Card** | 500 calls/day | ¥0.0100/call (~$1.40/1,000) |
| **VAT Invoice** | 500 calls/day | ¥0.0150/call (~$2.10/1,000) |
| **Table** | 200 calls/day | ¥0.0100/call (~$1.40/1,000) |
| **Handwriting** | 200 calls/day | ¥0.0060/call (~$0.85/1,000) |

Generous free tiers make Baidu OCR very accessible for development and low-volume use. Enterprise volume pricing available through Baidu Cloud contracts.

## Quick Start

```python
import requests
import base64

# Get access token
API_KEY = "YOUR_API_KEY"
SECRET_KEY = "YOUR_SECRET_KEY"

token_response = requests.get(
    "https://aip.baidubce.com/oauth/2.0/token",
    params={
        "grant_type": "client_credentials",
        "client_id": API_KEY,
        "client_secret": SECRET_KEY
    }
)
access_token = token_response.json()["access_token"]

# General OCR (high accuracy)
with open("document.jpg", "rb") as f:
    image_data = base64.b64encode(f.read()).decode()

response = requests.post(
    f"https://aip.baidubce.com/rest/2.0/ocr/v1/accurate_basic"
    f"?access_token={access_token}",
    headers={"Content-Type": "application/x-www-form-urlencoded"},
    data={"image": image_data, "language_type": "CHN_ENG"}
)

result = response.json()
for word in result["words_result"]:
    print(word["words"])
```

### Chinese ID Card Recognition

```python
# ID Card OCR (front side)
response = requests.post(
    f"https://aip.baidubce.com/rest/2.0/ocr/v1/idcard"
    f"?access_token={access_token}",
    headers={"Content-Type": "application/x-www-form-urlencoded"},
    data={
        "image": image_data,
        "id_card_side": "front"
    }
)

result = response.json()
fields = result["words_result"]
print(f"Name: {fields['姓名']['words']}")
print(f"Gender: {fields['性别']['words']}")
print(f"Ethnicity: {fields['民族']['words']}")
print(f"Birthday: {fields['出生']['words']}")
print(f"Address: {fields['住址']['words']}")
print(f"ID Number: {fields['公民身份号码']['words']}")
```

## Performance

| Metric | Typical Value |
|--------|---------------|
| **Chinese Text (Standard)** | 96-98% accuracy |
| **Chinese Text (High-accuracy)** | 99-99.5% accuracy |
| **English Text** | 93-97% accuracy |
| **Chinese Handwriting** | 88-95% accuracy |
| **Table Extraction** | 85-93% |
| **Latency (Standard)** | 0.5-1.5 seconds |
| **Latency (High-accuracy)** | 1-3 seconds |

Baidu OCR is the clear leader for Chinese text recognition. On English and other Latin-script text, it is competitive but generally behind Google Vision and Azure.

## Strengths

- Best-in-class Chinese character recognition
- 20+ specialized Chinese document APIs
- Very generous free tiers (up to 50,000 calls/day)
- Competitive pricing for Chinese market
- High-accuracy mode for critical applications
- On-premises deployment available (EasyDL/EasyEdge)
- Custom model training platform
- Comprehensive Chinese ID and financial document support
- Strong Chinese handwriting recognition

## Weaknesses

- Primarily optimized for Chinese (weaker on other languages)
- API documentation primarily in Chinese
- Payment typically requires Chinese bank account or Alipay
- Service hosted in China (latency for international users)
- Data processing subject to Chinese regulations
- Limited integration ecosystem for non-Chinese platforms
- API design follows Baidu conventions (different from AWS/Azure/GCP)
- English-language developer support limited

## Best For

- Chinese document processing (ID cards, invoices, business licenses)
- Chinese-English bilingual document OCR
- Chinese handwriting recognition
- Chinese financial document automation (VAT invoices, receipts)
- Companies operating in China needing local OCR service
- High-volume Chinese OCR with generous free tiers

## See Also

- [Google Vision](google-vision.md) for multi-language OCR including Chinese
- [Azure OCR](azure-ocr.md) for Microsoft's multi-language document intelligence
- [Best for Multilingual](../../comparisons/best-for-multilingual.md) for multi-language OCR comparison
- [Cloud APIs Overview](README.md) for comparison of all cloud OCR services

## Sources

- [Baidu OCR Documentation](https://ai.baidu.com/tech/ocr)
- [Baidu AI Open Platform](https://ai.baidu.com/)
- [Baidu OCR Pricing](https://ai.baidu.com/ai-doc/OCR/pricing)
