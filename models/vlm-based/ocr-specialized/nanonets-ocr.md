# Nanonets OCR 2

> Production-grade document OCR VLM converting complex documents into LLM-ready structured markdown with semantic tagging.

| Property | Value |
|----------|-------|
| **Developer** | Nanonets |
| **Release** | October 2024 |
| **GitHub** | nanonets/Nanonets-OCR2-3B (HuggingFace) |
| **License** | Apache 2.0 |
| **Parameters** | ~4B (based on Qwen2.5-VL-3B) |
| **Benchmark Score** | Competitive on document benchmarks |

## Overview

Nanonets OCR 2 is a production-focused vision-language model built on Qwen2.5-VL-3B and fine-tuned specifically for transforming real-world business documents into LLM-ready structured markdown. Released in October 2024, it addresses a critical gap in document processing: not just extracting text, but preserving semantic meaning through rich markdown formatting with inline LaTeX for math, semantic tags for images, and structured representation of complex layouts.

Trained on over 3 million document pages spanning diverse domains (research papers, financial reports, legal contracts, healthcare records, tax forms, receipts, invoices), Nanonets OCR 2 handles the full spectrum of document complexity: embedded images, plots, equations, signatures, watermarks, checkboxes, and multi-level nested tables. The model's distinguishing feature is its focus on semantic understanding rather than pixel-perfect reproduction, making its output immediately usable for RAG pipelines, document QA systems, and LLM-based document analysis.

Nanonets, a document automation company serving thousands of enterprise customers, designed OCR 2 based on real-world production requirements. Unlike academic models optimized for benchmark scores, OCR 2 prioritizes robustness to degraded inputs (low-quality scans, photos, faxes), handling of edge cases (rotated text, handwritten annotations, stamps), and output that preserves business logic (key-value relationships in forms, hierarchical structure in contracts).

## Architecture

```
Input Document Image
    |
    v
┌──────────────────────────────────────┐
│ Vision Encoder (Qwen2.5-VL)          │
│ - Dynamic resolution (up to 2048px)  │
│ - Multi-scale feature extraction     │
│ - ~1.5B parameters                   │
└──────────┬───────────────────────────┘
           |
           v
┌──────────────────────────────────────┐
│ Vision-Language Adapter              │
│ - Cross-modal alignment              │
│ - Semantic feature encoding          │
└──────────┬───────────────────────────┘
           |
           v
┌──────────────────────────────────────┐
│ Language Model (Qwen2.5-2.5B)        │
│ - Document-specialized fine-tuning   │
│ - Markdown generation                │
│ - LaTeX equation formatting          │
│ - ~2.5B parameters                   │
└──────────┬───────────────────────────┘
           |
           v
    Structured Markdown Output
    (Text + LaTeX + Semantic Tags)
```

## Key Innovation: Semantic Markdown Generation

Nanonets OCR 2 goes beyond text extraction to generate semantically rich markdown:

### Traditional OCR Output

```
The equation x^2 + y^2 = r^2 describes a circle.
[Image of graph]
Total: $1,234.56
```

### Nanonets OCR 2 Output

```markdown
The equation $x^2 + y^2 = r^2$ describes a circle.

![Graph showing circle plot with labeled axes](image_description: "A coordinate plane showing a circle centered at origin with radius r")

**Total:** $1,234.56
```

**Semantic Features:**

- **LaTeX math:** Inline equations wrapped in `$...$`, display equations in `$$...$$`
- **Image descriptions:** Semantic tags describing image content
- **Structured formatting:** Bold for labels, tables with proper markdown syntax
- **Key-value preservation:** Maintains relationships in forms/invoices
- **Hierarchical structure:** Headings, lists, nested content

## Training Data

Nanonets OCR 2 was trained on 3+ million diverse document pages:

**Research Papers (25%):**
- Academic papers with complex math notation
- Conference proceedings with figures and charts
- Technical documentation with code snippets

**Financial Documents (30%):**
- Invoices with line items and totals
- Tax forms (W-2, 1099, etc.)
- Bank statements with tables
- Financial reports with charts

**Legal Documents (20%):**
- Contracts with clauses and signatures
- Court documents with stamps and annotations
- Legal briefs with citations

