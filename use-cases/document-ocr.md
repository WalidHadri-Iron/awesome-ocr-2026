# Document OCR

> General document digitization workflows for converting scanned documents, PDFs, and images into searchable, structured text.

## Overview

Document OCR is the most common OCR use case: converting scanned documents, photographs of pages, and image-based PDFs into machine-readable text. This covers everything from digitizing a single page to processing millions of archival documents. The workflow involves document ingestion, preprocessing, OCR processing, post-processing, and output formatting.

Modern document OCR has evolved from simple text extraction to full document understanding. Traditional pipelines extract raw text and coordinates, while VLM-based approaches can simultaneously extract, structure, and interpret document content.

## Requirements

| Requirement | Typical Specification |
|-------------|----------------------|
| **Input formats** | PDF (scanned/native), JPEG, PNG, TIFF |
| **Output formats** | Plain text, searchable PDF, Markdown, JSON |
| **Accuracy target** | 95-99% character accuracy (clean documents) |
| **Throughput** | 1-1,000+ pages/minute depending on scale |
| **Languages** | Single or multi-language support |
| **Layout preservation** | Reading order, paragraphs, columns |

## Pipeline Architecture

```
Document OCR Pipeline
======================

1. Ingestion
   PDF / Image / Scan → File validation → Format detection
        |
        v
2. Preprocessing
   Deskew → Denoise → Binarize → Resolution check
        |
        v
3. Layout Analysis (optional)
   Region detection → Column segmentation → Reading order
        |
        v
4. OCR Processing
   Text detection → Text recognition → Confidence scoring
        |
        v
5. Post-Processing
   Spell check → Language correction → Structure assembly
        |
        v
6. Output
   Searchable PDF / Markdown / JSON / Plain text
```

## Recommended Tools

### By Volume and Budget

| Scenario | Recommended Tool | Why |
|----------|-----------------|-----|
| **< 100 pages/day, free** | [Tesseract](../models/deep-learning/cnn-lstm-ctc/tesseract-v4-v5.md) | Free, mature, 100+ languages |
| **< 1K pages/day, free** | [PaddleOCR](../models/deep-learning/cnn-attention/paddleocr.md) | Better accuracy than Tesseract |
| **< 1K pages/day, quality** | [Surya](../models/deep-learning/end-to-end/surya.md) | Best open-source accuracy |
| **1K-100K pages/day** | [Mistral OCR](../models/cloud-apis/mistral-ocr.md) | $1/1K pages, fast |
| **Enterprise, structured** | [AWS Textract](../models/cloud-apis/aws-textract.md) or [Azure OCR](../models/cloud-apis/azure-ocr.md) | Form/table extraction |
| **Understanding needed** | [Google Gemini](../models/cloud-apis/google-gemini.md) or [Claude](../models/cloud-apis/anthropic-claude.md) | OCR + reasoning |

### By Document Type

| Document Type | Best Approach |
|---------------|--------------|
| **Clean printed text** | PaddleOCR, Tesseract, any cloud API |
| **Multi-column layouts** | Surya (layout analysis), Azure (prebuilt-layout) |
| **Mixed handwritten/printed** | Azure OCR (best handwriting) |
| **Degraded/historical** | ABBYY (mature engine), Azure (high-res mode) |
| **Multi-language** | PaddleOCR (80+ langs), Azure (300+ langs) |
| **Scientific/math** | Mathpix (LaTeX), GOT-OCR (formulas) |

## Implementation Guide

### Basic Pipeline with PaddleOCR

```python
from paddleocr import PaddleOCR
from pathlib import Path

# Initialize
ocr = PaddleOCR(use_angle_cls=True, lang='en')

def process_document(image_path: str) -> str:
    """Extract text from a document image."""
    result = ocr.ocr(image_path, cls=True)

    lines = []
    for page in result:
        for line in page:
            bbox, (text, confidence) = line
            if confidence > 0.5:
                lines.append(text)

    return '\n'.join(lines)

# Process a single document
text = process_document("document.png")
print(text)
```

### PDF Processing Pipeline

```python
import fitz  # PyMuPDF
from paddleocr import PaddleOCR

ocr = PaddleOCR(use_angle_cls=True, lang='en')

def process_pdf(pdf_path: str) -> list[str]:
    """Extract text from each page of a PDF."""
    doc = fitz.open(pdf_path)
    pages = []

    for page_num in range(len(doc)):
        page = doc[page_num]

        # Check if page has extractable text (native PDF)
        text = page.get_text().strip()
        if len(text) > 50:
            pages.append(text)
            continue

        # Fall back to OCR for scanned pages
        pix = page.get_pixmap(dpi=300)
        img_path = f"/tmp/page_{page_num}.png"
        pix.save(img_path)

        result = ocr.ocr(img_path, cls=True)
        page_text = '\n'.join([
            line[1][0] for page in result for line in page
            if line[1][1] > 0.5
        ])
        pages.append(page_text)

    return pages
```

### With Preprocessing

```python
import cv2
import numpy as np

def preprocess_for_ocr(image_path: str) -> np.ndarray:
    """Preprocess image for better OCR accuracy."""
    img = cv2.imread(image_path)

    # Convert to grayscale
    gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

    # Deskew
    coords = np.column_stack(np.where(gray > 0))
    angle = cv2.minAreaRect(coords)[-1]
    if angle < -45:
        angle = -(90 + angle)
    else:
        angle = -angle
    h, w = gray.shape
    M = cv2.getRotationMatrix2D((w // 2, h // 2), angle, 1.0)
    gray = cv2.warpAffine(gray, M, (w, h),
                          flags=cv2.INTER_CUBIC,
                          borderMode=cv2.BORDER_REPLICATE)

    # Adaptive binarization
    binary = cv2.adaptiveThreshold(
        gray, 255, cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
        cv2.THRESH_BINARY, 11, 2
    )

    return binary
```

## Best Practices

### Input Quality
- Scan at 300 DPI minimum for OCR (150 DPI for large text)
- Use grayscale or binary images when possible
- Ensure consistent lighting in photographs
- Straighten documents before scanning

### Processing
- Check for native text layer in PDFs before running OCR
- Use language hints when the document language is known
- Set confidence thresholds to filter low-quality results
- Process pages in parallel for throughput

### Output Quality
- Apply spell checking for natural language documents
- Preserve reading order using layout analysis
- Validate extracted data against expected formats
- Log confidence scores for quality monitoring

### Scaling
- Use async/batch APIs for large volumes
- Implement queuing for steady throughput
- Cache results to avoid reprocessing
- Monitor accuracy over time with sampling

## See Also

- [Invoice Extraction](invoice-extraction.md) for structured document extraction
- [OCR to RAG](ocr-to-rag.md) for feeding OCR into LLM pipelines
- [Self-Hosting OCR](../deployment/self-hosting.md) for infrastructure guidance
- [Best for Documents](../comparisons/best-for-documents.md) for model comparison
