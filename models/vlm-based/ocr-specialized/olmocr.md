# OlmOCR

> Allen AI's production-grade PDF OCR model optimized for trillion-token scale document processing pipelines.

| Property | Value |
|----------|-------|
| **Developer** | Allen Institute for AI (AI2) |
| **GitHub** | allenai/olmocr |
| **License** | Apache 2.0 |
| **Parameters** | ~8B (based on Qwen2-VL-7B) |
| **Release** | Q2 2024 |
| **OCRBench Score** | ~795 |

## Overview

OlmOCR is Allen AI's specialized vision-language model for large-scale PDF and document OCR, designed specifically for processing trillions of tokens in academic and web corpora. Built by fine-tuning Qwen2-VL-7B on curated document datasets, OlmOCR emphasizes structure preservation, reading order accuracy, and cost-effectiveness for batch processing pipelines that handle millions of documents.

The model emerged from AI2's need to OCR massive document collections for training large language models (Dolma, OLMo corpora). Traditional OCR APIs proved prohibitively expensive at scale (millions of dollars for trillion-token corpora), while open-source solutions like Tesseract struggled with complex layouts. OlmOCR bridges this gap: comparable accuracy to commercial APIs at a fraction of the cost, with full control over deployment and privacy.

OlmOCR's distinguishing feature is its emphasis on document structure preservation. Unlike models focused purely on text extraction accuracy, OlmOCR maintains hierarchical structure (sections, paragraphs, lists), reading order, and metadata (page numbers, headers, footers). This makes it ideal for building training corpora where document structure matters, not just raw text.

## Architecture

```
PDF Document
    |
    v
┌──────────────────────────────────────┐
│ PDF Rendering                        │
│ - Render PDF pages to images        │
│ - 1024-2048 resolution               │
│ - Preserve visual layout             │
└──────────┬───────────────────────────┘
           |
           v
┌──────────────────────────────────────┐
│ Vision Encoder (Qwen2-VL)            │
│ - Pre-trained ViT encoder            │
│ - Dynamic resolution support         │
│ - 2B vision parameters               │
└──────────┬───────────────────────────┘
           |
           v
┌──────────────────────────────────────┐
│ Vision-Language Adapter              │
│ - Perceiver resampler                │
│ - Compresses visual tokens           │
└──────────┬───────────────────────────┘
           |
           v
┌──────────────────────────────────────┐
│ Language Model (Qwen2-7B)            │
│ - Fine-tuned on document OCR         │
│ - Structure-aware generation         │
│ - 7B parameters                      │
└──────────┬───────────────────────────┘
           |
           v
    Structured Text Output
    (Markdown with hierarchy)
```

## Key Innovation: Structure-Preserving OCR

OlmOCR goes beyond extracting text to preserving document structure:

### Traditional OCR Output

```
INTRODUCTION
Recent advances in machine learning have enabled
models to process multimodal inputs. Our work focuses
on vision-language understanding.

METHODOLOGY
We trained a 7B parameter model on...
```

### OlmOCR Output (Structure-Aware)

```markdown
# Introduction

Recent advances in machine learning have enabled
models to process multimodal inputs. Our work focuses
on vision-language understanding.

# Methodology

We trained a 7B parameter model on...
```

**Preserved Structure:**

- Headings (H1, H2, H3)
- Paragraphs
- Lists (ordered, unordered)
- Tables (markdown format)
- Reading order
- Page breaks

## Training Pipeline

OlmOCR was fine-tuned specifically for PDF OCR:

### Base Model

- Started with Qwen2-VL-7B-Instruct
- Strong general VLM capabilities
- Dynamic resolution support

### Fine-Tuning Data

**Academic Papers (50%):**
- arXiv papers with LaTeX ground truth
- PubMed Central articles
- Conference proceedings

**Web Documents (30%):**
- HTML-to-PDF conversions
- Government documents
- Technical reports

**Books (20%):**
- Digital books with known text
- Scanned books with ground truth
- Multi-column layouts

**Total:** ~500K document pages, ~2B tokens

### Training Objectives

