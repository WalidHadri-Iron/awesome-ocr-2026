# Document vs Scene OCR

> Two fundamentally different problems that share the "OCR" label.

Reading text from a scanned invoice and reading text from a street sign are both called "OCR" — but they require different approaches, face different challenges, and often use different tools.

---

## 1. Overview

| Aspect | Document OCR | Scene Text OCR |
|--------|--------------|----------------|
| **Input source** | Scanners, cameras pointed at documents | Cameras in the wild |
| **Environment** | Controlled | Uncontrolled |
| **Background** | White/uniform | Complex, cluttered |
| **Text orientation** | Horizontal (mostly) | Any angle, curved |
| **Font variety** | Standard fonts | Unlimited variety |
| **Primary challenge** | Layout analysis | Detection in clutter |
| **Typical accuracy** | 95–99%+ | 70–95% |

---

## 2. Document OCR

### What It Is

OCR applied to scanned documents, PDFs, photographed pages, and structured forms.

**Typical inputs:**
- Scanned contracts, invoices, receipts
- PDF documents (born-digital or scanned)
- Photographed book pages
- Forms and applications
- Historical documents and archives

### Characteristics

| Property | Description |
|----------|-------------|
| **Background** | White or uniform color |
| **Text color** | Black or dark (high contrast) |
| **Orientation** | Horizontal, occasionally rotated pages |
| **Fonts** | Standard typefaces (Times, Arial, etc.) |
| **Layout** | Structured (paragraphs, columns, tables) |
| **Image quality** | High resolution (300+ DPI typical) |
| **Lighting** | Uniform (scanner) or controlled |

### Primary Challenges

#### 1. Layout Analysis

Documents have complex structures that must be preserved:

```
┌─────────────────────────────────────┐
│  HEADER                             │
├───────────────┬─────────────────────┤
│               │                     │
│   Column 1    │      Column 2       │
│               │                     │
│               │  ┌───────────────┐  │
│               │  │    Table      │  │
│               │  └───────────────┘  │
│               │                     │
├───────────────┴─────────────────────┤
│  FOOTER                             │
└─────────────────────────────────────┘
```

**Sub-challenges:**
- Multi-column detection
- Table structure extraction
- Reading order determination
- Header/footer separation
- Figure/caption association

#### 2. Degraded Document Quality

| Degradation | Cause | Impact |
|-------------|-------|--------|
| **Faded text** | Age, poor printing | Low contrast |
| **Stains/marks** | Coffee, water damage | Noise, occlusion |
| **Skew** | Misaligned scanning | Text not horizontal |
| **Bleed-through** | Thin paper, double-sided | Ghost text from reverse |
| **Creases/folds** | Physical damage | Distorted characters |
| **Low resolution** | Poor scan settings | Blurry characters |

#### 3. Mixed Content

Documents often contain:
- Printed text + handwritten annotations
- Multiple languages
- Mathematical equations
- Logos and graphics
- Tables with varying structures

### Document OCR Pipeline

```
┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│  Preprocess │ → │   Layout    │ → │    Text     │ → │    Text     │
│  (deskew,   │   │  Analysis   │   │  Detection  │   │ Recognition │
│  binarize)  │   │             │   │  (per zone) │   │             │
└─────────────┘   └─────────────┘   └─────────────┘   └─────────────┘
                         ↓
              ┌─────────────────────┐
              │ Zones: paragraphs,  │
              │ columns, tables,    │
              │ figures, headers    │
              └─────────────────────┘
```

### Tools Optimized for Documents

| Tool | Type | Strengths |
|------|------|-----------|
| **Tesseract** | Open source | Mature, 100+ languages, layout analysis |
| **ABBYY FineReader** | Commercial | High accuracy, excellent layout preservation |
| **Google Document AI** | Cloud | Tables, forms, key-value extraction |
| **AWS Textract** | Cloud | Forms, tables, handwriting |
| **Adobe Acrobat** | Commercial | PDF-native, good quality scans |

### Benchmarks

| Dataset | Content | Metrics |
|---------|---------|---------|
| **FUNSD** | Scanned forms | F1 for key-value extraction |
| **SROIE** | Receipts | Entity extraction accuracy |
| **DocVQA** | Documents | Question answering accuracy |
| **RVL-CDIP** | Document images | Classification accuracy |

