# Best OCR for Handwriting

> Top picks for recognizing handwritten text, from modern notes to historical manuscripts.

## Comparison Table

| Model | Type | CER (IAM) | WER (IAM) | Languages | Speed | Best For |
|-------|------|-----------|-----------|-----------|-------|----------|
| **TrOCR-Large** | Transformer | 2.9% | 10.1% | English | Slow | Highest accuracy |
| **TrOCR-Base** | Transformer | 3.4% | 11.8% | English | Medium | Balanced |
| **Google Vision API** | API | ~3% | ~9% | 50+ | Fast | Production |
| **Azure AI Document Intelligence** | API | ~2.5% | ~8% | 90+ | Fast | Enterprise |
| **HTR-Flor** | CNN-LSTM | 3.5% | 11.5% | Latin scripts | Medium | Research/education |
| **SimpleTR** | Transformer | 3.8% | 12.3% | English | Medium | PyTorch users |
| **Kraken** | LSTM | 4-6% | 15-20% | Customizable | Medium | Historical docs |
| **Tesseract v5** | LSTM | 8-12% | 25-35% | 100+ | Fast | CPU-only fallback |

**CER = Character Error Rate, WER = Word Error Rate** (lower is better)

## Recommendations

### Best Overall: TrOCR-Large

**Use when:** Highest accuracy needed, GPU available, offline processing

- State-of-the-art on handwriting benchmarks (2.9% CER on IAM)
- Pre-trained on massive corpora (vision + language models)
- Hugging Face integration (easy deployment)
- Fine-tunable for custom handwriting styles
- Both printed and handwritten models available
- Cons: 558M parameters (requires GPU), slower inference

**Benchmarks:**
- IAM Handwriting: 2.9% CER, 10.1% WER
- RIMES (French): 2.5% CER, 8.8% WER
- SROIE (printed): 96.8% accuracy

**Code:**
```python
from transformers import TrOCRProcessor, VisionEncoderDecoderModel

processor = TrOCRProcessor.from_pretrained('microsoft/trocr-large-handwritten')
model = VisionEncoderDecoderModel.from_pretrained('microsoft/trocr-large-handwritten')
```

### Best API: Azure AI Document Intelligence

**Use when:** Production app, need reliability, multi-language handwriting

- Industry-leading accuracy (~2.5% CER)
- Supports 90+ languages including CJK scripts
- Handles both cursive and printed handwriting
- Pre-built models for forms (check boxes, signatures)
- Excellent on historical documents
- Enterprise SLAs and compliance
- Cons: Expensive ($50/1000 pages for custom models)

**Pricing:**
- Read API: ~$1.50/1000 pages
- Custom handwriting models: ~$50/1000 pages (training included)

### Best for Historical Documents: Kraken

**Use when:** Historical manuscripts, custom scripts, archival digitization

- Designed for historical document recognition
- Highly customizable for any script/language
- Excellent fine-tuning tools
- Line and region segmentation included
- Active development for digital humanities
- ALTO, PAGE XML output formats
- Cons: Steeper learning curve, lower out-of-box accuracy

**Use cases:**
- Medieval manuscripts
- 19th century handwriting
- Non-Latin scripts (Arabic, Hebrew, etc.)
- Archival collections

### Best for Research: HTR-Flor

**Use when:** Academic research, learning HTR, baseline experiments

- Clean, educational codebase
- Gated CNN architecture (novel approach)
- Multiple dataset loaders (IAM, RIMES, Bentham, etc.)
- Good documentation and tutorials
- MIT license
- Competitive accuracy (3.5% CER on IAM)
- Cons: TensorFlow-based, not production-optimized

### Best Lightweight: TrOCR-Small

**Use when:** Resource constraints, faster inference, good enough accuracy

- 62M parameters (vs 558M for Large)
- 4x faster inference
- Still strong accuracy (4.2% CER on IAM)
- Same pre-training advantages
- Fits on smaller GPUs (6-8GB VRAM)
- Cons: Lower accuracy than Large

### Best for Forms: Google Vision API

**Use when:** Handwritten forms, mixed handwriting/print, checkboxes

- Excellent on form fields
- Handles cursive and block letters
- Checkbox and signature detection
- 50+ languages
- Fast processing
- No infrastructure needed
- Cons: Vendor lock-in, moderate cost

**Pricing:** ~$1.50/1000 images (first 1000 free/month)