1. **Text Extraction:** Accurate OCR of all text
2. **Structure Preservation:** Maintain document hierarchy
3. **Reading Order:** Correct sequence across columns/sections
4. **Metadata Handling:** Page numbers, headers, footers
5. **Table Recognition:** Convert tables to markdown

## Performance

### OCR Benchmarks

| Benchmark | OlmOCR-8B | Qwen2-VL-7B | GPT-4V | Tesseract |
|-----------|-----------|-------------|--------|-----------|
| **OCRBench** | 795 | 825 | ~645 | ~450 |
| **DocVQA** | 91.2 | 94.5 | 88.4 | N/A |
| **InfographicVQA** | 72.5 | 73.5 | 70.0 | N/A |
| **TabFact** | 82.1 | 83.0 | 78.5 | N/A |

### Structure Preservation

| Metric | OlmOCR | Nougat | Marker |
|--------|--------|--------|--------|
| **Heading Detection** | 92.3% | 88.1% | 85.5% |
| **Reading Order** | 89.7% | 85.2% | 91.2% |
| **Table Accuracy** | 84.5% | 82.3% | 88.1% |
| **List Recognition** | 90.1% | 87.5% | 86.3% |

### Cost Analysis (1M Pages)

| Method | Cost | Time | Quality |
|--------|------|------|---------|
| **GPT-4V API** | $20,000 | 14 days | Excellent |
| **Adobe API** | $15,000 | 10 days | Excellent |
| **OlmOCR (self-hosted)** | $1,200 | 3 days | Very Good |
| **Tesseract** | $200 | 2 days | Moderate |

**OlmOCR is 10-15x cheaper than commercial APIs at scale.**

### Speed Comparison

| Model | Params | Pages/Hour (GPU) | Cost/1M Pages |
|-------|--------|------------------|---------------|
| OlmOCR | 8B | 600-1200 | $1,200 |
| Qwen2-VL-7B | 7B | 500-1000 | $1,500 |
| GPT-4V API | Unknown | N/A | $20,000 |
| GOT-OCR 2.0 | 1B | 2000-4000 | $600 |

## Installation

```bash
# Install dependencies
pip install transformers torch pillow accelerate

# Clone OlmOCR repository
git clone https://github.com/allenai/olmocr.git
cd olmocr

# Install OlmOCR
pip install -e .

# Optional: PDF rendering
pip install pymupdf pdf2image
```

## Quick Start

### Basic PDF OCR

```python
from olmocr import OlmOCR
from PIL import Image
import fitz  # PyMuPDF

# Load model
model = OlmOCR.from_pretrained('allenai/olmocr-8b')

# Load PDF
pdf_path = 'paper.pdf'
doc = fitz.open(pdf_path)

# Process each page
full_text = []
for page_num in range(len(doc)):
    page = doc[page_num]

    # Render page to image
    pix = page.get_pixmap(dpi=150)
    image = Image.frombytes("RGB", [pix.width, pix.height], pix.samples)

    # OCR page
    text = model.ocr(image)
    full_text.append(text)
    print(f"Processed page {page_num + 1}/{len(doc)}")

# Combine pages
result = '\n\n'.join(full_text)
with open('output.txt', 'w', encoding='utf-8') as f:
    f.write(result)
```

### Structure-Preserving OCR

```python
# Extract with structure preservation
result = model.ocr(
    image,
    mode='structured',
    preserve_headings=True,
    preserve_lists=True,
    preserve_tables=True
)

# Result is markdown with structure
print(result)
# # Section Title
#
# Paragraph text...
#
# - List item 1
# - List item 2
#
# | Col1 | Col2 |
# |------|------|
# | A    | B    |
```

### Batch PDF Processing

