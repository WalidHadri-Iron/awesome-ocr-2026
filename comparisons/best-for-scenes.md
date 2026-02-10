# Best OCR for Scene Text

> Top picks for detecting and recognizing text in natural images, photos, signs, and the wild.

## Comparison Table

| Model | Type | Detection | Recognition | Speed | Curved Text | Best For |
|-------|------|-----------|-------------|-------|-------------|----------|
| **PaddleOCR v4** | Pipeline | DBNet | SVTR | Fast | Yes | Production |
| **EasyOCR** | Pipeline | CRAFT | CRNN | Medium | Yes | Quick start |
| **MMOCR** | Pipeline | Multiple | Multiple | Fast | Yes | Research |
| **GOT-OCR 2.0** | VLM | End-to-end | End-to-end | Very Fast | Yes | Lightweight |
| **Ocean-OCR** | VLM | End-to-end | End-to-end | Fast | Yes | Balanced |
| **Google Vision API** | API | N/A | N/A | Fast | Yes | Enterprise |
| **DBNet** | Detection | Yes | N/A | Very Fast | Yes | Detection only |
| **CRAFT** | Detection | Yes | N/A | Medium | Yes | Irregular text |
| **CRNN** | Recognition | N/A | Yes | Fast | No | Recognition only |
| **ABINet** | Recognition | N/A | Yes | Medium | No | Accuracy focus |

## Recommendations

### Best Overall: PaddleOCR v4

**Use when:** Production scene text OCR, need reliability, good accuracy

- State-of-the-art detection (DB++) and recognition (SVTR)
- Complete pipeline with angle classification
- Excellent on curved and rotated text
- 80+ languages supported
- Fast inference (8ms/image on GPU)
- Apache 2.0 license
- Cons: PaddlePaddle framework dependency

**Benchmarks:**
- ICDAR 2015: 78.3% word accuracy
- Total-Text: 86.8% F1 detection
- SVT: 86.2% word accuracy

### Best for Ease of Use: EasyOCR

**Use when:** Quick prototyping, Python projects, minimal configuration

- 3 lines of code to get started
- CRAFT detection + CRNN recognition
- 80+ languages out of the box
- Handles both documents and scene text
- Pip installable, no complex setup
- Good community support
- Cons: Lower accuracy than PaddleOCR

**Benchmarks:**
- ICDAR 2015: 73.8% word accuracy
- ICDAR 2013: 87.2% word accuracy

### Best for Research: MMOCR

**Use when:** Academic research, custom experiments, model comparison

- 40+ detection and recognition models
- Modular design for easy experimentation
- State-of-the-art implementations
- Active development by OpenMMLab
- Extensive documentation and examples
- PyTorch-based
- Cons: Steeper learning curve

**Benchmarks:**
- Varies by chosen models
- Competitive on all major benchmarks

### Best Lightweight: GOT-OCR 2.0

**Use when:** Resource constraints, fast deployment, formula recognition

- Compact 1B parameters
- End-to-end VLM (no separate detection/recognition)
- Fast inference (0.2-0.5 sec/image)
- Handles scene text, formulas, tables
- Runs on consumer GPUs (6-8GB VRAM)
- Apache 2.0 license
- Cons: 1024x1024 resolution limit

**Benchmarks:**
- OCRBench: 780
- TextVQA: 73.2%

### Best Detection Only: DBNet / DB++

**Use when:** Only need text localization, custom recognition pipeline

- Real-time performance (30-50 FPS)
- Differentiable binarization (learnable thresholding)
- Handles arbitrary shapes (curved, rotated)
- Default detector in PaddleOCR
- Well-tested in production
- Easy post-processing
- Cons: Detection only, needs recognition model

**Benchmarks:**
- ICDAR 2015: 87.3% F1 detection
- Total-Text: 86.8% F1 curved text
- MSRA-TD500: 86.0% F1

### Best for Curved/Irregular Text: CRAFT

**Use when:** Artistic text, curved signs, complex layouts

- Character-level detection (flexible grouping)
- Excellent on curved and irregular text
- Language-agnostic approach
- Default in EasyOCR
- MIT license
- Good generalization
- Cons: Slower than regression-based methods