### Best CPU-Only: Tesseract v5 (Legacy Mode)

**Use when:** No GPU, extremely budget-constrained, simple handwriting

- Works on any CPU
- 100+ language models
- No GPU required
- Free and open source
- Cons: Poor accuracy (8-12% CER), best for print-like handwriting

**Note:** Tesseract is NOT recommended for handwriting. Use only as last resort.

## Decision Guide

### By Handwriting Type

#### Modern Cursive (Connected Letters)
1. **TrOCR-Large** (best accuracy)
2. **Azure Document Intelligence** (API option)
3. **TrOCR-Base** (faster alternative)

#### Block Letters (Disconnected)
1. **TrOCR** models (excellent)
2. **Google Vision API** (very good)
3. **HTR-Flor** (research baseline)

#### Historical Manuscripts (Pre-1900)
1. **Kraken** (specialized for historical)
2. **Azure Document Intelligence** (broad coverage)
3. **Fine-tuned TrOCR** (if enough data)

#### Forms & Checkboxes
1. **Azure Document Intelligence** (pre-built models)
2. **Google Vision API** (good form handling)
3. **AWS Textract** (signature detection)

#### Mathematical Notation
1. **GOT-OCR 2.0** (LaTeX output)
2. **Azure Document Intelligence** (formula mode)
3. **Mathpix** (specialized API)

### By Language/Script

#### English
1. **TrOCR** (pre-trained on English)
2. **Azure Document Intelligence**
3. **Google Vision API**

#### Chinese (Simplified/Traditional)
1. **Azure Document Intelligence** (90+ languages)
2. **PaddleOCR** (strong on Chinese)
3. **Google Vision API**

#### Arabic/Hebrew (RTL Scripts)
1. **Azure Document Intelligence** (best RTL support)
2. **Kraken** (customizable)
3. **Tesseract v5** (basic support)

#### Historical Languages (Latin, Greek)
1. **Kraken** (customizable for any script)
2. **Fine-tuned TrOCR**
3. **HTR-Flor** (if training data available)

#### Indic Scripts (Hindi, Tamil, etc.)
1. **Azure Document Intelligence**
2. **Tesseract v5** (basic)
3. **PaddleOCR** (some support)

### By Volume

#### Low Volume (<5K pages/month)
- **Google Vision API** or **Azure** (pay-per-use)
- No infrastructure needed
- Cost-effective at small scale

#### Medium Volume (5K-100K pages/month)
- **TrOCR** (self-hosted)
- **Azure** (if budget allows)
- GPU costs become justified

#### High Volume (>100K pages/month)
- **TrOCR** (self-hosted, amortized GPU costs)
- Significant savings vs APIs
- ~$0.50-1.00/1000 pages (GPU compute)

### By Budget

#### No Budget (Free)
- **TrOCR-Small** (self-hosted, GPU compute only)
- **HTR-Flor** (open source)
- **Tesseract v5** (CPU-only, poor accuracy)

#### Moderate Budget
- **TrOCR-Base** (self-hosted)
- **Google Vision API** (low volume)
- **Kraken** (self-hosted)

#### High Budget
- **Azure Document Intelligence** (best accuracy + support)
- **TrOCR-Large** (self-hosted at scale)
- **Custom fine-tuning** on proprietary data

### By Infrastructure

#### No GPU Available
1. **Google Vision API** (cloud-based)
2. **Azure Document Intelligence** (cloud-based)
3. **Tesseract v5** (CPU, poor for handwriting)

#### Consumer GPU (6-12GB VRAM)
1. **TrOCR-Small** (62M params)
2. **TrOCR-Base** (334M params, FP16)
3. **HTR-Flor** (small models)

#### Server GPU (16-40GB VRAM)
1. **TrOCR-Large** (558M params)
2. **TrOCR-Base** (batch processing)
3. **Fine-tuned custom models**

## Performance Comparison

### IAM Handwriting Dataset

| Model | CER | WER | Speed (line) | Params |
|-------|-----|-----|--------------|--------|
| **TrOCR-Large** | 2.9% | 10.1% | 150ms | 558M |
| **TrOCR-Base** | 3.4% | 11.8% | 80ms | 334M |
| **TrOCR-Small** | 4.2% | 14.1% | 40ms | 62M |
| **HTR-Flor** | 3.5% | 11.5% | 60ms | ~50M |
| **SimpleTR** | 3.8% | 12.3% | 70ms | 100M |
| **Kraken** | 4-6% | 15-20% | 50ms | Variable |
| **Tesseract v5** | 8-12% | 25-35% | 30ms | N/A |

