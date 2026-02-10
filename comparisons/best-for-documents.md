# Best OCR for Documents

> Top picks for document digitization, including invoices, contracts, books, and business documents.

## Comparison Table

| Model | Type | Accuracy | Speed | Cost | Layout | Tables | Best For |
|-------|------|----------|-------|------|--------|--------|----------|
| **AWS Textract** | API | Excellent | Fast | $$$ | Yes | Yes | Production, forms |
| **Azure Document Intelligence** | API | Excellent | Fast | $$$ | Yes | Yes | Enterprise |
| **GOT-OCR 2.0** | VLM (1B) | Very Good | Very Fast | $ | Basic | Yes | Self-hosted |
| **OlmOCR** | VLM (8B) | Very Good | Medium | $$ | Excellent | Yes | Large-scale PDFs |
| **Ocean-OCR** | VLM (3B) | Very Good | Fast | $ | Good | Yes | Balanced |
| **PaddleOCR v4** | Deep Learning | Very Good | Fast | $ | Yes | Yes | Open source |
| **Surya** | Deep Learning | Good | Medium | $ | Excellent | Yes | Multi-lingual |
| **TrOCR** | Transformer | Very Good | Slow | $ | No | No | Handwriting |
| **Tesseract v5** | LSTM | Good | Medium | Free | Basic | No | CPU-only |
| **docTR** | Deep Learning | Good | Fast | $ | Yes | Basic | PyTorch |

**Legend:** $ = Self-hosted GPU cost, $$ = Higher GPU/compute, $$$ = Pay-per-use API

## Recommendations

### Best Overall: AWS Textract

**Use when:** Production application, need reliability, forms/invoices

- Industry-leading accuracy on structured documents
- Excellent form extraction (key-value pairs)
- Table detection and structure preservation
- Pre-built models for receipts, invoices, IDs
- Scalable infrastructure, no deployment needed
- Cons: Expensive at scale, vendor lock-in

**Pricing:** ~$1.50/1000 pages (standard), ~$50/1000 pages (forms)

### Best Open Source: PaddleOCR v4

**Use when:** Self-hosted, production-grade, cost-sensitive

- State-of-the-art accuracy among open-source options
- Complete pipeline: detection + recognition + layout + tables
- Ultra-lightweight mobile models (~15MB)
- 80+ languages supported
- Active development, large community
- Cons: PaddlePaddle framework less common than PyTorch

**Cost:** GPU compute only (~$0.20/1000 pages self-hosted)

### Best for PDFs: OlmOCR

**Use when:** Large-scale PDF processing, academic papers, structure matters

- Optimized for PDF document understanding
- Excellent structure preservation (headings, lists, hierarchy)
- Reading order accuracy
- Cost-effective for millions of pages (10-15x cheaper than APIs)
- Battle-tested on trillion-token corpora
- Cons: 8B parameters require significant GPU resources

**Cost:** ~$1.20/1M pages (self-hosted GPU)

### Best Lightweight: GOT-OCR 2.0

**Use when:** Fast deployment, formula-heavy documents, resource constraints

- Compact 1B parameters, easy to deploy
- Fast inference (0.2-0.5 sec/page)
- Excellent formula recognition (LaTeX output)
- Multiple output formats (text, LaTeX, markdown)
- Runs on consumer GPUs (6-8GB VRAM)
- Cons: 1024x1024 resolution limit, less accurate than larger models

**Cost:** ~$0.60/1M pages (self-hosted GPU)

### Best for Multi-Language: Surya

**Use when:** 90+ languages, reading order critical, structured documents

- 90+ languages out of the box
- Complete pipeline with reading order detection
- Layout analysis and table recognition
- Document-focused architecture
- Native PDF support
- Cons: GPL license (code) + non-commercial weights

**Cost:** ~$0.80/1M pages (self-hosted GPU)

### Best for Handwriting: TrOCR

**Use when:** Handwritten documents, historical texts, fine-tuning needed

- State-of-the-art on handwritten text benchmarks
- Pre-trained on massive corpora
- Hugging Face integration
- Fine-tunable for custom domains
- Both printed and handwritten models
- Cons: Line-level only (no detection), slower inference

**Cost:** ~$1.50/1M pages (self-hosted GPU)

### Best CPU-Only: Tesseract v5

**Use when:** No GPU available, budget constrained, simple documents

- Runs anywhere (CPU-only)
- 100+ languages
- Mature, stable, well-documented
- No deployment complexity
- Flexible output (text, hOCR, PDF)
- Cons: Lower accuracy, struggles with complex layouts

**Cost:** CPU compute only (~$0.20/1000 pages)

### Best for Enterprise: Azure Document Intelligence

**Use when:** Enterprise deployment, compliance requirements, complex workflows