**Benchmarks:**
- ICDAR 2015: 86.9% F1 detection
- Total-Text: 83.6% F1 curved text
- CTW-1500: 83.5% F1 curved text

### Best Recognition Only: ABINet

**Use when:** Have detected regions, need accurate recognition

- Autonomous, bidirectional, iterative network
- Strong language model component
- Handles occluded and low-quality text
- State-of-the-art on irregular text
- Works well with external language models
- Cons: Slower than CRNN, more complex

**Benchmarks:**
- IIIT5K: 96.2% word accuracy
- SVT: 93.5% word accuracy
- IC15: 82.1% word accuracy (irregular)

### Best API: Google Cloud Vision

**Use when:** Enterprise needs, no infrastructure, high reliability

- Industry-leading accuracy
- Zero deployment complexity
- Excellent on scene text
- Supports 50+ languages
- Scales automatically
- Detects landmarks, logos, objects
- Cons: Expensive, vendor lock-in

**Pricing:** ~$1.50/1000 images (first 1000 free/month)

## Decision Guide

### By Scene Type

#### Street Signs & Storefronts
1. **PaddleOCR v4** (rotated text)
2. **EasyOCR** (multi-language)
3. **Google Vision API** (highest accuracy)

#### Product Labels & Packaging
1. **Google Vision API** (complex backgrounds)
2. **PaddleOCR v4** (good accuracy)
3. **EasyOCR** (ease of use)

#### Artistic/Curved Text
1. **CRAFT** + **ABINet** (best curves)
2. **PaddleOCR v4** (good balance)
3. **MMOCR** with PSENet (research-grade)

#### Low-Quality/Blurry Images
1. **ABINet** (robust recognition)
2. **Ocean-OCR** (VLM reasoning)
3. **Google Vision API** (best overall)

#### Multi-Language Scenes
1. **EasyOCR** (80+ languages, easy)
2. **PaddleOCR v4** (80+ languages, accurate)
3. **Tesseract** (100+ languages, CPU-only)

### By Text Characteristics

#### Horizontal Text (Most Common)
- **PaddleOCR v4** - Best balance
- **EasyOCR** - Easiest setup
- **DBNet** + **CRNN** - Modular

#### Rotated Text (90°, 180°, arbitrary)
- **PaddleOCR v4** (with angle classifier)
- **CRAFT** + **ABINet** (arbitrary angles)
- **Google Vision API** (automatic)

#### Curved Text (Arc, wavy)
- **CRAFT** (character-level flexibility)
- **DB++** (improved over DB)
- **PSENet** (progressive scale expansion)

#### Dense Text (Many instances)
- **DBNet** (fast, handles density well)
- **Google Vision API** (robust)
- **PaddleOCR v4** (production-tested)

#### Small Text (<20 pixels)
- **Google Vision API** (best resolution)
- **High-res CRAFT** (character-level)
- **DB++ with large backbone** (ResNet-50+)

### By Deployment

#### Cloud/Server (GPU Available)
1. **PaddleOCR v4** (production)
2. **MMOCR** (research)
3. **GOT-OCR 2.0** (lightweight)

#### Edge/Mobile (Limited Resources)
1. **PaddleOCR Mobile** (15MB models)
2. **GOT-OCR 2.0** (1B params)
3. **DBNet-ResNet18** (lightweight detection)

#### API/No Infrastructure
1. **Google Cloud Vision** (best)
2. **AWS Rekognition** (good)
3. **Azure Computer Vision** (enterprise)

#### CPU-Only
1. **Tesseract v5** (dedicated CPU support)
2. **EasyOCR** (slow but works)
3. **API Services** (offload compute)

### By Accuracy Requirements

#### Highest Accuracy
1. **Google Vision API** (~92% word accuracy)
2. **PaddleOCR v4 Server** (~86% ICDAR15)
3. **ABINet** (~96% regular text)

#### Balanced Accuracy/Speed
1. **PaddleOCR v4 Mobile** (78% / 8ms)
2. **EasyOCR** (74% / 470ms)
3. **DBNet + CRNN** (customizable)

#### Good Enough (Fast)
1. **GOT-OCR 2.0** (200-500ms)
2. **CRNN** (very fast recognition)
3. **DBNet** (50 FPS detection)

