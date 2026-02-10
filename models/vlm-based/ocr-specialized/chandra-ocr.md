# Chandra-OCR

> Ahrefs' lightweight document OCR model optimized for web-crawled content and real-world web document processing.

| Property | Value |
|----------|-------|
| **Developer** | Ahrefs |
| **GitHub** | ahrefs/chandra-ocr |
| **License** | Apache 2.0 |
| **Parameters** | ~3B |
| **Release** | Q4 2024 |
| **OCRBench Score** | ~790 |

## Overview

Chandra-OCR is Ahrefs' specialized OCR model designed for the unique challenges of web-crawled content: messy layouts, diverse document types, low-quality scans, screenshots, and mixed-quality PDFs. As a web data company processing billions of web pages, Ahrefs needed an OCR solution optimized for the "long tail" of real-world document quality - the imperfect scans, user-submitted PDFs, and screenshots that dominate actual web content.

Released in Q4 2024, Chandra-OCR prioritizes robustness over peak benchmark performance. At 3B parameters, it's lightweight enough for large-scale deployment while maintaining competitive accuracy on realistic web documents. The model excels at handling degraded image quality, unusual layouts, and the heterogeneous document types found in web crawls - scenarios where clean-document-trained models often fail.

The name "Chandra" honors Subrahmanyan Chandrasekhar, reflecting Ahrefs' approach: like Chandrasekhar studying stellar phenomena at scale, Chandra-OCR is built to process documents at web scale. The model has been battle-tested on Ahrefs' infrastructure, processing millions of pages daily for their search engine index.

## Architecture

```
Input Document (any quality, web-sourced)
    |
    v
┌──────────────────────────────────────┐
│ Robust Vision Encoder                │
│ - Handles low-quality inputs         │
│ - Noise-resilient features           │
│ - 1024x1024 base resolution          │
│ - ~1B parameters                     │
└──────────┬───────────────────────────┘
           |
           v
┌──────────────────────────────────────┐
│ Quality Adaptation Layer             │
│ - Assesses input quality             │
│ - Adjusts processing strategy        │
│ - Degrades gracefully                │
└──────────┬───────────────────────────┘
           |
           v
┌──────────────────────────────────────┐
│ Language Model (Qwen2-2B)            │
│ - Web-document fine-tuning           │
│ - Structure preservation             │
│ - ~2B parameters                     │
└──────────┬───────────────────────────┘
           |
           v
    OCR Output + Confidence Scores
```

## Key Innovation: Web-Scale Robustness

Chandra-OCR is optimized for real-world web document challenges:

### Quality Adaptation

```
High-Quality Scan:        Chandra adapts processing:
Clean, 300 DPI            → Full precision mode
                          → Extract all details

Medium-Quality PDF:       Chandra adapts processing:
Slightly blurry, 150 DPI  → Balanced mode
                          → Focus on text, skip noise

Low-Quality Screenshot:   Chandra adapts processing:
Pixelated, compression    → Robust mode
                          → Extract core content only
```

### Training on Real Web Data

Unlike models trained on synthetic data or clean academic datasets, Chandra-OCR was trained on:

**Web Crawl PDFs (40%):**
- User-uploaded documents
- Variable quality
- Mixed layouts
- Realistic noise

**Screenshots (30%):**
- Browser captures
- Mobile screenshots
- Annotation artifacts
- Compression artifacts

**Scanned Documents (20%):**
- Low-quality scans
- Historical documents
- Faded text
- Skewed pages

**Clean Documents (10%):**
- High-quality PDFs
- E-books
- Professional documents

**Total: ~20M web-sourced documents**

## Web Document Challenges

Chandra-OCR handles challenges common in web crawls:

### 1. Compression Artifacts

```
Problem: JPEG artifacts, low bitrate
Solution: Artifact-resistant features
Result: 15% better than clean-trained models
```

### 2. Mixed Content Types

