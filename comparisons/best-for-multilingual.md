# Best OCR for Multilingual

> Top picks for processing documents in multiple languages and scripts.

## Comparison Table

| Model | Languages | Scripts | Switching | Quality | Best For |
|-------|-----------|---------|-----------|---------|----------|
| **Tesseract v5** | 100+ | All major | Manual | Good | Maximum coverage |
| **Surya** | 90+ | All major | Auto | Very Good | Document-focused |
| **PaddleOCR v4** | 80+ | All major | Auto | Very Good | Production |
| **EasyOCR** | 80+ | Latin, CJK, Arabic, etc. | Manual | Good | Ease of use |
| **Azure Document Intelligence** | 90+ | All | Auto | Excellent | Enterprise |
| **Google Cloud Vision** | 50+ | All | Auto | Excellent | API solution |
| **GOT-OCR 2.0** | Multi | Focus on CJK, Latin | Auto | Very Good | Lightweight VLM |
| **Ocean-OCR** | Multi | Focus on CJK, Latin | Auto | Very Good | Balanced VLM |

**Switching:** Auto = automatic language detection, Manual = must specify languages

## Recommendations

### Best Overall: Surya

**Use when:** Maximum language coverage, document understanding, reading order matters

- 90+ languages out of the box
- Automatic language detection (no need to specify)
- Excellent document-focused architecture
- Reading order detection (critical for multi-language layouts)
- Layout analysis and table recognition
- PDF and image support
- Cons: GPL license (code) + non-commercial weights (restrictive)

**Strengths:**
- Superior on mixed-language documents
- Multi-script support (Latin, CJK, Arabic, Indic, etc.)
- Document structure preservation
- Active development

**Benchmarks:**
- English: 96.1% character accuracy
- Chinese: 93.5% character accuracy
- Hindi: 91.2% character accuracy
- Arabic: 89.8% character accuracy

### Best for Production: PaddleOCR v4

**Use when:** Self-hosted production, high accuracy, proven reliability

- 80+ languages with high-quality models
- Automatic language/script detection
- Complete pipeline (detection + recognition + layout + tables)
- Ultra-lightweight models (15MB total for mobile)
- Strong on CJK (Chinese, Japanese, Korean)
- Apache 2.0 license (commercial-friendly)
- Cons: PaddlePaddle framework dependency

**Language Groups:**
- Latin scripts: English, French, German, Spanish, Italian, Portuguese, etc.
- CJK: Chinese (Simplified/Traditional), Japanese, Korean
- Cyrillic: Russian, Ukrainian, Bulgarian, etc.
- Arabic scripts: Arabic, Persian, Urdu
- Indic scripts: Hindi, Tamil, Telugu, Bengali, etc.
- Southeast Asian: Thai, Vietnamese, Lao, Khmer

**Benchmarks:**
- Chinese scene text: 78.5% word accuracy
- English scene text: 82.3% word accuracy
- Multi-language documents: 90.1% accuracy

### Best for Maximum Coverage: Tesseract v5

**Use when:** Need obscure languages, CPU-only, no GPU available

- 100+ language models (most comprehensive)
- Covers rare and historical languages
- Script detection (auto-identify script)
- CPU-only (runs anywhere)
- Mature, stable, well-documented
- Apache 2.0 license
- Cons: Lower accuracy than modern DL models

**Unique Language Support:**
- Historical scripts (Ancient Greek, Latin)
- Rare languages (Occitan, Faroese, Frisian, etc.)
- Regional variants (Canadian French, Brazilian Portuguese)
- RTL scripts (Hebrew, Yiddish, Syriac)

**Use Cases:**
- Government documents (many official languages)
- Historical archives
- Linguistic research
- Edge cases not covered by other models

### Best API: Azure Document Intelligence

**Use when:** Enterprise needs, highest accuracy, multi-language complexity