### By Development Time

#### Need It Fast (<1 hour)
```python
# EasyOCR - 3 lines of code
import easyocr
reader = easyocr.Reader(['en'])
result = reader.readtext('image.jpg')
```

#### 1-3 Hours Setup
```python
# PaddleOCR - pip install
from paddleocr import PaddleOCR
ocr = PaddleOCR(use_angle_cls=True, lang='en')
result = ocr.ocr('image.jpg')
```

#### Research/Custom (Days-Weeks)
```python
# MMOCR - full control
from mmocr.apis import TextDetInferencer, TextRecInferencer
det = TextDetInferencer(model='dbnet')
rec = TextRecInferencer(model='abinet')
```

## Benchmark Comparison

### ICDAR 2015 (Incidental Scene Text)

| Model | Precision | Recall | F1 | Word Acc |
|-------|-----------|--------|----|----|
| **PaddleOCR v4** | 86.7% | 82.3% | 84.5% | 78.3% |
| **EasyOCR** | 85.1% | 73.8% | 79.1% | 73.8% |
| **ABINet** | N/A | N/A | N/A | 82.1% |
| **CRAFT + CRNN** | 89.8% | 84.3% | 86.9% | ~75% |
| **DBNet + SVTR** | 91.8% | 83.2% | 87.3% | ~80% |

### Total-Text (Curved Text)

| Model | Detection F1 | Recognition Acc |
|-------|--------------|-----------------|
| **CRAFT** | 83.6% | N/A |
| **DBNet** | 84.7% | N/A |
| **DB++** | 86.8% | N/A |
| **PSENet** | 84.0% | N/A |

### Speed Comparison (Single Image, GPU)

| Model | Detection | Recognition | Total | GPU |
|-------|-----------|-------------|-------|-----|
| **PaddleOCR v4** | 8ms | 12ms | 20ms | V100 |
| **EasyOCR** | 150ms | 80ms | 230ms | RTX 3060 |
| **GOT-OCR 2.0** | N/A | N/A | 200-500ms | V100 |
| **DBNet-R18** | 21ms | N/A | 21ms | 1080Ti |
| **CRAFT** | 230ms | N/A | 230ms | RTX 3060 |

## Pipeline Recommendations

### Maximum Accuracy Pipeline
```
Detection: DB++ (ResNet-50)
Recognition: ABINet
Post-processing: Language model correction
```

### Maximum Speed Pipeline
```
Detection: DBNet (ResNet-18)
Recognition: CRNN
Post-processing: Minimal
```

### Balanced Production Pipeline
```
Detection: DBNet (ResNet-50)
Recognition: SVTR
Post-processing: Angle classification + spell check
```

### Curved Text Pipeline
```
Detection: CRAFT or PSENet
Recognition: ABINet or ASTER
Post-processing: Character-level refinement
```

## Common Challenges & Solutions

### Challenge: Low Contrast Text
**Solution:**
- Use **ABINet** (robust to degradation)
- Preprocessing: CLAHE, adaptive thresholding
- **Ocean-OCR** (VLM can reason through noise)

### Challenge: Artistic Fonts
**Solution:**
- **CRAFT** (character-level detection)
- **ABINet** (strong language model)
- Fine-tune on similar fonts

### Challenge: Multi-Oriented Text
**Solution:**
- **PaddleOCR** with angle classifier
- **CRAFT** (rotation-invariant)
- **DB++** (deformable convolutions)

### Challenge: Dense Text (Many Instances)
**Solution:**
- **DBNet** (handles density well)
- Increase detection resolution
- Post-process to separate merged boxes

### Challenge: Very Small Text
**Solution:**
- Process at higher resolution
- **CRAFT** (character-level, better for small text)
- Use **Google Vision API** (best resolution handling)

## See Also

- [Best for Documents](best-for-documents.md) — Document OCR
- [Scene Text Detection Overview](../models/scene-text/detection/overview.md) — Detection methods
- [Scene Text Recognition Overview](../models/scene-text/recognition/overview.md) — Recognition methods
- [Scene Text Benchmarks](../benchmarks-and-evaluation/scene-text-benchmarks/overview.md) — Benchmark datasets