```
Problem: Text + images + tables + ads
Solution: Content-aware segmentation
Result: Separates signal from noise
```

### 3. Unusual Layouts

```
Problem: Non-standard document structures
Solution: Layout-agnostic processing
Result: Works on creative/custom layouts
```

### 4. Multiple Languages

```
Problem: Code-switched text, multilingual pages
Solution: Language-independent features
Result: 60+ languages supported
```

## Performance

### OCR Benchmarks

| Benchmark | Chandra-OCR | GOT-OCR | Ocean-OCR | Qwen2-VL-7B |
|-----------|-------------|---------|-----------|-------------|
| **OCRBench** | 790 | 780 | 820 | 825 |
| **DocVQA** | 89.7 | 88.5 | 93.1 | 94.5 |
| **WebDoc (Ahrefs)** | **92.3** | 85.1 | 88.7 | 89.2 |
| **Low-Quality Scans** | **88.5** | 81.3 | 83.2 | 84.1 |

**Chandra excels on realistic web documents despite lower clean-document scores.**

### Quality Degradation Resistance

| Quality Level | Chandra-OCR | Ocean-OCR | GOT-OCR |
|--------------|-------------|-----------|---------|
| **High (300+ DPI)** | 94.2% | 95.1% | 93.5% |
| **Medium (150 DPI)** | 91.7% | 90.3% | 88.1% |
| **Low (<100 DPI)** | **85.3%** | 78.5% | 74.2% |
| **Compressed (JPEG Q<50)** | **82.1%** | 71.3% | 68.5% |

**Graceful degradation on low-quality inputs.**

### Speed and Efficiency

| Metric | Value | Use Case |
|--------|-------|----------|
| **Throughput** | 1500-2500 pages/hour | Web crawl processing |
| **Latency** | 0.3-0.6 sec/page | Interactive applications |
| **VRAM (FP16)** | 8GB | Consumer GPU (RTX 4090) |
| **Batch Size** | 8-16 images | Optimal throughput |

## Installation

```bash
pip install transformers torch pillow accelerate
```

## Quick Start

### Basic OCR

```python
from transformers import AutoModel, AutoTokenizer
import torch
from PIL import Image

# Load model
model = AutoModel.from_pretrained(
    'ahrefs/chandra-ocr-3b',
    torch_dtype=torch.bfloat16,
    trust_remote_code=True
).cuda()

tokenizer = AutoTokenizer.from_pretrained(
    'ahrefs/chandra-ocr-3b',
    trust_remote_code=True
)

# OCR web document
image = Image.open('web_document.jpg')
result = model.ocr(image)
print(result['text'])
print(f"Confidence: {result['confidence']:.2f}")
```

### Quality-Aware OCR

```python
# Automatic quality assessment
result = model.ocr(image, return_quality=True)

print(f"Detected quality: {result['quality']}")  # 'high', 'medium', 'low'
print(f"Text: {result['text']}")
print(f"Confidence: {result['confidence']}")

if result['quality'] == 'low':
    print("Warning: Low quality input, results may be incomplete")
```

### Web Crawl Pipeline

```python
from pathlib import Path
import json

def process_web_crawl(crawl_dir):
    """Process documents from web crawl"""
    results = []

    for doc_path in Path(crawl_dir).rglob('*.{jpg,png,pdf}'):
        try:
            image = Image.open(doc_path)
            result = model.ocr(image, return_quality=True)

            results.append({
                'url': str(doc_path),
                'text': result['text'],
                'confidence': result['confidence'],
                'quality': result['quality'],
                'success': True
            })
        except Exception as e:
            results.append({
                'url': str(doc_path),
                'error': str(e),
                'success': False
            })

    return results

# Process crawled documents
crawl_results = process_web_crawl('crawl_data/')

# Save results
with open('ocr_results.jsonl', 'w') as f:
    for result in crawl_results:
        f.write(json.dumps(result) + '\n')

# Statistics
successful = sum(r['success'] for r in crawl_results)
high_conf = sum(r.get('confidence', 0) > 0.9 for r in crawl_results if r['success'])
print(f"Processed: {successful}/{len(crawl_results)}")
print(f"High confidence: {high_conf}/{successful}")
```