```python
from pathlib import Path
import multiprocessing as mp

def process_pdf(pdf_path, output_dir):
    """Process single PDF to markdown"""
    model = OlmOCR.from_pretrained('allenai/olmocr-8b')

    doc = fitz.open(pdf_path)
    pages_text = []

    for page_num in range(len(doc)):
        page = doc[page_num]
        pix = page.get_pixmap(dpi=150)
        image = Image.frombytes("RGB", [pix.width, pix.height], pix.samples)

        text = model.ocr(image, mode='structured')
        pages_text.append(f"# Page {page_num + 1}\n\n{text}")

    # Save output
    output_path = output_dir / f"{pdf_path.stem}.md"
    with open(output_path, 'w', encoding='utf-8') as f:
        f.write('\n\n'.join(pages_text))

    return str(output_path)

# Process directory of PDFs
pdf_dir = Path('pdfs/')
output_dir = Path('output_markdown/')
output_dir.mkdir(exist_ok=True)

pdf_files = list(pdf_dir.glob('*.pdf'))
print(f"Processing {len(pdf_files)} PDFs...")

# Parallel processing
with mp.Pool(processes=4) as pool:
    results = pool.starmap(
        process_pdf,
        [(pdf, output_dir) for pdf in pdf_files]
    )

print(f"Completed: {len(results)} PDFs processed")
```

### Academic Paper Pipeline

```python
# Specialized pipeline for academic papers
def process_paper(pdf_path):
    """Extract structured content from academic paper"""
    model = OlmOCR.from_pretrained('allenai/olmocr-8b')

    doc = fitz.open(pdf_path)

    sections = {
        'title': '',
        'abstract': '',
        'introduction': '',
        'methodology': '',
        'results': '',
        'conclusion': '',
        'references': ''
    }

    full_text = []
    for page_num in range(len(doc)):
        page = doc[page_num]
        pix = page.get_pixmap(dpi=150)
        image = Image.frombytes("RGB", [pix.width, pix.height], pix.samples)

        text = model.ocr(image, mode='structured')
        full_text.append(text)

    # Combine and parse sections
    paper_text = '\n\n'.join(full_text)

    # Simple section extraction (could be more sophisticated)
    lines = paper_text.split('\n')
    current_section = None

    for line in lines:
        line_lower = line.lower().strip()
        if 'abstract' in line_lower and len(line) < 20:
            current_section = 'abstract'
        elif 'introduction' in line_lower and len(line) < 20:
            current_section = 'introduction'
        elif 'method' in line_lower and len(line) < 20:
            current_section = 'methodology'
        elif 'result' in line_lower and len(line) < 20:
            current_section = 'results'
        elif 'conclusion' in line_lower and len(line) < 20:
            current_section = 'conclusion'
        elif 'reference' in line_lower and len(line) < 20:
            current_section = 'references'
        elif current_section:
            sections[current_section] += line + '\n'

    return sections

# Process paper
paper_sections = process_paper('paper.pdf')
print(f"Abstract: {paper_sections['abstract'][:200]}...")
```

### Table Extraction

```python
# Extract tables as structured data
from olmocr.table_utils import parse_markdown_table

image = Image.open('document_with_table.jpg')

# OCR with table focus
result = model.ocr(image, mode='table', output_format='markdown')

# Parse markdown table to structured data
tables = parse_markdown_table(result)

for i, table in enumerate(tables):
    print(f"Table {i+1}:")
    print(f"Columns: {table['columns']}")
    print(f"Rows: {len(table['rows'])}")
    print(f"Data: {table['rows'][:3]}")  # First 3 rows
```

## Production Deployment

### Scalable Pipeline

```python
# High-throughput pipeline with batching
from olmocr import OlmOCR
import torch
from torch.utils.data import DataLoader, Dataset

class PDFDataset(Dataset):
    def __init__(self, pdf_paths):
        self.pdf_paths = pdf_paths
        self.pages = []

        # Pre-load all pages
        for pdf_path in pdf_paths:
            doc = fitz.open(pdf_path)
            for page_num in range(len(doc)):
                self.pages.append((pdf_path, page_num))

    def __len__(self):
        return len(self.pages)

    def __getitem__(self, idx):
        pdf_path, page_num = self.pages[idx]
        doc = fitz.open(pdf_path)
        page = doc[page_num]
        pix = page.get_pixmap(dpi=150)
        image = Image.frombytes("RGB", [pix.width, pix.height], pix.samples)
        return image, pdf_path, page_num

# Setup
model = OlmOCR.from_pretrained('allenai/olmocr-8b').cuda()
pdf_paths = list(Path('pdfs/').glob('*.pdf'))

dataset = PDFDataset(pdf_paths)
dataloader = DataLoader(dataset, batch_size=8, num_workers=4)

# Process
results = {}
for batch_images, batch_paths, batch_pages in dataloader:
    texts = model.batch_ocr(batch_images)

    for text, path, page_num in zip(texts, batch_paths, batch_pages):
        if path not in results:
            results[path] = {}
        results[path][page_num] = text

# Save results
for pdf_path, pages in results.items():
    output_text = '\n\n'.join([pages[i] for i in sorted(pages.keys())])
    output_path = Path('output') / f"{pdf_path.stem}.txt"
    with open(output_path, 'w', encoding='utf-8') as f:
        f.write(output_text)
```