- Comprehensive document understanding
- Custom model training with UI
- Pre-built models for invoices, receipts, IDs, tax forms
- Enterprise SLAs and support
- Compliance certifications (HIPAA, SOC, ISO)
- Cons: Expensive, Microsoft ecosystem lock-in

**Pricing:** ~$1.50/1000 pages (standard), ~$50/1000 pages (custom)

## Decision Guide

### By Use Case

#### Invoices & Receipts
1. **AWS Textract** (pre-built models)
2. **Azure Document Intelligence** (custom training)
3. **PaddleOCR v4** (self-hosted alternative)

#### Academic Papers & Books
1. **OlmOCR** (structure preservation)
2. **GOT-OCR 2.0** (formulas)
3. **Surya** (multi-lingual)

#### Historical Documents
1. **TrOCR** (handwriting)
2. **Tesseract v5** (fine-tuned models)
3. **Surya** (layout understanding)

#### Business Documents (Contracts, Reports)
1. **Azure Document Intelligence** (enterprise)
2. **AWS Textract** (production)
3. **PaddleOCR v4** (self-hosted)

#### Multi-Language Documents
1. **Surya** (90+ languages)
2. **PaddleOCR v4** (80+ languages)
3. **Tesseract v5** (100+ languages)

### By Volume

#### Low Volume (<10K pages/month)
- **AWS Textract** or **Azure Document Intelligence** (APIs)
- No infrastructure management
- Pay only for what you use

#### Medium Volume (10K-1M pages/month)
- **PaddleOCR v4** or **GOT-OCR 2.0** (self-hosted)
- Cost-effective at this scale
- Good accuracy-speed trade-off

#### High Volume (>1M pages/month)
- **OlmOCR** or **PaddleOCR v4** (self-hosted)
- Significant cost savings vs APIs
- Amortize GPU infrastructure costs

### By Budget

#### Budget Constrained
1. **Tesseract v5** (free, CPU-only)
2. **PaddleOCR v4** (open source, efficient)
3. **GOT-OCR 2.0** (lightweight)

#### Moderate Budget
1. **PaddleOCR v4** (self-hosted GPU)
2. **Surya** (self-hosted GPU)
3. **Ocean-OCR** (self-hosted GPU)

#### High Budget
1. **AWS Textract** (API)
2. **Azure Document Intelligence** (API)
3. **OlmOCR** (large-scale self-hosted)

### By Infrastructure

#### No GPU Available
- **Tesseract v5** (CPU-only)
- **API Services** (AWS, Azure, Google)

#### Consumer GPU (6-8GB VRAM)
- **GOT-OCR 2.0** (1B params)
- **Ocean-OCR** (3B params)
- **PaddleOCR v4 Mobile** (lightweight)

#### Server GPU (16-24GB VRAM)
- **OlmOCR** (8B params)
- **Any of the above** (batch processing)
- **PaddleOCR v4 Server** (high accuracy)

### By Accuracy Requirements

#### Highest Accuracy
1. **AWS Textract** (commercial)
2. **Azure Document Intelligence** (commercial)
3. **OlmOCR** (self-hosted)

#### Balanced Accuracy/Speed
1. **PaddleOCR v4**
2. **Ocean-OCR**
3. **GOT-OCR 2.0**

#### Good Enough
1. **Tesseract v5**
2. **docTR**
3. **Surya**

## Quick Comparison: Commercial vs Open Source

### Commercial APIs (AWS Textract, Azure Document Intelligence)

**Pros:**
- Highest accuracy
- Zero deployment complexity
- Scalable infrastructure
- Pre-built models for common document types
- Enterprise support and SLAs

**Cons:**
- Expensive at scale ($1-50/1000 pages)
- Vendor lock-in
- Data privacy concerns (sends to cloud)
- Limited customization

### Open Source VLMs (GOT-OCR 2.0, OlmOCR, Ocean-OCR)

**Pros:**
- Cost-effective at scale ($0.60-1.20/1M pages)
- Full control and customization
- Privacy (self-hosted)
- No vendor lock-in
- Strong accuracy (competitive with APIs)

**Cons:**
- Requires GPU infrastructure
- Deployment complexity
- Need ML expertise
- Slower than APIs on small volumes

### Traditional Open Source (PaddleOCR, Tesseract)

**Pros:**
- Mature, stable, well-documented
- Large communities
- Flexible deployment (CPU/GPU)
- Very cost-effective

**Cons:**
- Lower accuracy than VLMs/APIs
- More preprocessing needed
- Complex pipeline management

## See Also

- [Best for Scenes](best-for-scenes.md) — Scene text detection
- [Best for Handwriting](best-for-handwriting.md) — Handwritten text recognition
- [Best Low Cost](best-low-cost.md) — Budget-friendly options
- [Open Source vs API](open-source-vs-api.md) — Detailed comparison