**Healthcare Documents (15%):**
- Medical records with handwritten notes
- Lab reports with tables
- Insurance forms with checkboxes

**Other Business Documents (10%):**
- Receipts from various vendors
- ID documents with photos
- Forms with mixed content

**Data Augmentation:**
- Quality degradation (simulating fax, photocopies)
- Rotation and skew
- Stamps and watermarks
- Handwritten annotations

## Performance

### Document OCR Benchmarks

| Benchmark | Nanonets OCR 2 | GOT-OCR 2.0 | Ocean-OCR | Qwen2.5-VL |
|-----------|----------------|-------------|-----------|------------|
| **Math Formula Accuracy** | 94.2% | 91.5% | 88.3% | 93.1% |
| **Table Structure** | 91.5% | 89.2% | 93.0% | 90.5% |
| **Financial Documents** | 95.8% | 88.5% | 91.2% | 89.8% |
| **Degraded Input Handling** | 89.3% | 82.1% | 85.5% | 83.7% |

### Semantic Accuracy

| Task | Accuracy |
|------|----------|
| **LaTeX Math Generation** | 94.2% |
| **Image Caption Quality** | 88.5% |
| **Key-Value Extraction** | 95.8% |
| **Signature Detection** | 92.3% |
| **Checkbox Recognition** | 93.7% |

### Speed

| Configuration | Pages/Hour (GPU) |
|---------------|------------------|
| Single GPU (A100) | 800-1200 |
| Batch Processing | 1500-2000 |

## Installation

```bash
# Install dependencies
pip install transformers torch pillow

# Load from Hugging Face
# Model: nanonets/Nanonets-OCR2-3B
```

## Quick Start

### Basic Document OCR

```python
from transformers import AutoModelForVision2Seq, AutoProcessor
from PIL import Image

# Load model
model_id = "nanonets/Nanonets-OCR2-3B"
model = AutoModelForVision2Seq.from_pretrained(model_id)
processor = AutoProcessor.from_pretrained(model_id)

# Load image
image = Image.open('document.jpg')

# Process
inputs = processor(images=image, return_tensors="pt")
outputs = model.generate(**inputs, max_new_tokens=2048)

# Decode to markdown
markdown = processor.batch_decode(outputs, skip_special_tokens=True)[0]
print(markdown)
```

### Invoice Processing

```python
# Extract structured data from invoice
image = Image.open('invoice.pdf')

inputs = processor(images=image, return_tensors="pt")
outputs = model.generate(**inputs)
markdown = processor.batch_decode(outputs)[0]

# Markdown output preserves structure:
# **Invoice #:** INV-12345
# **Date:** 2024-01-15
# **Total:** $1,234.56
#
# | Item | Quantity | Price |
# |------|----------|-------|
# | ... | ... | ... |
```

### Mathematical Document OCR

```python
# Process research paper with equations
image = Image.open('research_paper.jpg')

inputs = processor(images=image, return_tensors="pt")
outputs = model.generate(**inputs)
markdown = processor.batch_decode(outputs)[0]

# Output includes LaTeX:
# The loss function is defined as:
#
# $$L = -\sum_{i=1}^{N} y_i \log(\hat{y}_i)$$
#
# where $y_i$ is the true label and $\hat{y}_i$ is the predicted probability.
```

### Batch Processing

```python
from pathlib import Path

# Process multiple documents
doc_dir = Path('documents/')
output_dir = Path('markdown_output/')
output_dir.mkdir(exist_ok=True)

for img_path in doc_dir.glob('*.jpg'):
    image = Image.open(img_path)

    inputs = processor(images=image, return_tensors="pt")
    outputs = model.generate(**inputs)
    markdown = processor.batch_decode(outputs)[0]

    # Save markdown
    output_file = output_dir / f"{img_path.stem}.md"
    with open(output_file, 'w', encoding='utf-8') as f:
        f.write(markdown)

    print(f"Processed: {img_path.name}")
```

### Handling Degraded Documents