## Strengths

- **Cost-effective:** 10-15x cheaper than commercial APIs at scale
- **Structure preservation:** Maintains document hierarchy and reading order
- **PDF-optimized:** Designed for real-world PDF processing pipelines
- **Production-ready:** Battle-tested on trillion-token corpora
- **Open source:** Apache 2.0 license, full control
- **Privacy:** Self-hosted, no data leaves your infrastructure
- **Academic focus:** Strong on scientific papers and technical documents
- **Batch-friendly:** Optimized for high-throughput processing

## Weaknesses

- **Model size:** 8B parameters require significant GPU resources
- **Speed:** Slower than 1B models like GOT-OCR (600-1200 pages/hour vs 2000-4000)
- **OCRBench score:** Lower than Qwen2-VL-7B base model (795 vs 825)
- **PDF dependency:** Requires PDF-to-image rendering step
- **Resolution limits:** Best at 150-300 DPI, struggles with very high-res scans
- **Fine-tuning:** Specialized for documents, may underperform on scene text
- **Deployment complexity:** Requires more infrastructure than smaller models

## Best For

- **Large-scale document processing:** Millions of PDFs, trillions of tokens
- **Academic corpora:** Research papers, theses, technical reports
- **Cost-sensitive pipelines:** When API costs are prohibitive
- **Privacy-critical data:** On-premise deployment required
- **Structure preservation:** When document hierarchy matters
- **Training data creation:** Building LLM training corpora
- **Digital libraries:** University archives, research repositories
- **Government documents:** Public records, historical archives

## Comparison with Alternatives

| Feature | OlmOCR | GOT-OCR 2.0 | Ocean-OCR | Marker |
|---------|--------|-------------|-----------|--------|
| **Params** | 8B | 1B | 3B | N/A |
| **OCRBench** | 795 | 780 | ~820 | N/A |
| **Speed (pages/hour)** | 600-1200 | 2000-4000 | 1000-2000 | 1500-3000 |
| **Structure** | Excellent | Good | Very Good | Excellent |
| **Cost** | Medium | Low | Low | Very Low |
| **License** | Apache 2.0 | Apache 2.0 | Apache 2.0 | AGPL |

## Real-World Usage

OlmOCR has been used to process:

- **Dolma Corpus:** 3+ trillion tokens for OLMo LLM training
- **arXiv Papers:** Millions of academic papers
- **Government Archives:** Historical documents and reports
- **Digital Libraries:** University research repositories

## See Also

- [OCR-Specialized VLMs Overview](overview.md) — OCR-specialized model landscape
- [GOT-OCR 2.0](got-ocr.md) — Faster 1B alternative
- [Ocean-OCR](ocean-ocr.md) — 3B efficient alternative
- [Qwen2-VL](../general-purpose/qwen-vl.md) — Base model for OlmOCR
- [DeepSeek-VL2](deepseek-ocr.md) — MoE architecture for efficiency

## Sources

- [OlmOCR GitHub](https://github.com/allenai/olmocr)
- [OlmOCR on Hugging Face](https://huggingface.co/allenai/olmocr-8b)
- [AI2 Dolma Blog Post](https://blog.allenai.org/dolma-3-trillion-tokens-open-llm-corpus-9a0ff4b8da64)
- [OLMo Technical Report](https://arxiv.org/abs/2402.00838)
