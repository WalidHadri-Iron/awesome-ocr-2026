# DocVQA

> Document Visual Question Answering benchmark with 50,000 questions on 12,000+ diverse document images requiring reading comprehension and reasoning.

| Property | Value |
|----------|-------|
| **Dataset** | DocVQA (Document Visual Question Answering) |
| **Task** | Visual question answering on document images |
| **Size** | 50,000 questions on 12,000+ document images |
| **Release** | 2020 (WACV 2021) |
| **Developer** | UC San Diego, University of Washington |
| **Paper** | ["DocVQA: A Dataset for VQA on Document Images"](https://arxiv.org/abs/2007.00398) |
| **Website** | [docvqa.org](https://www.docvqa.org/) |
| **Competition** | ICDAR 2021 Document Visual Question Answering Challenge |
| **Download** | [Official Website](https://www.docvqa.org/datasets/docvqa) |
| **Human Performance** | 94.36% accuracy |

## Overview

DocVQA is a pioneering benchmark that shifts document analysis from extraction-focused tasks to purpose-driven understanding through visual question answering. Released in 2020 and presented at WACV 2021, DocVQA contains 50,000 questions manually annotated on 12,639 document images from the UCSF Industry Documents Library. Unlike traditional OCR datasets that evaluate text extraction accuracy, DocVQA tests whether models can comprehend document content and structure to answer high-level questions posed in natural language.

The dataset addresses a fundamental gap: while humans interact with documents by asking questions ("What is the invoice total?", "Who signed this contract?"), most document analysis benchmarks focus on low-level tasks like text detection or layout analysis. DocVQA's questions require models to locate relevant information, understand document structure, reason across multiple text regions, and sometimes perform calculations or temporal reasoning.

Documents in DocVQA span diverse types including letters, forms, invoices, reports, advertisements, and historical documents from the tobacco industry. This diversity, combined with real-world challenges like handwriting, stamps, noise, and complex layouts, makes DocVQA significantly more challenging than scene text VQA benchmarks. The large performance gap between models (~60-70%) and human accuracy (94.36%) indicates substantial room for improvement in document understanding.

## Dataset Statistics

**Questions and Documents:**
- **Total questions:** 50,000
- **Total document images:** 12,639
- **Training set:** 39,463 questions on 10,194 documents
- **Validation set:** 5,349 questions on 1,286 documents
- **Test set:** 5,188 questions on 1,287 documents
- **Questions per document:** ~4 on average (range: 1-10)

**Document Characteristics:**
- **Source:** UCSF Industry Documents Library (tobacco industry documents)
- **Document types:** Letters, memos, forms, invoices, reports, advertisements, scientific papers
- **Date range:** 1960s-2000s (historical documents)
- **Quality:** Variable—clean digital scans to noisy faxes
- **Text types:** Printed, typewritten, handwritten, stamps
- **Languages:** Primarily English, some Spanish
- **Pages:** Single-page documents

**Question Characteristics:**
- **Answer types:** Extractive (text spans from document)
- **Average question length:** 7-8 words
- **Average answer length:** 2-3 words
- **Answer distribution:** Dates (15%), numbers (20%), names (25%), other text (40%)
- **Reasoning types:** Single-hop (70%), multi-hop (20%), calculations (10%)

## Task Description

**Goal:** Answer natural language questions about document content by reading and understanding the document image.

### Input Format

**Document image + Question**

Example:
```
Document: [Invoice image]
Question: "What is the total amount due?"
```

### Output Format

**Text answer** (typically 1-5 words)

Example:
```
Answer: "$1,234.50"
```

### Question Types

**1. Factoid Questions (70%)**
Direct extraction of information from the document.

Examples:
- "What is the date of the letter?"
- "Who is the recipient?"
- "What company issued this invoice?"

**2. Multi-Hop Reasoning (20%)**
Requires reading multiple parts of the document and connecting information.

Examples:
- "What is the name of the person who signed the document dated March 15?"
- "How much was paid by check according to the payment section?"

**3. Numerical Reasoning (10%)**
Requires calculations or understanding of numerical relationships.

Examples:
- "What is the difference between the subtotal and total?"
- "How many items are listed in the table?"

### Document Understanding Challenges

**Spatial Reasoning**
Questions like "What is written below the signature?" require understanding spatial relationships between text regions.

**Layout Understanding**
Forms and tables require understanding structure (rows, columns, headers) to locate correct information.

**Temporal Reasoning**
Questions about dates and timelines require understanding temporal relationships.

**Handwriting Recognition**
Many documents contain handwritten annotations, signatures, or entire sections in cursive.

**Noise and Quality**
Faded text, stamps overlapping content, stains, and low-resolution scans challenge OCR.

## Evaluation Metrics

### Average Normalized Levenshtein Similarity (ANLS)

**Primary Metric:** ANLS with threshold 0.5

**Motivation:** OCR errors should not completely penalize correct answers. If a model identifies the right text region but OCR misreads "Smith" as "Smlth", partial credit is appropriate.

**Formula:**
```
NLS(pred, gt) = 1 - (edit_distance(pred, gt) / max(len(pred), len(gt)))

ANLS(pred, gt) = NLS if NLS ≥ 0.5 else 0

Final ANLS = average ANLS across all questions
```

**Properties:**
- Range: [0, 1], higher is better
- Threshold 0.5: Distinguishes "mostly correct with OCR errors" from "wrong answer"
- Case insensitive
- Space sensitive
- Handles multiple valid answers (max ANLS across all ground truth answers)

**Example:**
```
Ground truth: "John Smith"
Prediction: "John Smlth"
Edit distance: 1
NLS: 1 - (1/10) = 0.90
ANLS: 0.90 (≥ 0.5, so full NLS value)

Prediction: "Jane Doe"
Edit distance: 8
NLS: 1 - (8/10) = 0.20
ANLS: 0 (< 0.5, so zero)
```

### Exact Match Accuracy

**Secondary metric:** Percentage of predictions that exactly match ground truth (case-insensitive).

Stricter than ANLS; used to understand precision of models.

## Example Data

**Document 1: Invoice**

```
═══════════════════════════════════
        ABC COMPANY INC.
    123 Business St, NY 10001
═══════════════════════════════════

INVOICE #: 12345
DATE: March 15, 2024

BILL TO:
XYZ Corporation
456 Client Ave
Boston, MA 02101

ITEMS:
Widget A    x10    $50.00    $500.00
Widget B    x5     $30.00    $150.00

SUBTOTAL:                    $650.00
TAX (8%):                     $52.00
TOTAL:                       $702.00
═══════════════════════════════════
```

**Questions:**
- Q: "What is the invoice number?" → A: "12345"
- Q: "Who is the bill to?" → A: "XYZ Corporation"
- Q: "What is the total amount?" → A: "$702.00"
- Q: "How many Widget A were ordered?" → A: "10"

**Document 2: Letter with Handwriting**

```
[Typed letterhead]
March 20, 1985

Dear Mr. Johnson,

Thank you for your inquiry...

[Body text]

Sincerely,
[Handwritten signature: Robert Smith]
Robert Smith
Director
```

**Questions:**
- Q: "Who signed the letter?" → A: "Robert Smith"
- Q: "What is the date of the letter?" → A: "March 20, 1985"
- Q: "Who is the recipient?" → A: "Mr. Johnson"

## Common Challenges

**OCR Dependency**
Most models rely on external OCR (Tesseract, commercial APIs), and OCR errors directly impact VQA accuracy. Poor OCR on handwriting or degraded documents limits performance.

**Spatial Reasoning**
Questions requiring understanding of layout (e.g., "What is in the bottom-right corner?") are challenging for models that treat documents as text sequences.

**Multi-Hop Reasoning**
Connecting information from multiple locations (e.g., finding a date in a header and then locating text associated with that date) requires complex reasoning.

**Ambiguous References**
Questions like "Who signed this?" may have multiple signatures; models must infer which is relevant.

**Handwriting Variability**
Cursive handwriting, especially in historical documents, is often unreadable by standard OCR systems.

**Answer Variability**
Multiple valid phrasings ("March 15, 2024", "03/15/2024", "15 March 2024") require normalization or multiple ground truth annotations.

## SOTA Results

**Baseline (DocVQA Paper, 2020):**
- LoRRA (Layout-aware OCR + BERT): 26.5% ANLS
- Human Performance: 94.36% accuracy

**ICDAR 2021 Competition Winners:**
- 1st Place: ~70% ANLS (multimodal transformer)
- 2nd Place: ~67% ANLS
- 3rd Place: ~65% ANLS

**Recent SOTA (2023-2024):**
- **LayoutLMv3:** ~83% ANLS
- **Donut (end-to-end, no OCR):** ~67% ANLS
- **Pix2Struct:** ~76% ANLS
- **UDOP:** ~84% ANLS
- **mPLUG-DocOwl:** ~82% ANLS

**VLM Performance (2024-2025):**
- **GPT-4V:** ~75-80% ANLS (estimated, no official score)
- **Claude Sonnet 3.5:** ~70-75% ANLS (estimated)
- **Gemini Pro Vision:** ~70-75% ANLS (estimated)

**Performance Gap:**
Despite improvements, models remain 10-15% below human performance, primarily struggling with:
- Complex multi-hop reasoning
- Handwriting recognition
- Ambiguous question interpretation
- Noisy/degraded document understanding

## Model Approaches

**Pipeline Models (OCR + VQA)**
1. Extract text with external OCR (Tesseract, Azure OCR)
2. Encode text + layout with transformer (BERT, LayoutLM)
3. Cross-attention between question and document
4. Decode answer

**Advantages:** Modular, can improve OCR independently
**Disadvantages:** OCR errors propagate, two-stage training

**End-to-End Models (No External OCR)**
Models like Donut and Pix2Struct directly process document images:
1. Vision encoder extracts features
2. Transformer decoder generates answer text
3. No explicit OCR step

**Advantages:** Joint optimization, can implicitly handle OCR
**Disadvantages:** Requires massive pre-training, often lower accuracy

**Multimodal Transformers**
LayoutLMv3, UDOP combine vision, text, and layout:
1. Visual backbone (ResNet, ViT)
2. Layout-aware text encoder
3. Multimodal fusion
4. Answer extraction/generation

**Advantages:** Best performance, leverages multiple modalities
**Disadvantages:** Computationally expensive, complex training

## Practical Applications

**Intelligent Document Search**
Question-based retrieval: "Find invoices where total exceeds $10,000" without manual extraction.

**Automated Form Processing**
Extract specific fields by asking questions rather than training field-specific extractors.

**Compliance and Auditing**
Answer regulatory questions about contracts, financial documents, or legal filings.

**Customer Service**
Automated responses to customer queries about invoices, receipts, or statements.

**Research Assistance**
Scholars querying historical documents, scientific papers, or archival materials.

**Legal Discovery**
Attorneys searching for specific information in large document collections.

## Dataset Advantages

**Diverse Document Types**
Unlike specialized datasets (receipts, forms), DocVQA covers varied document genres.

**Real-World Complexity**
Historical documents with noise, handwriting, stamps reflect actual use cases.

**Question Diversity**
50,000 questions cover factoid, multi-hop, and numerical reasoning.

**Human Annotations**
Manual question-answer pairs ensure quality and relevance.

**Established Benchmark**
Active competition (ICDAR 2021+) and leaderboard maintain research momentum.

## Dataset Limitations

**Single-Page Only**
Questions requiring cross-page reasoning are not included.

**OCR Dependency**
Most methods require external OCR; truly end-to-end approaches lag in accuracy.

**Domain Bias**
Tobacco industry documents may not generalize to other domains (medical, legal, financial).

**Answer Format**
Extractive answers only; no yes/no questions or long-form explanations.

**Annotation Ambiguity**
Some questions have multiple valid answers, but only one annotated.

**Historical Focus**
1960s-2000s documents; modern digital documents underrepresented.

## See Also

- [Document Benchmarks Overview](overview.md) — Complete document benchmark landscape
- [ANLS Metric](../metrics/anls.md) — Evaluation metric explanation
- [FUNSD](funsd.md) — Form understanding with entity linking
- [SROIE](sroie.md) — Receipt information extraction
- [Document OCR Leaderboard](../leaderboards/document-ocr.md) — Current top models
- [VLM Benchmarks Overview](../vlm-benchmarks/overview.md) — VLM-based document understanding