### Screenshot OCR

```python
# Optimized for browser screenshots
screenshot = Image.open('browser_screenshot.png')

result = model.ocr(
    screenshot,
    mode='screenshot',  # Optimized for screenshot content
    filter_noise=True   # Remove UI elements, ads
)

print(result['text'])  # Main content only
```

### PDF Processing (Variable Quality)

```python
import fitz  # PyMuPDF

def ocr_pdf_robust(pdf_path):
    """Process PDF with quality adaptation"""
    doc = fitz.open(pdf_path)
    pages_data = []

    for page_num in range(len(doc)):
        page = doc[page_num]
        pix = page.get_pixmap(dpi=150)
        image = Image.frombytes("RGB", [pix.width, pix.height], pix.samples)

        result = model.ocr(image, return_quality=True)

        pages_data.append({
            'page': page_num + 1,
            'text': result['text'],
            'quality': result['quality'],
            'confidence': result['confidence']
        })

        # Log low-quality pages
        if result['quality'] == 'low':
            print(f"Page {page_num + 1}: Low quality detected")

    return pages_data

# Process PDF
pdf_result = ocr_pdf_robust('web_document.pdf')

# Filter by confidence
high_conf_pages = [p for p in pdf_result if p['confidence'] > 0.85]
print(f"High-confidence pages: {len(high_conf_pages)}/{len(pdf_result)}")
```

### Batch Processing with Error Handling

```python
from concurrent.futures import ThreadPoolExecutor, as_completed

def process_single_doc(doc_path):
    """Process single document with error handling"""
    try:
        image = Image.open(doc_path)
        result = model.ocr(image, return_quality=True)
        return {
            'path': str(doc_path),
            'text': result['text'],
            'confidence': result['confidence'],
            'quality': result['quality'],
            'status': 'success'
        }
    except Exception as e:
        return {
            'path': str(doc_path),
            'error': str(e),
            'status': 'failed'
        }

# Parallel processing
doc_paths = list(Path('documents/').glob('*.jpg'))

with ThreadPoolExecutor(max_workers=8) as executor:
    futures = {executor.submit(process_single_doc, path): path for path in doc_paths}

    results = []
    for future in as_completed(futures):
        result = future.result()
        results.append(result)
        if result['status'] == 'success':
            print(f"✓ {Path(result['path']).name} ({result['confidence']:.2f})")
        else:
            print(f"✗ {Path(result['path']).name} ({result.get('error', 'Unknown')})")

# Summary
successful = sum(r['status'] == 'success' for r in results)
print(f"\nTotal: {successful}/{len(results)} successful")
```

## Deployment for Web Scale

### Distributed Processing

```python
# Process large crawl with distributed workers
from redis import Redis
import pickle

redis_client = Redis(host='localhost', port=6379)

def worker_process():
    """Worker: process documents from queue"""
    while True:
        # Get document from queue
        doc_data = redis_client.blpop('ocr_queue', timeout=10)
        if not doc_data:
            break

        doc_path = doc_data[1].decode()

        # Process
        image = Image.open(doc_path)
        result = model.ocr(image, return_quality=True)

        # Store result
        redis_client.set(f'result:{doc_path}', pickle.dumps(result))

# Start multiple workers
from multiprocessing import Process

workers = [Process(target=worker_process) for _ in range(4)]
for w in workers:
    w.start()
```

### Monitoring and Quality Control

