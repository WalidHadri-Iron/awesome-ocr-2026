# RVL-CDIP

> The largest document image classification dataset with 400,000 grayscale images across 16 categories, derived from the Legacy Tobacco Document Library.

| Property | Value |
|----------|-------|
| **Dataset** | RVL-CDIP (Ryerson Vision Lab Complex Document Information Processing) |
| **Task** | Document image classification |
| **Size** | 400,000 document images (25,000 per class) |
| **Release** | 2015 |
| **Developer** | Ryerson University |
| **Paper** | ["Evaluation of Deep Convolutional Nets for Document Image Classification and Retrieval"](https://www.cs.cmu.edu/~aharley/rvl-cdip/) |
| **Website** | [adamharley.com/rvl-cdip](https://adamharley.com/rvl-cdip/) |
| **Download** | [Official Website](https://adamharley.com/rvl-cdip/), [Hugging Face](https://huggingface.co/datasets/aharley/rvl_cdip) |
| **Source** | IIT-CDIP Test Collection 1.0 |
| **Size (Uncompressed)** | ~100 GB |

## Overview

RVL-CDIP is the largest publicly available dataset for document image classification, containing 400,000 grayscale document images evenly distributed across 16 categories. Released in 2015 by researchers at Ryerson University, the dataset represents a landmark contribution to document analysis research, providing a scale comparable to ImageNet for the document understanding community.

The dataset is a carefully curated subset of the IIT-CDIP Test Collection, which itself originates from the Legacy Tobacco Document Library—a collection of 11 million documents from tobacco industry litigation. This provenance ensures diverse, real-world document types spanning several decades (1960s-2000s), including business correspondence, technical reports, advertisements, and various administrative forms. The documents exhibit natural variation in quality, layout, fonts, and content, making RVL-CDIP an excellent benchmark for evaluating document classification systems.

RVL-CDIP's 16 balanced classes (25,000 images each) cover the most common document types in enterprise and institutional settings: letters, emails, forms, invoices, advertisements, reports, and more. The dataset's scale enables training deep convolutional neural networks from scratch, while its standardized train/val/test splits (80%/10%/10%) facilitate reproducible research. Since its release, RVL-CDIP has become the standard benchmark for document image classification, cited in hundreds of papers and serving as a baseline for evaluating new architectures and pre-training strategies.

## Dataset Statistics

**Total Images:** 400,000 grayscale documents
- **Training set:** 320,000 images (80%)
- **Validation set:** 40,000 images (10%)
- **Test set:** 40,000 images (10%)
- **Per-class distribution:** 25,000 images each (perfectly balanced)

**Document Categories (16):**
1. **Letter:** Business and personal correspondence
2. **Memo:** Internal memos and communications
3. **Email:** Printed emails
4. **File folder:** File folder covers and labels
5. **Form:** Blank or filled forms, applications
6. **Handwritten:** Primarily handwritten documents
7. **Invoice:** Bills, invoices, purchase orders
8. **Advertisement:** Marketing materials, ads, flyers
9. **Budget:** Financial reports, budget documents
10. **News article:** News clippings, press releases
11. **Presentation:** Slides, presentation materials
12. **Scientific publication:** Journal articles, technical papers
13. **Questionnaire:** Surveys, questionnaires
14. **Resume:** CVs, resumes, job applications
15. **Scientific report:** Technical and research reports
16. **Specification:** Product specs, technical specifications

**Image Properties:**
- **Format:** Grayscale (single channel)
- **Resolution:** Variable, maximum dimension ≤ 1000 pixels
- **Quality:** Variable (authentic scans from 1960s-2000s)
- **Orientation:** Primarily portrait, some landscape
- **Source:** Scanned documents from tobacco industry archives

## Task Description

**Goal:** Classify document images into one of 16 predefined categories based on visual appearance and layout.

### Input Format

**Grayscale document image** (variable size, largest dimension ≤ 1000px)

### Output Format

**Category label** (one of 16 classes)

Example:
```
Input: [Document image]
Output: "invoice"
```

### Classification Challenges

**Visual Similarity**
Some categories look similar:
- Scientific publications vs scientific reports
- Letters vs memos (both text-heavy correspondence)
- Forms vs questionnaires

**Content Variation**
Within each category, documents vary enormously:
- Invoices: handwritten receipts vs professional invoices
- Advertisements: simple text ads vs complex graphics
- Letters: typed business letters vs handwritten notes

**Historical Documents**
Documents span decades with changing typography, formats, and printing technologies.

**Quality Variation**
Scans range from high-quality to degraded (faded, stained, skewed).

**Text-Light Categories**
Some documents have minimal text (file folders, some advertisements), requiring understanding of visual layout.

## Evaluation Metrics

### Classification Accuracy

**Primary Metric:** Top-1 accuracy (percentage of correctly classified images)

```
Accuracy = Correct predictions / Total images
```

### Per-Class Accuracy

Report accuracy for each of 16 classes to identify strengths and weaknesses:

```
Accuracy_class = Correct predictions for class / Total images in class
```

**Important:** Balanced dataset means macro and micro averages are equivalent.

### Confusion Matrix

Analyze which categories are confused:
- Letters vs memos (common confusion)
- Scientific publication vs scientific report
- Form vs questionnaire

### Top-5 Accuracy

Secondary metric: Percentage where correct class is in top-5 predictions.

Useful for understanding near-misses and category ambiguity.

## Example Categories

**Letter:**
```
┌─────────────────────────────────┐
│ [Company Letterhead]            │
│                                 │
│ March 15, 1985                 │
│                                 │
│ Dear Mr. Johnson,              │
│                                 │
│ [Body text paragraphs...]      │
│                                 │
│ Sincerely,                     │
│ [Signature]                    │
│ John Smith                     │
└─────────────────────────────────┘
```

**Invoice:**
```
┌─────────────────────────────────┐
│ INVOICE                         │
│                                 │
│ Invoice #: 12345               │
│ Date: 05/20/1990               │
│                                 │
│ [Itemized list with prices]    │
│                                 │
│ Total: $1,234.56               │
└─────────────────────────────────┘
```

**Advertisement:**
```
┌─────────────────────────────────┐
│  [Large Product Image]          │
│                                 │
│  ★ SPECIAL OFFER ★             │
│                                 │
│  [Marketing text]              │
│                                 │
│  Call 1-800-555-0123          │
└─────────────────────────────────┘
```

## Common Challenges

**Intra-Class Variation**
Documents within a single class can look dramatically different (professional invoice vs handwritten receipt).

**Inter-Class Similarity**
Some classes are visually similar (letters vs memos both have text-heavy layouts).

**Historical Variation**
Typography, layouts, and document conventions evolved over 40+ years in the dataset.

**Quality Issues**
Poor scans, faded text, stains, and artifacts challenge visual recognition.

**Text Content Irrelevance**
Classification should be based on document type, not content (e.g., a letter about invoices is still a letter).

**Scale Variation**
Documents have different sizes and aspect ratios, requiring careful preprocessing.

## SOTA Results

**Baseline (Original Paper, 2015):**
- AlexNet (from scratch): ~89.8% accuracy
- VGG-16 (from scratch): ~90.9% accuracy

**ImageNet Pre-Training (2016-2017):**
- ResNet-50 (pre-trained): ~92.2% accuracy
- DenseNet-121 (pre-trained): ~92.8% accuracy

**Recent SOTA (2021-2024):**
- **Vision Transformers (ViT-B):** ~94.5% accuracy
- **DiT (Document Image Transformer):** ~95.1% accuracy
- **LayoutLMv3 (fine-tuned):** ~95.8% accuracy
- **Ensemble methods:** ~96.5% accuracy

**Self-Supervised Pre-Training:**
- Models pre-trained on IIT-CDIP (full collection) achieve 2-3% improvement

**Performance by Category (Hardest Classes):**
- Handwritten: ~90% (most challenging)
- Scientific publication vs report: ~92%
- Form vs questionnaire: ~93%

**Performance by Category (Easiest Classes):**
- Email: ~98%
- Advertisement: ~97%
- News article: ~97%

## Model Approaches

**CNNs (Traditional Approach):**
- ResNet, VGG, DenseNet, EfficientNet
- Pre-train on ImageNet, fine-tune on RVL-CDIP
- **Advantages:** Proven architectures, fast inference
- **Disadvantages:** Limited context, no text understanding

**Vision Transformers:**
- ViT, DeiT, Swin Transformer
- Capture global context better than CNNs
- **Advantages:** Better accuracy, captures layout patterns
- **Disadvantages:** Computationally expensive

**Multimodal Models:**
- LayoutLM family, BERT + CNN
- Combine OCR text with visual features
- **Advantages:** Leverage text content for ambiguous cases
- **Disadvantages:** Requires OCR, slower inference

**Self-Supervised Pre-Training:**
- Pre-train on unlabeled IIT-CDIP documents
- Contrastive learning, masked image modeling
- **Advantages:** Improves accuracy significantly
- **Disadvantages:** Requires large unlabeled corpus

## Practical Applications

**Document Routing**
Automatically route incoming documents to appropriate departments (invoices → accounting, resumes → HR).

**Archival Systems**
Organize large document repositories by type for easier retrieval.

**Compliance and Auditing**
Identify document types for regulatory compliance and record-keeping.

**Mail Sorting**
Classify scanned mail for digital mailroom systems.

**OCR Pipeline Optimization**
Use document type to select appropriate OCR model or parameters.

## Dataset Advantages

**Large Scale**
400,000 images enable training deep networks from scratch and robust evaluation.

**Balanced Classes**
25,000 images per class prevents class imbalance issues.

**Real-World Diversity**
Authentic historical documents with natural variation in quality and style.

**Standardized Splits**
Public train/val/test splits ensure reproducible research.

**Active Benchmark**
Widely adopted, with hundreds of papers reporting results.

## Dataset Limitations

**Grayscale Only**
Color information (logos, highlights) not available, may limit some applications.

**Historical Bias**
Documents from 1960s-2000s; modern digital documents (PDFs with complex layouts) underrepresented.

**Domain Specificity**
Tobacco industry documents may not fully represent other domains (medical, legal, financial).

**16 Classes Only**
Real-world document taxonomies often have hundreds of types.

**No Multi-Label**
Documents assigned single category; hybrid documents (e.g., invoice with advertisement) not captured.

**No Multi-Page**
Single-page images only; multi-page document classification not addressed.

## See Also

- [Document Benchmarks Overview](overview.md) — Complete document benchmark landscape
- [PubLayNet](publaynet.md) — Layout analysis on scientific papers
- [DocVQA](docvqa.md) — Question answering on documents
- [FUNSD](funsd.md) — Form understanding dataset
- [Document OCR Leaderboard](../leaderboards/document-ocr.md) — Current top models
