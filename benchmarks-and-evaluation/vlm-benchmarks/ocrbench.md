# OCRBench

> Comprehensive benchmark for evaluating OCR capabilities of Large Multimodal Models across text recognition, scene text understanding, document parsing, KIE, table/chart comprehension, and mathematical OCR.

| Property | Value |
|----------|-------|
| **Full Name** | OCRBench: On the Hidden Mystery of OCR in Large Multimodal Models |
| **Release** | 2024 (ECCV) |
| **Developer** | South China University of Technology, Tencent |
| **Tasks** | 20 OCR subtasks across 10 capabilities |
| **Size** | 1,000+ test samples |
| **Paper** | ["OCRBench: On the Hidden Mystery of OCR in Large Multimodal Models"](https://arxiv.org/abs/2305.07895) |
| **GitHub** | [Yuliang-Liu/MultimodalOCR](https://github.com/Yuliang-Liu/MultimodalOCR) |
| **Leaderboard** | [Official Leaderboard](https://github.com/Yuliang-Liu/MultimodalOCR) |

## Overview

OCRBench is the first comprehensive benchmark specifically designed to evaluate OCR capabilities of Large Multimodal Models (LMMs). Released in 2024, it addresses a critical gap: while VLMs like GPT-4V, Claude 3.5, and Gemini demonstrate impressive general vision-language abilities, their OCR-specific performance—text recognition accuracy, localization precision, table understanding, and mathematical formula parsing—was poorly characterized.

The benchmark arose from observations that LMMs often fail at basic OCR tasks despite excelling at high-level vision understanding. For example, early GPT-4V could describe a document's content and structure but misread critical text details or hallucinate non-existent text. OCRBench systematically evaluates 10 OCR capabilities across 20 fine-grained tasks, revealing that text recognition and scene text understanding are relatively solved (85-95% accuracy) while handwritten math, chart comprehension, and complex table parsing remain challenging (50-70%).

OCRBench v2 (2024) expanded coverage and updated evaluation protocols based on community feedback, becoming the standard for assessing VLM OCR performance. Major open-source models (Qwen2-VL, InternVL, MiniCPM) and proprietary systems (GPT-4o, Claude 3.5) report OCRBench scores, making it the de facto leaderboard for OCR-focused VLM development.

## Dataset Composition

### 10 Core OCR Capabilities

**1. Text Recognition (Simple)**
- Printed text in clean images
- Multiple fonts, sizes, colors
- 100 samples, accuracy metric
- SOTA: 95%+ (Qwen2.5-VL, InternVL3)

**2. Text Recognition (Complex)**
- Dense text, small fonts, low resolution
- Artistic fonts, decorative text
- 100 samples
- SOTA: 88-92%

**3. Scene Text Understanding**
- Text in natural images (signs, storefronts, products)
- Perspective distortion, blur, occlusion
- 150 samples
- SOTA: 87-89% (Qwen2.5-VL)

**4. Text Spotting / Localization**
- Detect and recognize text with bounding boxes
- Requires both "where" and "what"
- 100 samples
- SOTA: 78-82%

**5. Document-Oriented OCR**
- Document images (receipts, forms, papers)
- Layout understanding, reading order
- 150 samples
- SOTA: 85-87%

**6. Key Information Extraction (KIE)**
- Extract specific fields (dates, amounts, names)
- Requires understanding document structure
- 120 samples
- SOTA: 80-82%

**7. Table Understanding**
- Parse table structure (rows, columns, cells)
- Handle merged cells, complex headers
- 100 samples, cell-level F1
- SOTA: 78-80%

**8. Chart Understanding**
- Read data from bar charts, line graphs, pie charts
- Extract values, labels, trends
- 80 samples
- SOTA: 72-75% (challenging)

**9. Handwritten Text**
- Cursive and print handwriting recognition
- Variable quality and styles
- 80 samples
- SOTA: 65-70% (major challenge)

**10. Math OCR (Formula Recognition)**
- LaTeX formula transcription
- Printed and handwritten equations
- 70 samples
- SOTA: 66-68% (very challenging)

### Dataset Statistics

**Total Samples:** 1,050 across 20 subtasks

**Languages:** Primarily English, with multi-lingual subset (Chinese, Japanese, Korean, Arabic)

**Image Sources:**
- Real-world photos (40%)
- Document scans (30%)
- Synthetic/rendered text (20%)
- Screenshots (10%)

**Difficulty Distribution:**
- Easy (clean, large text): 30%
- Medium (typical scenarios): 50%
- Hard (degraded, complex layouts): 20%

## Task Description

### Evaluation Protocol

**Input:** Image + Task-specific question (natural language)

**Output:** Model's text response

**Scoring:** Task-dependent:
- **Accuracy:** For recognition tasks (exact match, case-insensitive)
- **F1 Score:** For detection/extraction tasks
- **ANLS:** For document QA tasks (handles OCR errors)
- **Edit Distance:** For formula/complex transcription

### Example Tasks

**Text Recognition (Simple):**
```
Image: [Clear image with text "OPEN 24 HOURS"]
Question: "What text is shown in the image?"
Expected Answer: "OPEN 24 HOURS"
Metric: Exact match accuracy
```

**Scene Text Understanding:**
```
Image: [Photo of storefront with multiple signs]
Question: "List all visible store names in this image."
Expected Answer: ["Joe's Pizza", "ATM", "Laundromat"]
Metric: F1 (precision/recall of detected names)
```

**KIE (Key Information Extraction):**
```
Image: [Receipt image]
Question: "Extract the total amount, date, and merchant name."
Expected JSON: {
  "total": "$42.50",
  "date": "2024-03-15",
  "merchant": "Whole Foods"
}
Metric: Field-level F1 score
```

**Table Understanding:**
```
Image: [Table with sales data]
Question: "What is the value in row 3, column 2?"
Expected Answer: "145"
Metric: Cell extraction accuracy
```

**Math OCR:**
```
Image: [Equation: \frac{d}{dx}(x^2) = 2x]
Question: "Transcribe this mathematical formula to LaTeX."
Expected: "\\frac{d}{dx}(x^2) = 2x"
Metric: LaTeX edit distance
```

## Evaluation Metrics

### Overall Score

```
OCRBench Score = weighted average across 10 capabilities
```

Weights reflect task importance and difficulty. Document-oriented and KIE tasks have higher weights due to practical relevance.

### Per-Capability Metrics

| Capability | Metric | Range |
|------------|--------|-------|
| Text Recognition | Accuracy | [0, 100%] |
| Scene Text | F1 Score | [0, 100%] |
| Doc-Oriented OCR | ANLS | [0, 1] |
| KIE | Field F1 | [0, 100%] |
| Table | Cell F1 | [0, 100%] |
| Chart | Data Accuracy | [0, 100%] |
| Handwriting | CER | [0, ∞), lower better |
| Math OCR | LaTeX Edit Dist | [0, ∞), lower better |

### Normalized Scoring

All metrics normalized to [0, 100] range for aggregation. CER and edit distance converted using:
```
Normalized Score = max(0, 100 × (1 - error_rate))
```

## Current Leaderboard (2024-2025)

| Rank | Model | Overall | Text Rec | Scene | Doc | KIE | Table | Chart | Math | Size |
|------|-------|---------|----------|-------|-----|-----|-------|-------|------|------|
| 1 | Qwen2.5-VL-72B | 84.2 | 95.3 | 88.7 | 87.2 | 82.1 | 79.8 | 74.5 | 68.3 | 72B |
| 2 | InternVL3-76B | 83.9 | 94.8 | 87.9 | 86.8 | 81.5 | 78.9 | 73.2 | 67.1 | 76B |
| 3 | GPT-4o | 83.1 | 93.7 | 86.4 | 85.3 | 80.2 | 77.5 | 72.8 | 66.9 | ? |
| 4 | Claude 3.5 | 82.7 | 94.1 | 85.8 | 84.9 | 79.8 | 76.3 | 71.5 | 65.2 | ? |
| 5 | Gemini 2.0 | 82.3 | 92.9 | 85.1 | 84.2 | 79.1 | 75.8 | 70.9 | 64.7 | ? |
| 6 | Qwen2-VL-7B | 79.8 | 91.5 | 83.2 | 81.7 | 76.4 | 72.3 | 67.8 | 60.1 | 7B |
| 7 | MiniCPM-o 2.6 | 77.9 | 89.7 | 81.5 | 79.8 | 74.3 | 70.1 | 65.2 | 57.4 | 8B |

## Why It Matters

### Fills Critical Evaluation Gap

Before OCRBench, VLM evaluation focused on general VQA, image captioning, and reasoning. OCR-specific capabilities were under-tested, leading to:
- Overestimation of document understanding abilities
- Poor performance on production OCR tasks despite high benchmark scores
- Lack of guidance for OCR-focused model development

OCRBench provides targeted evaluation, revealing that many "state-of-the-art" VLMs struggle with practical OCR scenarios.

### Drives Architecture Improvements

OCRBench results have directly influenced model design:
- **High-resolution encoders:** Models now support 1024×1024+ inputs to handle dense text
- **Text-aware pre-training:** OCR-specific objectives (masked text prediction) improve scores
- **Specialized decoders:** Better tokenization for formulas and structured outputs

### Enables Fair Comparison

Standardized protocol allows comparing:
- Open-source vs. proprietary models
- Small (7B) vs. large (70B+) models
- General VLMs vs. OCR-specialized models
- Different architecture families (CLIP-based, Flamingo-based, unified encoders)

### Identifies Remaining Challenges

OCRBench clearly shows:
- **Math OCR bottleneck:** 66-68% SOTA reveals symbolic reasoning limits
- **Chart understanding gap:** 72-75% indicates structured visual reasoning difficulty
- **Handwriting challenge:** 65-70% shows script recognition remains hard
- **Small model performance:** 7-8B models at 77-80% approach 72B models at 83-84%, suggesting efficiency improvements

## Challenges

### Multi-Lingual Text

OCRBench is English-centric. Non-Latin scripts (Arabic, Chinese, Hindi) underrepresented. Models trained primarily on English documents show 10-15% performance drop on multi-lingual subsets.

### Complex Layouts

Dense multi-column documents, newspapers, and academic papers with figures/tables challenge reading order inference. Models often skip sections or misorder content.

### Mathematical Formulas

LaTeX transcription requires:
- Symbol recognition (∫, ∑, ∂, Greek letters)
- Structural understanding (fractions, superscripts, subscripts)
- Contextual disambiguation (e.g., "O" vs. "0" vs. "θ")

Current SOTA at 66-68% indicates substantial room for improvement.

### Chart Data Extraction

Reading charts requires:
- Axis scale understanding
- Visual-to-numeric mapping (bar height → value)
- Label association
- Trend interpretation

Models struggle with overlapping labels, logarithmic scales, and stacked/grouped charts.

### Handwritten Text

Cursive writing, variable slant, ligatures, and personal styles make handwriting recognition difficult. Historical documents with faded ink or unusual scripts further challenge models.

## See Also

- [VLM OCR Leaderboard](../leaderboards/vlm-ocr.md) — Current model rankings
- [VLM General Purpose Models](../../models/vlm-based/general-purpose/overview.md) — VLM architectures
- [Qwen-VL](../../models/vlm-based/general-purpose/qwen-vl.md) — Top OCRBench performer
- [InternVL](../../models/vlm-based/general-purpose/internvl.md) — Strong OCR capabilities
- [olmOCR-Bench](olmocr-bench.md) — Document parsing benchmark
- [OmniDocBench](omnidocbench.md) — PDF document evaluation
- [DocReason](docreason.md) — Document reasoning benchmark