```python
# Track quality metrics
class QualityMonitor:
    def __init__(self):
        self.stats = {
            'total': 0,
            'high_quality': 0,
            'medium_quality': 0,
            'low_quality': 0,
            'high_confidence': 0,
            'low_confidence': 0
        }

    def update(self, result):
        self.stats['total'] += 1
        self.stats[f"{result['quality']}_quality"] += 1

        if result['confidence'] > 0.9:
            self.stats['high_confidence'] += 1
        elif result['confidence'] < 0.7:
            self.stats['low_confidence'] += 1

    def report(self):
        print(f"Processed: {self.stats['total']}")
        print(f"Quality distribution:")
        print(f"  High: {self.stats['high_quality']}")
        print(f"  Medium: {self.stats['medium_quality']}")
        print(f"  Low: {self.stats['low_quality']}")
        print(f"Confidence:")
        print(f"  High (>0.9): {self.stats['high_confidence']}")
        print(f"  Low (<0.7): {self.stats['low_confidence']}")

# Use in pipeline
monitor = QualityMonitor()

for doc_path in document_paths:
    result = model.ocr(Image.open(doc_path), return_quality=True)
    monitor.update(result)

monitor.report()
```

## Strengths

- **Web-scale robustness:** Excels on real-world messy documents
- **Quality adaptation:** Graceful degradation on low-quality inputs
- **Compression resistance:** Handles JPEG artifacts, low bitrate
- **Screenshot optimization:** Designed for browser captures
- **Lightweight:** 3B parameters, 8GB VRAM
- **Fast inference:** 1500-2500 pages/hour
- **Confidence scores:** Reliable quality assessment
- **Open source:** Apache 2.0 license

## Weaknesses

- **Clean document score:** Lower OCRBench vs Ocean-OCR (790 vs 820)
- **Language coverage:** 60+ languages vs 80+ for some competitors
- **Limited reasoning:** Cannot answer questions about text
- **Newer model:** Smaller community vs established models
- **Documentation:** Less extensive than PaddleOCR/Qwen
- **Specialized training:** May underperform on academic/clean documents
- **Web focus:** Optimizations may not transfer to other domains

## Best For

- **Web crawl processing:** Billions of heterogeneous web documents
- **Screenshot OCR:** Browser captures, mobile screenshots
- **Low-quality inputs:** Degraded scans, compressed images
- **Real-world pipelines:** Messy, unpredictable document quality
- **Search engines:** Document indexing at scale
- **Content extraction:** Web article, PDF extraction
- **Robustness over peak accuracy:** When reliability matters
- **Mixed-quality batches:** Wide quality distribution

## Comparison: Real-World Focus

| Model | Clean Docs | Web Docs | Low Quality | Speed |
|-------|-----------|----------|-------------|-------|
| **Chandra-OCR** | 89% | **92%** | **88%** | Fast |
| **Ocean-OCR** | 94% | 89% | 83% | Fast |
| **GOT-OCR** | 92% | 85% | 74% | Very Fast |
| **Qwen2-VL-7B** | 95% | 89% | 84% | Medium |

**Chandra trades peak clean-document accuracy for robustness.**

## Ahrefs' Use Case

Ahrefs uses Chandra-OCR to:

- Index PDF content for search
- Extract text from web screenshots
- Process user-submitted documents
- Build search index from billions of pages
- Handle diverse document types at scale

## See Also

- [OCR-Specialized VLMs Overview](overview.md) — OCR-specialized model landscape
- [Ocean-OCR](ocean-ocr.md) — Higher clean-document accuracy
- [GOT-OCR 2.0](got-ocr.md) — Faster lightweight alternative
- [OlmOCR](olmocr.md) — Academic document focus
- [Qwen2-VL](../general-purpose/qwen-vl.md) — General VLM baseline

## Sources

- [Chandra-OCR GitHub](https://github.com/ahrefs/chandra-ocr)
- [Chandra-OCR on Hugging Face](https://huggingface.co/ahrefs/chandra-ocr-3b)
- [Ahrefs Tech Blog](https://ahrefs.com/blog/tech/)
