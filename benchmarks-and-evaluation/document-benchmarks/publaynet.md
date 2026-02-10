# PubLayNet

> Large-scale document layout analysis dataset with 360,000+ annotated scientific paper pages from PubMed Central.

| Property | Value |
|----------|-------|
| **Dataset** | PubLayNet (Publication Layout Analysis Dataset) |
| **Task** | Document layout detection and segmentation |
| **Size** | 360,000+ document images |
| **Release** | 2019 |
| **Developer** | IBM Research |
| **Paper** | ["PubLayNet: largest dataset ever for document layout analysis"](https://arxiv.org/abs/1908.07836) |
| **GitHub** | [ibm-aur-nlp/PubLayNet](https://github.com/ibm-aur-nlp/PubLayNet) |
| **Download** | [Official GitHub](https://github.com/ibm-aur-nlp/PubLayNet) |
| **Award** | Best Paper Award, ICDAR 2019 |
| **Classes** | 5 layout elements |

## Overview

PubLayNet is the largest publicly available dataset for document layout analysis, containing over 360,000 automatically annotated document images from scientific articles in PubMed Central. Developed by IBM Research and recognized with the Best Paper Award at ICDAR 2019, PubLayNet addresses a critical gap: while deep neural networks excel at document layout analysis, existing datasets were orders of magnitude smaller than computer vision datasets like ImageNet.

The dataset was created through an innovative automatic annotation approach: matching XML representations of articles with their PDF content to generate precise bounding boxes and segmentation masks for layout elements. This automation enabled unprecedented scale while maintaining annotation quality, providing sufficient training data for modern deep learning models without requiring massive manual annotation efforts.

PubLayNet covers five fundamental layout element types found in scientific publications: text paragraphs, titles, lists, tables, and figures. Models trained on PubLayNet learn generalizable layout understanding that transfers effectively to other document domains through fine-tuning, making it a valuable pre-training resource for document AI systems.

## Dataset Statistics

**Total Images:** 360,000+ document pages
- **Training set:** 335,703 images
- **Validation set:** 11,245 images
- **Test set:** 11,405 images

**Layout Element Classes (5):**
1. **Text:** Body paragraphs, content text
2. **Title:** Section headings, article titles
3. **List:** Bulleted lists, numbered lists
4. **Table:** Tables with data
5. **Figure:** Images, charts, diagrams

**Annotation Statistics:**
- Total annotations: 1+ million layout elements
- Average elements per page: ~3-5
- Bounding boxes: Axis-aligned rectangles
- Segmentation masks: Pixel-level polygons

**Image Properties:**
- Source: PubMed Central Open Access subset
- Format: Scientific papers (medicine, biology, life sciences)
- Quality: High-quality digital PDFs
- Resolution: Variable, typically 72-300 DPI
- Pages: Single-page images extracted from multi-page articles

## Task Description

PubLayNet supports two primary document layout tasks:

### 1. Layout Detection (Object Detection)

**Goal:** Detect and classify layout elements using bounding boxes.

**Input:** Document image
**Output:** List of bounding boxes with class labels

**Format:**
```json
{
  "image_id": "PMC123456_00001.jpg",
  "annotations": [
    {"bbox": [x, y, width, height], "category": "text"},
    {"bbox": [x, y, width, height], "category": "title"},
    {"bbox": [x, y, width, height], "category": "figure"}
  ]
}
```

**Typical Model Architectures:**
- Faster R-CNN with ResNet/ResNeXt backbones
- Mask R-CNN for joint detection + segmentation
- DETR (Detection Transformer)
- LayoutLMv3, Donut (multimodal transformers)

### 2. Layout Segmentation (Instance Segmentation)

**Goal:** Segment layout elements at pixel level with precise boundaries.

**Input:** Document image
**Output:** Segmentation masks for each element instance

**Use Cases:**
- Precise text region extraction
- Figure extraction for image analysis
- Table boundary detection for downstream parsing
- Reading-order determination

## Evaluation Metrics

PubLayNet uses standard object detection metrics from COCO:

### Mean Average Precision (mAP)

**Primary Metric:** mAP @ IoU 0.50:0.95
- Average precision across IoU thresholds from 0.50 to 0.95
- Comprehensive measure of detection accuracy

**Additional Metrics:**
- mAP @ IoU 0.50: Standard threshold
- mAP @ IoU 0.75: Strict threshold
- mAP (small): For small elements (<32² pixels)
- mAP (medium): For medium elements (32²-96²)
- mAP (large): For large elements (>96²)

### Per-Class Average Precision

Evaluate each layout class separately:
- AP (text): Most common, easiest
- AP (title): Moderate difficulty
- AP (list): Challenging due to variety
- AP (table): Requires understanding tabular structure
- AP (figure): Varies by figure type and quality

### Inference Speed

Report FPS (frames per second) or processing time per image for practical deployment.

## Automatic Annotation Method

PubLayNet's key innovation is automatic annotation from PDF + XML pairs:

**Process:**
1. Extract text blocks from PDF using pdfminer
2. Parse XML structure to identify semantic elements
3. Match XML content to PDF text blocks using string matching
4. Generate bounding boxes around matched blocks
5. Assign semantic labels based on XML tags

**Advantages:**
- Scales to 360K+ images without manual annotation
- High precision through exact text matching
- Consistent annotation quality

**Limitations:**
- PDF parsing errors propagate to annotations
- Complex layouts may have matching ambiguities
- Limited to documents with XML available

## Example Data

**Typical Scientific Paper Layout:**

```
┌─────────────────────────────────────┐
│ [Title] Deep Learning for Medical   │
│         Image Analysis              │
│                                     │
│ [Text]  Introduction paragraph...   │
│         This paper presents...      │
│                                     │
│ [Title] Methods                     │
│ [Text]  We propose a novel...       │
│                                     │
│ [Figure] ┌───────────────────┐     │
│          │   Architecture    │     │
│          │   Diagram         │     │
│          └───────────────────┘     │
│                                     │
│ [Table]  ┌──────┬──────┬──────┐   │
│          │Model │Acc. │F1    │   │
│          ├──────┼──────┼──────┤   │
│          │Ours  │95.2 │0.94  │   │
│          └──────┴──────┴──────┘   │
│                                     │
│ [List]   • First contribution      │
│          • Second contribution     │
│                                     │
│ [Title] Conclusion                 │
│ [Text]  We demonstrated...         │
└─────────────────────────────────────┘
```

## Common Challenges

**Class Imbalance**
Text paragraphs dominate (~60% of annotations), while lists and titles are rarer, leading to biased models.

**Ambiguous Boundaries**
Determining where one text block ends and another begins can be ambiguous, especially in multi-column layouts.

**Small Elements**
Section titles and short lists can be small, challenging for detectors optimized for larger objects.

**Dense Layouts**
Scientific papers have dense layouts with closely packed elements, requiring precise localization.

**Figure Captions vs. Text**
Distinguishing figure captions from body text requires understanding layout context, not just appearance.

**Table Complexity**
Tables vary enormously: simple data tables vs. complex nested structures with merged cells.

## SOTA Results

**Baseline (PubLayNet Paper, 2019):**
- Faster R-CNN (ResNet-101): ~90% mAP @ 0.50

**Recent SOTA (2023-2024):**
- **Mask R-CNN (ResNeXt-101):** ~95% mAP @ 0.50
- **Cascade R-CNN:** ~96% mAP @ 0.50
- **LayoutLMv3 (fine-tuned):** ~97% mAP @ 0.50
- **DiT (Document Image Transformer):** ~96.5% mAP @ 0.50

**Per-Class Performance (SOTA):**
- Text: ~98% AP
- Title: ~94% AP
- Figure: ~96% AP
- Table: ~97% AP
- List: ~92% AP (hardest class)

**Transfer Learning Results:**
Models pre-trained on PubLayNet achieve 5-10% mAP improvement on target domains (contracts, invoices, forms) compared to training from scratch.

## Practical Applications

**Scientific Document Processing**
Automated extraction of figures, tables, and text from research papers for literature review tools and scientific search engines.

**Document Digitization**
Layout-aware OCR systems that extract text while preserving document structure.

**Pre-Training for Document AI**
Transfer learning base for domain-specific document understanding (legal, financial, medical).

**Reading Order Determination**
Using layout detection to establish correct reading order in complex multi-column documents.

**Content Extraction Pipelines**
Automated pipelines for extracting specific elements (e.g., all tables from a paper corpus).

## Dataset Advantages

**Unprecedented Scale**
360K+ images—orders of magnitude larger than previous layout datasets, enabling deep learning.

**Automatic Annotation**
Scalable annotation method that could be applied to other PDF+XML corpora.

**High Quality**
Scientific papers have clean, professional layouts, providing clear training examples.

**Standardized Splits**
Public train/val/test splits enable reproducible research.

**Transfer Learning Value**
Pre-training on PubLayNet improves performance on diverse document types.

## Dataset Limitations

**Domain Specificity**
Scientific papers differ from business documents (forms, invoices, contracts) in layout conventions.

**Limited Element Types**
Only 5 classes; real documents contain headers, footers, page numbers, equations, citations, etc.

**Single-Column Bias**
Many papers are single-column; underrepresents complex multi-column layouts.

**Automatic Annotation Errors**
PDF parsing and text matching introduce noise (estimated 5-10% annotation error rate).

**Language Bias**
Predominantly English scientific literature from biomedicine.

## See Also

- [Document Benchmarks Overview](overview.md) — Complete document benchmark landscape
- [RVL-CDIP](rvl-cdip.md) — Document classification dataset
- [DocVQA](docvqa.md) — Document question answering
- [FUNSD](funsd.md) — Form understanding dataset
- [Document OCR Leaderboard](../leaderboards/document-ocr.md) — Current top models