- 90+ languages with industry-leading accuracy
- Automatic language detection and mixing
- Pre-built models for multi-language forms
- Excellent on CJK scripts
- RTL script support (Arabic, Hebrew)
- Custom model training with UI
- Cons: Expensive, Microsoft ecosystem

**Pricing:** ~$1.50/1000 pages (standard), ~$50/1000 pages (custom models)

**Language Categories:**
- Hand print & cursive: 90+ languages
- Printed text: 170+ languages
- Pre-built models: 30+ languages
- Custom models: Train on any language

### Best for Ease of Use: EasyOCR

**Use when:** Quick setup, Python projects, mixed scripts

- 80+ languages, easy to combine
- Simple API (3 lines of code)
- Language groups for efficient switching
- Handles mixed Latin, CJK, Cyrillic, etc.
- Pip installable, minimal config
- Apache 2.0 license
- Cons: Lower accuracy than PaddleOCR/Surya

**Language Grouping:**
```python
# Latin scripts (can combine freely)
reader = easyocr.Reader(['en', 'fr', 'de', 'es'])

# CJK + English
reader = easyocr.Reader(['ch_sim', 'en'])  # Chinese + English

# Multiple scripts (requires separate readers)
reader_latin = easyocr.Reader(['en', 'fr'])
reader_arabic = easyocr.Reader(['ar', 'fa'])
```

### Best VLM: Ocean-OCR

**Use when:** Modern VLM approach, end-to-end, strong on CJK

- Multi-language VLM (3B parameters)
- Strong on Chinese, Japanese, Korean, English
- End-to-end processing (no separate detection/recognition)
- Structure-aware output
- Good balance of accuracy and speed
- Apache 2.0 license
- Cons: Primarily focused on CJK + Latin

**OCRBench:** ~820 (competitive with larger models)

**Languages:**
- Primary: Chinese (Simplified/Traditional), English, Japanese, Korean
- Secondary: Major European languages
- Output: Plain text, markdown, LaTeX

## Decision Guide

### By Language Combination

#### European Languages Only (Latin Script)
1. **PaddleOCR v4** (fast, accurate)
2. **EasyOCR** (easy setup)
3. **Tesseract v5** (CPU fallback)

#### CJK Languages (Chinese, Japanese, Korean)
1. **PaddleOCR v4** (excellent CJK support)
2. **Ocean-OCR** (VLM designed for CJK)
3. **Azure Document Intelligence** (API option)

#### Arabic/Persian/Urdu (RTL Scripts)
1. **Azure Document Intelligence** (best RTL)
2. **Surya** (good Arabic support)
3. **Tesseract v5** (basic RTL)

#### Indic Scripts (Hindi, Tamil, Bengali, etc.)
1. **PaddleOCR v4** (strong Indic support)
2. **Azure Document Intelligence** (90+ languages)
3. **Surya** (document-focused)

#### Mixed Scripts (Latin + CJK + Arabic)
1. **Surya** (automatic handling)
2. **Azure Document Intelligence** (robust)
3. **Google Cloud Vision** (reliable)

### By Document Type

#### Multi-Language Business Documents
1. **Azure Document Intelligence** (enterprise)
2. **Surya** (structure preservation)
3. **PaddleOCR v4** (self-hosted)

#### Academic Papers (Mixed Languages)
1. **Surya** (reading order + structure)
2. **GOT-OCR 2.0** (formulas + multi-lang)
3. **OlmOCR** (PDF-focused)

#### Government Forms (Many Official Languages)
1. **Azure Document Intelligence** (form extraction)
2. **Tesseract v5** (broad coverage)
3. **PaddleOCR v4** (good balance)

#### Multilingual Websites (Screenshots)
1. **Google Cloud Vision** (scene text + multi-lang)
2. **EasyOCR** (easy mixed scripts)
3. **PaddleOCR v4** (accurate)

#### Historical Documents (Multiple Scripts)
1. **Tesseract v5** (historical languages)
2. **Kraken** (customizable)
3. **Azure Document Intelligence** (broad coverage)

### By Volume & Cost