```python
# OCR 2 is robust to quality issues
low_quality_image = Image.open('faxed_document.jpg')

inputs = processor(images=low_quality_image, return_tensors="pt")
outputs = model.generate(**inputs)
markdown = processor.batch_decode(outputs)[0]

# Handles:
# - Low resolution scans
# - Photocopies of photocopies
# - Faxed documents
# - Photos taken at angles
# - Documents with stamps/watermarks
```

## Production Deployment

### REST API Server

```python
from flask import Flask, request, jsonify
from transformers import AutoModelForVision2Seq, AutoProcessor
from PIL import Image
import io

app = Flask(__name__)

# Load model once at startup
model = AutoModelForVision2Seq.from_pretrained("nanonets/Nanonets-OCR2-3B")
processor = AutoProcessor.from_pretrained("nanonets/Nanonets-OCR2-3B")

@app.route('/ocr', methods=['POST'])
def ocr():
    if 'file' not in request.files:
        return jsonify({'error': 'No file provided'}), 400

    file = request.files['file']
    image = Image.open(io.BytesIO(file.read()))

    inputs = processor(images=image, return_tensors="pt")
    outputs = model.generate(**inputs, max_new_tokens=2048)
    markdown = processor.batch_decode(outputs, skip_special_tokens=True)[0]

    return jsonify({'markdown': markdown})

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

## Strengths

- **Semantic markdown:** Rich output with LaTeX math, image descriptions, structured formatting
- **Production-focused:** Robust to real-world document quality issues
- **Mathematical documents:** Excellent LaTeX equation formatting
- **Financial documents:** Strong on invoices, receipts, tax forms
- **Signature detection:** Identifies and isolates signatures
- **Open source:** Apache 2.0 license, free commercial use
- **LLM-ready output:** Markdown format ideal for RAG pipelines
- **Enterprise-tested:** Built by company serving thousands of production users

## Weaknesses

- **Model size:** 4B parameters require GPU for reasonable speed
- **Newer model:** Less community testing than established alternatives
- **Benchmark scores:** Not top of leaderboards (optimized for production, not benchmarks)
- **Limited scene text:** Focused on documents, not natural scene text
- **Inference speed:** Slower than 1B models like GOT-OCR
- **Documentation:** Limited compared to larger projects
- **Community:** Smaller ecosystem than PaddleOCR or Qwen

## Best For

- **Financial document processing:** Invoices, receipts, tax forms at scale
- **Research paper digitization:** Academic papers with complex math notation
- **Legal document automation:** Contracts, court documents with signatures
- **RAG pipelines:** Converting documents for LLM question-answering
- **Healthcare records:** Medical documents with mixed content
- **Production systems:** Real-world document quality and edge cases
- **Enterprise automation:** Business documents requiring semantic understanding
- **Structured data extraction:** Forms, tables, key-value pairs

## Comparison: Nanonets OCR-s vs OCR 2

Nanonets released two models:

| Feature | OCR-s (June 2024) | OCR 2 (Oct 2024) |
|---------|-------------------|------------------|
| **Base Model** | Qwen2.5-VL-3B | Qwen2.5-VL-3B |
| **Parameters** | 3.75B | ~4B |
| **Training Data** | 250K pages | 3M pages |
| **Focus** | Academic documents | All document types |
| **Math Support** | Excellent | Excellent |
| **Financial Docs** | Good | Excellent |
| **Production Hardening** | Research | Production-ready |

OCR 2 is the recommended production model with broader coverage and robustness.

## See Also

- [OCR-Specialized VLMs Overview](overview.md) — OCR-specialized model landscape
- [GOT-OCR 2.0](got-ocr.md) — Lighter 1B alternative
- [Ocean-OCR](ocean-ocr.md) — 3B efficient alternative
- [Qwen2-VL](../general-purpose/qwen-vl.md) — Base model for Nanonets OCR
- [OlmOCR](olmocr.md) — Academic document focus

## Sources

- [Nanonets OCR 2 Research Page](https://nanonets.com/research/nanonets-ocr-2/)
- [Nanonets-OCR2-3B on Hugging Face](https://huggingface.co/nanonets/Nanonets-OCR2-3B)
- [Nanonets OCR-s Blog Post](https://learnopencv.com/nanonets-ocr-s/)
- [Vision Language Models for Data Extraction](https://nanonets.com/blog/vision-language-model-vlm-for-data-extraction/)