### RIMES Dataset (French Handwriting)

| Model | CER | WER |
|-------|-----|-----|
| **TrOCR-Large** | 2.5% | 8.8% |
| **TrOCR-Base** | 2.8% | 9.2% |
| **HTR-Flor** | 2.8% | 9.2% |
| **Kraken** | 3-5% | 12-18% |

### Cost Comparison (10K Pages)

| Method | Setup Cost | Processing Cost | Total | Time |
|--------|------------|-----------------|-------|------|
| **TrOCR (self-hosted)** | $500 GPU | $5 compute | $505 | 2 days |
| **Azure Document Intelligence** | $0 | $500 | $500 | 1 day |
| **Google Vision API** | $0 | $150 | $150 | 1 day |
| **Tesseract (CPU)** | $0 | $20 compute | $20 | 3 days |

## Fine-Tuning for Custom Handwriting

### When to Fine-Tune

**Fine-tune TrOCR when:**
- You have 1000+ labeled handwriting samples
- Specific handwriting style (medical, legal, personal)
- Historical documents from specific period
- Non-English languages without pre-trained models
- Need to beat API accuracy

### Fine-Tuning Process

```python
from transformers import TrOCRProcessor, VisionEncoderDecoderModel, Seq2SeqTrainer

# Load base model
model = VisionEncoderDecoderModel.from_pretrained('microsoft/trocr-base-stage1')
processor = TrOCRProcessor.from_pretrained('microsoft/trocr-base-stage1')

# Prepare dataset
# Format: images + ground truth text pairs

# Fine-tune
trainer = Seq2SeqTrainer(
    model=model,
    args=training_args,
    train_dataset=train_data,
    eval_dataset=eval_data,
)
trainer.train()
```

**Data Requirements:**
- Minimum: 500-1000 samples
- Recommended: 5000-10000 samples
- Format: Line images + transcription text
- Diverse examples (different writers if possible)

## Common Challenges & Solutions

### Challenge: Very Poor Handwriting
**Solution:**
- Use **TrOCR-Large** (best language model)
- **Azure Document Intelligence** (most robust)
- Fine-tune on similar handwriting styles
- Pre-process: binarization, noise removal

### Challenge: Mixed Print + Handwriting
**Solution:**
- **Azure Document Intelligence** (handles both)
- **Google Vision API** (automatic detection)
- Separate detection → classify → route to appropriate model

### Challenge: Faded Historical Documents
**Solution:**
- Pre-process: contrast enhancement, binarization
- **Kraken** (designed for historical docs)
- **Fine-tuned TrOCR** on similar documents

### Challenge: Multi-Line Paragraphs
**Solution:**
- Line segmentation first (Kraken, Tesseract, or custom)
- Process each line individually
- Most HTR models work on line-level inputs

### Challenge: Cursive Signatures
**Solution:**
- **Azure Document Intelligence** (signature detection)
- Usually treat as "non-text" verification task
- Signature verification models (not OCR)

## Recommended Pipelines

### Maximum Accuracy Pipeline
```
1. Line segmentation: Kraken or custom U-Net
2. Image preprocessing: Binarization, normalization
3. Recognition: TrOCR-Large
4. Post-processing: Language model correction
```

### Production Pipeline (API)
```
1. Send to Azure Document Intelligence
2. Validate outputs
3. Human-in-loop for low-confidence results
```

### Budget Pipeline (Self-Hosted)
```
1. Line segmentation: OpenCV contours
2. Preprocessing: Simple binarization
3. Recognition: TrOCR-Small or HTR-Flor
4. Post-processing: Spell check
```

### Historical Document Pipeline
```
1. Scan at high resolution (400+ DPI)
2. Preprocessing: Denoising, binarization
3. Line detection: Kraken
4. Recognition: Fine-tuned TrOCR or Kraken
5. Output: ALTO XML for archival
```

## See Also

- [Best for Documents](best-for-documents.md) — Printed document OCR
- [TrOCR](../models/deep-learning/transformer-based/trocr.md) — Pre-trained transformer HTR
- [HTR-Flor](../models/deep-learning/handwriting/htr-flor.md) — Research-grade HTR
- [Kraken](../models/deep-learning/cnn-lstm-ctc/kraken.md) — Historical document OCR
