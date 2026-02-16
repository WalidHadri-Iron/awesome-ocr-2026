# Mathpix

> Specialized OCR API for mathematical equations, scientific documents, and LaTeX conversion with industry-leading formula recognition accuracy.

| Property | Value |
|----------|-------|
| **Provider** | Mathpix (Mathpix Inc.) |
| **Service Type** | Specialized OCR API |
| **Founded** | 2016 |
| **Headquarters** | San Francisco, CA |
| **Specialization** | Math, science, LaTeX, Markdown |
| **Supported Formats** | PDF, JPEG, PNG, BMP, TIFF |
| **Output Formats** | LaTeX, Markdown (Mathpix Markdown), HTML, DOCX |
| **Free Tier** | 20 pages/month (Snip), 1,000 pages/month (API trial) |
| **Products** | Mathpix Snip (desktop), Mathpix API, Mathpix PDF |
| **Documentation** | [Mathpix API Docs](https://docs.mathpix.com/) |

## Overview

Mathpix is a specialized OCR service focused on mathematical equations, scientific notation, and technical documents. While general-purpose OCR services treat formulas as irregular text (often producing garbled output), Mathpix recognizes mathematical expressions natively and converts them to LaTeX, MathML, or other structured formats with high accuracy.

The service was born from a simple but powerful idea: point a camera at a math equation and get its LaTeX representation. This started as the Mathpix Snip desktop app (which remains popular among students and researchers) and evolved into a full API service for document processing. Today, Mathpix handles complete documents, converting entire PDFs of scientific papers, textbooks, and technical reports into clean Markdown or LaTeX with properly formatted equations, tables, and figures.

Mathpix introduced its own Markdown dialect called **Mathpix Markdown (MMD)**, which extends standard Markdown with LaTeX math delimiters, table formatting, and other scientific notation conventions. This format has become a de facto standard for structured representation of scientific documents.

## Architecture

```
Mathpix OCR Processing
========================

Input Image/PDF Page
       |
       v
┌──────────────────────────────────┐
│ Region Detection                 │
│  → Text blocks                   │
│  → Math equations (inline/block) │
│  → Tables                        │
│  → Figures / Diagrams            │
│  → Chemical formulas             │
└──────────┬───────────────────────┘
           |
     ┌─────┴─────┐
     v           v
┌──────────┐ ┌──────────────┐
│ Text OCR │ │ Math OCR     │
│ Engine   │ │ Engine       │
│          │ │  → Symbol    │
│          │ │    recognition│
│          │ │  → Structure  │
│          │ │    parsing    │
│          │ │  → LaTeX gen  │
└────┬─────┘ └──────┬───────┘
     |               |
     v               v
┌──────────────────────────────────┐
│ Document Assembly                │
│  → Combine text + math + tables  │
│  → Generate Mathpix Markdown     │
│  → Preserve document structure   │
└──────────────────────────────────┘
       |
       v
Output: LaTeX / Markdown / HTML / DOCX
```

## Key Features

### Math Equation Recognition
Industry-leading recognition of mathematical expressions including:
- Inline math: `$E = mc^2$`
- Display math: `$$\int_0^\infty e^{-x^2} dx = \frac{\sqrt{\pi}}{2}$$`
- Matrices and systems of equations
- Subscripts, superscripts, fractions, roots
- Greek letters and mathematical symbols
- Handwritten and printed equations

### Full Document Conversion
Convert entire PDFs to structured Markdown/LaTeX:
- Preserves heading hierarchy
- Converts all equations to LaTeX
- Extracts tables with proper formatting
- Maintains figure references
- Handles multi-column layouts
- Processes multi-page documents

### Mathpix Markdown (MMD)
Custom Markdown dialect optimized for scientific content:
- Standard Markdown for text
- LaTeX delimiters for math (`$...$` and `$$...$$`)
- Extended table syntax
- Figure references with captions
- Numbered equations
- Cross-references

### Chemical Formula Recognition
Recognizes chemical formulas and reaction equations, converting them to appropriate notation (LaTeX or SMILES format for molecular structures).

### Handwritten Math Recognition
Recognizes handwritten mathematical expressions from photos, tablet input, or whiteboard captures. Handles the spatial relationships in handwritten math (fractions, integrals, matrices) that general OCR systems miss.

### Batch Processing
Process entire PDF documents or directories of images in batch mode. The API supports async processing for large documents with webhook notifications on completion.

## Pricing

| Plan | Price | Included Pages |
|------|-------|---------------|
| **Snip (Free)** | $0 | 20 pages/month |
| **Snip (Pro)** | $4.99/month | 5,000 pages/month |
| **API (Free trial)** | $0 | 1,000 pages |
| **API (Pay-as-you-go)** | $0.01/page | Pay per page |
| **API (Enterprise)** | Custom | Volume discounts |

Per-page API pricing: $10 per 1,000 pages. Additional charges for image extraction and DOCX conversion.

## Quick Start

```python
import requests
import json

# Mathpix API for single image OCR
headers = {
    "app_id": "YOUR_APP_ID",
    "app_key": "YOUR_APP_KEY",
    "Content-type": "application/json"
}

# Recognize math from an image
with open("equation.png", "rb") as f:
    import base64
    image_data = base64.b64encode(f.read()).decode()

response = requests.post(
    "https://api.mathpix.com/v3/text",
    headers=headers,
    json={
        "src": f"data:image/png;base64,{image_data}",
        "formats": ["latex_styled", "text"],
        "data_options": {
            "include_asciimath": True,
            "include_latex": True
        }
    }
)

result = response.json()
print(f"LaTeX: {result.get('latex_styled')}")
print(f"Text: {result.get('text')}")
```

### Full Document Conversion

```python
# Convert a PDF to Mathpix Markdown
response = requests.post(
    "https://api.mathpix.com/v3/pdf",
    headers={
        "app_id": "YOUR_APP_ID",
        "app_key": "YOUR_APP_KEY"
    },
    files={"file": open("paper.pdf", "rb")},
    data={
        "options_json": json.dumps({
            "conversion_formats": {"md": True, "docx": True},
            "math_inline_delimiters": ["$", "$"],
            "math_display_delimiters": ["$$", "$$"]
        })
    }
)

pdf_id = response.json()["pdf_id"]

# Poll for completion
import time
while True:
    status = requests.get(
        f"https://api.mathpix.com/v3/pdf/{pdf_id}",
        headers={"app_id": "YOUR_APP_ID", "app_key": "YOUR_APP_KEY"}
    ).json()
    if status["status"] == "completed":
        break
    time.sleep(2)

# Download the Markdown output
md_response = requests.get(
    f"https://api.mathpix.com/v3/pdf/{pdf_id}.md",
    headers={"app_id": "YOUR_APP_ID", "app_key": "YOUR_APP_KEY"}
)
print(md_response.text)
```

## Performance

| Metric | Typical Value |
|--------|---------------|
| **Printed Math Accuracy** | 95-99% |
| **Handwritten Math Accuracy** | 88-95% |
| **Text OCR Accuracy** | 93-97% |
| **Table Extraction** | 85-93% |
| **Chemical Formula Accuracy** | 90-96% |
| **Latency (single image)** | 1-3 seconds |
| **PDF Processing** | 2-5 seconds/page |

Mathpix significantly outperforms general-purpose OCR on mathematical content. On standard text, it is competitive but not necessarily superior to Google Vision or Azure.

## Strengths

- Best-in-class math and formula recognition
- Clean LaTeX output for equations
- Full document-to-Markdown/LaTeX conversion
- Mathpix Markdown standard for scientific docs
- Handwritten math recognition
- Chemical formula support
- Desktop app (Snip) for quick captures
- Affordable per-page pricing ($10/1,000 pages)
- Strong integration with LaTeX workflows

## Weaknesses

- Primarily optimized for math/science (less competitive on general documents)
- Limited language support compared to major cloud providers
- No custom model training
- No form or invoice-specific extraction features
- No on-premises deployment option
- Smaller company with less enterprise support infrastructure
- No bounding box output for individual text regions
- Document layout analysis less sophisticated than Azure or AWS

## Best For

- Academic paper digitization and conversion
- Math textbook OCR and LaTeX conversion
- Students and researchers capturing equations
- Scientific document processing pipelines
- Converting handwritten math notes to digital format
- STEM publishing workflows
- LaTeX document preparation from scanned sources

## See Also

- [Mistral OCR](mistral-ocr.md) for general document-to-markdown conversion
- [Google Gemini](google-gemini.md) for VLM-based math recognition
- [Azure OCR](azure-ocr.md) for formula extraction add-on
- [Cloud APIs Overview](README.md) for comparison of all cloud OCR services

## Sources

- [Mathpix API Documentation](https://docs.mathpix.com/)
- [Mathpix Pricing](https://mathpix.com/pricing)
- [Mathpix Markdown Specification](https://docs.mathpix.com/mathpix-markdown/)