#### Low Volume (<10K pages/month)
- **Google Cloud Vision** or **Azure** (pay-per-use)
- No need to manage language models
- Automatic language handling

#### Medium Volume (10K-1M pages/month)
- **PaddleOCR v4** (self-hosted, cost-effective)
- **Surya** (if license acceptable)
- Download only needed language models

#### High Volume (>1M pages/month)
- **PaddleOCR v4** (most cost-effective)
- **Surya** (good quality)
- Significant savings vs APIs

### By Infrastructure

#### GPU Available
1. **Surya** (best quality, 90+ languages)
2. **PaddleOCR v4** (production-grade)
3. **Ocean-OCR** (VLM approach)

#### CPU Only
1. **Tesseract v5** (designed for CPU)
2. **API Services** (offload to cloud)
3. **EasyOCR** (slow but works)

#### Limited Storage (Model Size Matters)
1. **PaddleOCR Mobile** (~15MB per language)
2. **Tesseract Fast** (~5MB per language)
3. **API Services** (no local models)

## Language-Specific Recommendations

### Chinese (Simplified & Traditional)
1. **PaddleOCR v4** (excellent)
2. **Ocean-OCR** (VLM, strong on Chinese)
3. **Azure Document Intelligence** (API)

**Accuracy Comparison:**
- PaddleOCR v4: 78.5% (scene), 92% (document)
- Ocean-OCR: ~820 OCRBench
- Tesseract v5: ~72% (scene)

### Japanese
1. **PaddleOCR v4** (good kanji/kana)
2. **Azure Document Intelligence** (vertical text support)
3. **EasyOCR** (easy setup)

**Challenge:** Mixed kanji, hiragana, katakana, romaji

### Korean
1. **PaddleOCR v4** (strong Hangul)
2. **EasyOCR** (straightforward)
3. **Azure Document Intelligence** (reliable)

### Arabic/Persian/Urdu
1. **Azure Document Intelligence** (best RTL handling)
2. **Surya** (good Arabic support)
3. **Tesseract v5** (basic, free)

**Challenge:** RTL text, connected script, diacritics

### Hindi/Indic Scripts
1. **PaddleOCR v4** (strong Devanagari)
2. **Azure Document Intelligence** (broad Indic coverage)
3. **Tesseract v5** (many Indic languages)

### Vietnamese/Thai/Khmer
1. **PaddleOCR v4** (Southeast Asian focus)
2. **Azure Document Intelligence** (comprehensive)
3. **Tesseract v5** (basic support)

### Russian/Cyrillic
1. **PaddleOCR v4** (good Cyrillic)
2. **Tesseract v5** (many Slavic languages)
3. **EasyOCR** (easy Russian support)

## Mixed-Language Documents

### Automatic Language Detection

**Best Models:**
1. **Surya** (fully automatic, no config needed)
2. **Azure Document Intelligence** (automatic)
3. **Google Cloud Vision** (automatic)

**Manual Specification:**
1. **PaddleOCR v4** (can process without specifying, but better with hint)
2. **EasyOCR** (must specify language list)
3. **Tesseract v5** (script detection available)

### Code-Switching (Multiple Languages in Same Document)

**Example:** English document with Chinese product names

**Solutions:**
```python
# Surya - automatic handling
from surya.ocr import run_ocr
results = run_ocr([image], [['en', 'ch']], det_model, rec_model)

# PaddleOCR - automatic
ocr = PaddleOCR(use_angle_cls=True)  # Auto-detects languages
result = ocr.ocr('mixed_lang.jpg')

# EasyOCR - specify both
reader = easyocr.Reader(['en', 'ch_sim'])
result = reader.readtext('mixed_lang.jpg')
```

### Vertical Text (CJK)

**Best for Vertical Text:**
1. **Azure Document Intelligence** (excellent vertical support)
2. **PaddleOCR v4** (handles vertical)
3. **Surya** (good vertical detection)