---

## 3. Scene Text OCR

### What It Is

OCR applied to text appearing in natural scenes — photographs of the real world.

**Typical inputs:**
- Street signs and billboards
- Product labels and packaging
- License plates
- Storefronts and menus
- Text on clothing, vehicles, etc.

### Characteristics

| Property | Description |
|----------|-------------|
| **Background** | Complex, cluttered, variable |
| **Text color** | Any color, often similar to background |
| **Orientation** | Any angle, curved, circular, vertical |
| **Fonts** | Unlimited variety, artistic, stylized |
| **Layout** | Unstructured, sparse |
| **Image quality** | Variable (blur, noise, compression) |
| **Lighting** | Uncontrolled (shadows, reflections, glare) |

### Primary Challenges

#### 1. Text Detection in Clutter

Unlike documents where text is the main content, scene images have text mixed with many other objects:

```
┌─────────────────────────────────────────────┐
│  🏠  🌳  ☁️   ☀️                             │
│      ┌──────────┐                           │
│  🚗  │  STOP    │  🚶                        │
│      └──────────┘     ┌─────────────┐       │
│                       │  CAFE LUNA  │  🌳   │
│  🚗    🏠             └─────────────┘       │
│                    🚶        🌳              │
└─────────────────────────────────────────────┘
```

**Sub-challenges:**
- Distinguishing text from texture (brick patterns, tree bark)
- Finding small text in large images
- Handling partial occlusion (text behind objects)

#### 2. Perspective Distortion

Text in scenes is rarely fronto-parallel to the camera:

```
Document (flat):         Scene (perspective):
┌───────────────┐        ╱─────────────╲
│   HELLO       │       ╱    HELLO      ╲
└───────────────┘      ╱_________________╲
```

**Types of distortion:**
- Rotation (tilted signs)
- Perspective (text receding into distance)
- Curvature (text on bottles, curved surfaces)
- Folding (text on fabric, flags)

#### 3. Variable Appearance

| Factor | Variation |
|--------|-----------|
| **Size** | Tiny to massive |
| **Font** | Standard to highly stylized |
| **Color** | Any combination of text/background |
| **Spacing** | Tight to very loose |
| **Language** | Often mixed |

#### 4. Environmental Factors

| Factor | Impact |
|--------|--------|
| **Motion blur** | Moving camera or subject |
| **Defocus blur** | Out-of-focus regions |
| **Low light** | Noise, low contrast |
| **Harsh light** | Overexposure, shadows |
| **Reflections** | Glare on shiny surfaces |
| **Weather** | Rain, fog, snow |

### Scene Text Pipeline

```
┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│   Input     │ → │    Text     │ → │   Crop &    │ → │    Text     │
│   Image     │   │  Detection  │   │  Rectify    │   │ Recognition │
│             │   │ (find text) │   │             │   │             │
└─────────────┘   └─────────────┘   └─────────────┘   └─────────────┘
                         ↓
              ┌─────────────────────┐
              │ Polygons/masks for  │
              │ each text region    │
              └─────────────────────┘
```

**Key difference:** Scene text requires robust text detection before recognition. In documents, finding text is relatively easy; in scenes, it's often the harder problem.

### Tools Optimized for Scene Text

| Tool | Type | Strengths |
|------|------|-----------|
| **CRAFT** | Open source | Excellent text detection |
| **EasyOCR** | Open source | Good balance, 80+ languages |
| **PaddleOCR** | Open source | Strong on scene + documents |
| **DBNet/DBNet++** | Research | State-of-the-art detection |
| **TextSnake** | Research | Curved text handling |

### Benchmarks

| Dataset | Content | Challenge |
|---------|---------|-----------|
| **ICDAR 2015** | Incidental scene text | Blur, low resolution |
| **Total-Text** | Curved text | Arbitrary shapes |
| **CTW1500** | Curved Chinese/English | Long curved instances |
| **COCO-Text** | Text in COCO images | Diverse real-world |
| **TextOCR** | Text in Open Images | Scale, variety |

---

## 4. Side-by-Side Comparison

### Detection Challenges

| Challenge | Document OCR | Scene Text OCR |
|-----------|--------------|----------------|
| **Finding text** | Easy (text is the content) | Hard (text among objects) |
| **Background** | Uniform, predictable | Complex, variable |
| **Text density** | High (many words per page) | Low (few words per image) |
| **Boundaries** | Clear margins | Text blends with surroundings |

