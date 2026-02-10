# SROIE

> ICDAR 2019 benchmark for scanned receipt OCR and key information extraction from real-world receipts.

| Property | Value |
|----------|-------|
| **Dataset** | SROIE (Scanned Receipts OCR and Information Extraction) |
| **Task** | Text localization, OCR, key information extraction |
| **Size** | 1,000 receipt images (626 train, 347 test) |
| **Release** | 2019 |
| **Competition** | ICDAR 2019 Robust Reading Challenge |
| **Paper** | ["ICDAR2019 Competition on Scanned Receipt OCR and Information Extraction"](https://arxiv.org/abs/2103.10213) |
| **Download** | [ICDAR 2019 Challenge Website](https://rrc.cvc.uab.es/?ch=13) |
| **Key Fields** | Company, Date, Address, Total |

## Overview

SROIE is a standardized benchmark for evaluating automated analysis of scanned receipts, introduced as part of the ICDAR 2019 Robust Reading Challenge. Unlike generic document OCR datasets, SROIE focuses specifically on receipts—a critical document type in business automation, expense management, and accounting systems. The dataset contains 1,000 real-world scanned receipt images captured from various stores, restaurants, and service providers.

The benchmark addresses practical challenges in receipt processing: poor paper quality, low-resolution scanning, printing defects, folded or wrinkled receipts, complex layouts with many irrelevant text items, small font sizes, and variable formatting across different vendors. These real-world conditions make SROIE more challenging than controlled document datasets, testing models' robustness to noise and layout variation.

SROIE's three-task structure (localization, OCR, key information extraction) enables comprehensive evaluation of end-to-end receipt understanding systems. The key information extraction task, requiring models to extract four critical fields (company name, date, address, total amount), mirrors real-world use cases where structured data must be extracted from unstructured receipt images.

## Dataset Statistics

**Total Images:** 1,000 scanned receipts
- **Training set:** 626 images with annotations
- **Test set:** 347 images (annotations private)
- **Test set split:** Task 1-2 (199 images), Task 3 (347 images)

**Text Characteristics:**
- Average ~30-50 text instances per receipt
- Font sizes: 8-16pt (small text common)
- Languages: Primarily English, some Chinese/local languages
- Layout: Single column, variable density

**Image Properties:**
- Resolution: Variable (mostly 720-1500 pixels height)
- Format: JPG
- Quality: Variable (simulates real scanning conditions)
- Challenges: Skew, blur, folds, stains, low contrast

**Key Fields to Extract:**
1. **Company:** Business name (e.g., "STARBUCKS COFFEE")
2. **Date:** Transaction date (e.g., "30/06/2018")
3. **Address:** Business address (often multi-line)
4. **Total:** Total payment amount (e.g., "27.50")

## Task Description

SROIE defines three progressive tasks that build on each other:

### Task 1: Scanned Receipt Text Localization

**Goal:** Detect and localize all text regions in receipt images.

**Input:** Receipt image
**Output:** Bounding boxes (x1, y1, x2, y2, x3, y3, x4, y4) for each text region

**Annotation Format:**
```
x1,y1,x2,y2,x3,y3,x4,y4,text
142,12,235,12,235,28,142,28,"STARBUCKS"
```

**Challenges:**
- Dense text with minimal spacing
- Variable font sizes (item names vs. prices)
- Table-like structures (items and prices aligned)
- Decorative elements (logos, dividers)

### Task 2: Scanned Receipt OCR

**Goal:** Recognize text from detected regions (assumes perfect localization).

**Input:** Cropped text regions from Task 1
**Output:** Transcribed text for each region

**Evaluation:** Character-level and word-level accuracy
- Case-insensitive matching
- Punctuation and whitespace normalized

**Challenges:**
- Small text at low resolution
- Printing artifacts and ink bleeding
- Similar characters (0/O, 1/l, 5/S)
- Numeric precision (prices, quantities)

### Task 3: Key Information Extraction

**Goal:** Extract four key fields from the entire receipt.

**Input:** Receipt image (OCR text may be provided or model must perform it)
**Output:** Structured JSON with company, date, address, total

**Example Output:**
```json
{
  "company": "STARBUCKS COFFEE",
  "date": "30/06/2018",
  "address": "123 MAIN ST, SINGAPORE 123456",
  "total": "27.50"
}
```

**Challenges:**
- Identifying which text belongs to target fields
- Multi-line fields (address often spans 2-3 lines)
- Format variation (date formats, company name vs. store ID)
- Noise from irrelevant text (disclaimers, promotions)

## Evaluation Metrics

### Task 1: Text Localization
**Metric:** Precision, Recall, H-mean (F1-score)

**Matching criterion:**
- IoU ≥ 0.5 between predicted and ground truth boxes
- One-to-one matching (each prediction matches at most one ground truth)

**Formula:**
```
Precision = Correct detections / Total detections
Recall = Correct detections / Total ground truth
H-mean = 2 × (Precision × Recall) / (Precision + Recall)
```

### Task 2: OCR
**Metrics:** Character accuracy, word accuracy (case-insensitive)

**Normalization:**
- Convert to lowercase
- Remove leading/trailing whitespace
- Exact character match required

### Task 3: Key Information Extraction
**Metric:** Exact match F1-score per field, macro-averaged F1

**Matching rules:**
- Exact string match after normalization
- Field-level precision and recall
- Macro-average: mean F1 across four fields

**Per-field scoring:**
```
Precision_field = Correct extractions / Predictions for field
Recall_field = Correct extractions / Ground truth instances
F1_field = 2 × (Precision × Recall) / (Precision + Recall)

Final Score = (F1_company + F1_date + F1_address + F1_total) / 4
```

## Example Data

**Receipt Image Features:**
```
═══════════════════════════
  STARBUCKS COFFEE
  123 MAIN STREET
  SINGAPORE 123456
  TEL: 6123-4567
═══════════════════════════

Cashier: JOHN
Date: 30/06/2018  15:23

1 Latte (Grande)      5.50
1 Americano (Tall)    4.50
2 Croissant          12.00
─────────────────────────
Subtotal:            22.00
Tax (10%):            2.20
─────────────────────────
TOTAL:               27.50
═══════════════════════════
Thank you for your visit!
═══════════════════════════
```

**Target Extractions:**
- Company: "STARBUCKS COFFEE"
- Date: "30/06/2018"
- Address: "123 MAIN STREET SINGAPORE 123456"
- Total: "27.50"

## Common Challenges

**Layout Complexity**
Receipts have dense, table-like layouts with aligned columns (item names, quantities, prices). Distinguishing structure from plain text is difficult.

**Field Ambiguity**
- Multiple date-like strings (transaction date vs. expiry dates)
- Multiple amounts (subtotal, tax, total, individual items)
- Company name vs. store ID vs. cashier name
- Partial addresses (street without city, or vice versa)

**OCR Quality**
Low-resolution scanning and poor printing quality lead to OCR errors that propagate to extraction. Models must be robust to noisy OCR.

**Format Variation**
Each vendor uses different receipt formats:
- Date formats: DD/MM/YYYY, MM/DD/YYYY, YYYY-MM-DD
- Amount formats: with/without currency symbols, comma separators
- Address formats: single-line vs. multi-line

**Multilingual Text**
Receipts may contain mixed languages (English + Chinese, English + Malay), requiring multilingual OCR capabilities.

## Leaderboard and SOTA Results

**ICDAR 2019 Competition Winners:**

**Task 1 (Localization):**
- Winner: H-mean ~96%
- Top methods: CRAFT-based detection, multi-scale feature pyramids

**Task 2 (OCR):**
- Winner: ~95% word accuracy
- Top methods: CRNN, Attention-based recognizers

**Task 3 (Key Information Extraction):**
- Winner: ~94% F1-score
- Top methods: Graph neural networks, LayoutLM-style multimodal models

**Recent SOTA (2023-2024):**
Modern document understanding models achieve:
- **LayoutLMv3:** ~96% F1 on Task 3
- **Donut:** ~95% F1 (end-to-end without OCR)
- **TILT:** ~97% F1 with pre-training on larger receipt datasets

**Challenges Remaining:**
- Generalization to unseen receipt formats
- Handling extremely poor quality scans
- Multi-line address extraction accuracy
- Small text recognition (discount codes, fine print)

## Practical Applications

**Expense Management**
Automated receipt processing for expense reports, reimbursement systems, and accounting software.

**Retail Analytics**
Extracting transaction data for customer behavior analysis, inventory management, and pricing optimization.

**Tax Compliance**
Digital receipt archival for tax audits and compliance verification.

**Consumer Apps**
Personal finance apps that automatically categorize spending from receipts.

**Fraud Detection**
Verifying receipt authenticity and detecting duplicate claims in insurance and expense systems.

## Dataset Limitations

**Small Scale**
With only 1,000 images, SROIE is relatively small compared to modern deep learning datasets. Models often require pre-training on larger datasets.

**Limited Field Types**
Only four fields are annotated, while real receipts contain many more: item lists, quantities, SKUs, payment methods, cashier names, etc.

**Language Bias**
Primarily English receipts with some Asian languages, lacking diversity in European and other language scripts.

**Format Bias**
Receipts are mostly from Singapore and surrounding regions, potentially limiting generalization to Western receipt formats.

**Quality Bias**
While the dataset includes challenging cases, extremely degraded receipts (severely torn, waterlogged) are underrepresented.

## See Also

- [CORD](cord.md) — Hierarchical receipt parsing with 42 classes
- [FUNSD](funsd.md) — Form understanding with entity linking
- [DocVQA](docvqa.md) — Document visual question answering
- [Document Benchmarks Overview](overview.md) — Complete document benchmark landscape
- [ANLS Metric](../metrics/anls.md) — Alternative metric for information extraction
- [Document OCR Leaderboard](../leaderboards/document-ocr.md) — Current SOTA models