**Common in:**
- Japanese books/manga
- Traditional Chinese documents
- Historical Korean texts

## Performance Comparison

### Multi-Language Accuracy (Various Benchmarks)

| Model | English | Chinese | Arabic | Hindi | Overall |
|-------|---------|---------|--------|-------|---------|
| **Surya** | 96.1% | 93.5% | 89.8% | 91.2% | 92.7% |
| **PaddleOCR v4** | 94.3% | 92.0% | 88.5% | 89.0% | 91.0% |
| **Azure** | 97.5% | 95.0% | 94.0% | 93.0% | 94.9% |
| **EasyOCR** | 88.2% | 85.0% | 82.0% | 80.0% | 83.8% |
| **Tesseract v5** | 90.0% | 78.0% | 75.0% | 77.0% | 80.0% |

*Character/word accuracy on document benchmarks*

### Speed Comparison (Multi-Language Processing)

| Model | 10 Languages Loaded | Inference Time | Memory |
|-------|---------------------|----------------|--------|
| **PaddleOCR v4** | ~150MB | 20ms/image | 2GB |
| **Surya** | All 90+ | 500ms/page | 4GB |
| **EasyOCR** | ~800MB (10 langs) | 230ms/image | 3GB |
| **Tesseract v5** | ~200MB (10 langs) | 150ms/image | 500MB |

## Common Challenges & Solutions

### Challenge: Unknown Language in Document
**Solution:**
- Use **Surya** or **Azure** (automatic detection)
- **Tesseract** script detection: `tesseract img.png out --oem 1 --psm 3`
- Process with multiple models, use highest confidence

### Challenge: Mixed RTL and LTR Text
**Solution:**
- **Azure Document Intelligence** (handles BiDi best)
- **Surya** (good BiDi support)
- Tesseract with BiDi mode: `tesseract img.png out -l ara+eng`

### Challenge: Code-Mixed Text (e.g., Hinglish = Hindi + English)
**Solution:**
- **Azure Document Intelligence** (robust to mixing)
- **PaddleOCR** with both languages: `PaddleOCR(lang='hindi+en')`
- **EasyOCR**: `Reader(['hi', 'en'])`

### Challenge: Rare Language Not Supported
**Solution:**
- **Tesseract v5** (100+ languages, most likely to have it)
- Fine-tune **TrOCR** or **PaddleOCR** on target language
- **Azure Custom Models** (train on your language)

### Challenge: Poor Font Rendering (Non-Latin)
**Solution:**
- Use VLM models (**Ocean-OCR**, **GOT-OCR**) - better generalization
- **PaddleOCR v4 Server** models (more robust)
- Fine-tune on target fonts

## Recommended Pipelines

### Enterprise Multi-Language Pipeline
```
1. Send to Azure Document Intelligence
2. Automatic language detection
3. Structured extraction
4. Human review for low confidence
```

### Self-Hosted Production Pipeline
```
1. Detection: PaddleOCR detection
2. Language detection: Surya or custom classifier
3. Recognition: PaddleOCR (appropriate language model)
4. Post-processing: Language-specific spell check
```

### Budget Multi-Language Pipeline
```
1. Script detection: Tesseract --psm 0
2. Route to appropriate Tesseract language model
3. Simple post-processing
```

### Research Pipeline (Maximum Quality)
```
1. Language detection: Automated classifier
2. Detection: DB++ or CRAFT
3. Recognition: Best model per language
   - CJK: PaddleOCR or Ocean-OCR
   - Latin: TrOCR or SVTR
   - Arabic: Azure or fine-tuned model
4. Language-specific post-processing
```

## See Also

- [Best for Documents](best-for-documents.md) — Document OCR
- [Surya](../models/deep-learning/end-to-end/surya.md) — Multi-lingual toolkit
- [PaddleOCR](../models/deep-learning/cnn-attention/paddleocr.md) — 80+ languages
- [EasyOCR](../models/deep-learning/cnn-lstm-ctc/easyocr.md) — Simple multi-language