### Recognition Challenges

| Challenge | Document OCR | Scene Text OCR |
|-----------|--------------|----------------|
| **Font variety** | Limited, standard | Unlimited, artistic |
| **Text orientation** | Mostly horizontal | Any angle |
| **Character shapes** | Consistent | Distorted, stylized |
| **Context** | Sentences, paragraphs | Single words, fragments |

### Technical Requirements

| Requirement | Document OCR | Scene Text OCR |
|-------------|--------------|----------------|
| **Detection model** | Simple or none | Robust, handles curves |
| **Rectification** | Deskew only | Perspective correction |
| **Recognition model** | CTC-based often sufficient | Attention/transformer preferred |
| **Post-processing** | Language model helps | Less context available |

### Typical Accuracy

| Metric | Document OCR | Scene Text OCR |
|--------|--------------|----------------|
| **Character accuracy** | 95–99%+ | 70–95% |
| **Word accuracy** | 90–98% | 60–90% |
| **Detection recall** | 95%+ | 70–90% |

---

## 5. When They Overlap

Some scenarios combine aspects of both:

### Camera-Captured Documents

Photographing a document with a phone introduces scene-like challenges:
- Perspective distortion (non-flat surface)
- Variable lighting (shadows from hand)
- Motion blur (shaky camera)
- Low resolution compared to scanner

**Solution:** Use scene text detection + document OCR recognition, or specialized "document capture" models.

### Dense Scene Text

Menus, posters, infographics — documents displayed in the real world:
- Complex layouts (like documents)
- Perspective and lighting issues (like scenes)

### Mixed Environments

Real-world applications often need both:
- Retail: Product labels (scene) + price tags (document-like)
- Automotive: License plates (scene) + registration documents (document)
- Logistics: Package labels (semi-structured)

---

## 6. Choosing the Right Approach

### Use Document OCR When:

- Input is scanned or photographed documents
- Text is on white/uniform backgrounds
- Layout structure matters (tables, columns)
- High accuracy is critical
- Processing batch scans

### Use Scene Text OCR When:

- Input is real-world photographs
- Text appears at various angles
- Background is complex/cluttered
- Text may be curved or stylized
- Single words or short phrases expected

### Use Hybrid/VLM Approach When:

- Camera-captured documents
- Mixed content types
- Need structured output (JSON, key-value)
- Can tolerate some hallucination risk

---

## 7. Model Selection Guide

| Scenario | Recommended Tools |
|----------|-------------------|
| **Batch scanning documents** | Tesseract, ABBYY, AWS Textract |
| **Form processing** | AWS Textract, Google Document AI |
| **Street signs, products** | EasyOCR, PaddleOCR, CRAFT + recognizer |
| **License plates** | Specialized ALPR systems |
| **Camera-captured docs** | PaddleOCR, DocTR, Google Cloud Vision |
| **Curved/artistic text** | CRAFT, DBNet + attention-based recognizer |
| **Maximum flexibility** | VLMs (GPT-4V, Claude, Gemini) |

---

## 8. Summary

| | Document OCR | Scene Text OCR |
|---|--------------|----------------|
| **Primary challenge** | Layout analysis, degradation | Detection in clutter |
| **Detection difficulty** | Low | High |
| **Recognition difficulty** | Medium | High |
| **Standard tools work** | Yes | Sometimes |
| **Accuracy expectations** | Very high (98%+) | Variable (70–95%) |
| **Layout preservation** | Critical | Usually not needed |
| **Typical output** | Full page text | Word/phrase list |

The key insight: **document OCR assumes text is the content**; **scene text OCR assumes text is part of a larger visual scene**. This fundamental difference drives all the technical differences in detection, recognition, and post-processing.

---

## Further Reading

- [How OCR Works](02-how-ocr-works.md) — Technical details of pipelines
- [OCR Taxonomy](03-ocr-taxonomy.md) — Classification by detection/recognition methods
- [Benchmarks and Metrics](09-benchmarks-and-metrics.md) — How to evaluate OCR systems
- [Models Overview](../models/) — Detailed tool documentation

---

*Next: [Preprocessing Best Practices →](05-preprocessing-best-practices.md)*