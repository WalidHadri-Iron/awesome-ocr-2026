# CORD

> Consolidated Receipt Dataset with hierarchical annotations: 11,000 Indonesian receipts with 42 fine-grained semantic classes for structured post-OCR parsing.

| Property | Value |
|----------|-------|
| **Dataset** | CORD (Consolidated Receipt Dataset for Post-OCR Parsing) |
| **Task** | Hierarchical information extraction, semantic parsing |
| **Size** | 11,000 receipt images (800 train, 100 val, 100 test with full annotations) |
| **Release** | 2019 (NeurIPS Document Intelligence Workshop) |
| **Developer** | Clova AI (NAVER) |
| **Paper** | ["CORD: A Consolidated Receipt Dataset for Post-OCR Parsing"](https://openreview.net/forum?id=SJl3z659UH) |
| **GitHub** | [clovaai/cord](https://github.com/clovaai/cord) |
| **Download** | [Hugging Face](https://huggingface.co/datasets/Voxel51/consolidated_receipt_dataset) |
| **License** | MIT |
| **Classes** | 5 superclasses, 42 subclasses |

## Overview

CORD is a comprehensive receipt understanding dataset that goes beyond simple key field extraction to hierarchical semantic parsing. Developed by Clova AI (NAVER) and presented at the NeurIPS 2019 Document Intelligence Workshop, CORD provides the first publicly available dataset with both box-level OCR annotations and fine-grained multi-level parsing labels.

Unlike SROIE which extracts only 4 fields, CORD annotates receipts with 42 fine-grained classes organized into a 5-level hierarchy: menu items with prices, quantities, and descriptions; payment information including subtotals and change; store metadata; void transactions; and miscellaneous elements. This hierarchical structure mirrors real-world receipt parsing requirements in accounting, expense management, and retail analytics systems.

The dataset consists of 11,000 Indonesian receipts collected from diverse shops and restaurants, with 1,000 fully annotated for training/validation/testing and 10,000 providing OCR-only annotations for semi-supervised learning. CORD's multi-level semantic labels enable training models that understand not just what text says, but what it means in the context of a receipt—distinguishing menu items from payment totals, item prices from tax amounts, and valid transactions from voided ones.

## Dataset Statistics

**Full Annotations:**
- Training: 800 receipts
- Validation: 100 receipts
- Test: 100 receipts
- **Total fully annotated:** 1,000 receipts

**Additional OCR Annotations:**
- 10,000 receipts with box/text annotations only (no parsing labels)
- Useful for semi-supervised learning and OCR pre-training

**Text Characteristics:**
- Average ~40-60 text boxes per receipt
- Languages: Indonesian (primary), some English
- Typical menu items: 10-20 per receipt
- Font sizes: Variable (6-16pt)

**Image Properties:**
- Resolution: Variable, typically 800-2000 pixels height
- Format: PNG
- Quality: High-quality scans and photos
- Sources: Restaurants, cafes, retail stores

**Annotation Structure:**
Each receipt has:
- **Quad boxes:** (x1,y1,x2,y2,x3,y3,x4,y4) for arbitrary orientation
- **OCR text:** Ground truth transcriptions
- **Category:** One of 42 semantic classes
- **is_key flag:** Identifies key fields that link to other elements

## Task Description

CORD focuses on **post-OCR parsing**: given OCR results (text and bounding boxes), extract structured information organized by semantic categories.

### Hierarchical Semantic Classes

**8 Superclasses:**
1. **menu:** Items purchased (food, products, services)
2. **subtotal:** Subtotal amounts before tax/discounts
3. **total:** Final amount to pay
4. **void_menu:** Voided/cancelled items
5. **void_total:** Voided totals
6. **payment:** Payment method and related information
7. **etc:** Miscellaneous information
8. **store:** Store/business metadata

**42 Subclasses (examples):**

**Menu hierarchy:**
- `menu.nm`: Item name (e.g., "Espresso", "Caesar Salad")
- `menu.num`: Quantity (e.g., "2x", "3")
- `menu.unitprice`: Price per unit
- `menu.price`: Total price for item
- `menu.cnt`: Item count indicators
- `menu.discountprice`: Discounted price
- `menu.etc`: Other menu-related text

**Total hierarchy:**
- `total.total_price`: Final amount
- `total.cashprice`: Cash payment amount
- `total.changeprice`: Change returned
- `total.creditcardprice`: Credit card payment

**Subtotal hierarchy:**
- `subtotal.subtotal_price`: Pre-tax total
- `subtotal.tax_price`: Tax amount
- `subtotal.service_price`: Service charge
- `subtotal.discount_price`: Discount amount

**Store hierarchy:**
- `store.store_name`: Business name
- `store.store_addr`: Address
- `store.store_tel`: Phone number
- `store.store_registration`: Business registration number

**Void hierarchies:** Similar structure for voided transactions

### Parsing Task

**Input:**
- Receipt image OR
- OCR results (boxes + text)

**Output:**
Structured JSON with hierarchical organization:

```json
{
  "menu": [
    {
      "nm": "AMERICANO",
      "num": "2",
      "price": "10000"
    },
    {
      "nm": "CROISSANT",
      "num": "1",
      "unitprice": "4500",
      "price": "4500"
    }
  ],
  "subtotal": {
    "subtotal_price": "14500",
    "tax_price": "1450"
  },
  "total": {
    "total_price": "15950",
    "cashprice": "20000",
    "changeprice": "4050"
  },
  "store": {
    "store_name": "CAFE EXAMPLE",
    "store_addr": "Jakarta, Indonesia"
  }
}
```

## Evaluation Metrics

CORD evaluation uses **field-level F1-scores** similar to SROIE but with many more classes:

### Per-Class F1-Score

For each of the 42 subclasses:
```
Precision_class = Correct predictions / Total predictions for class
Recall_class = Correct predictions / Ground truth instances of class
F1_class = 2 × (Precision × Recall) / (Precision + Recall)
```

### Macro-Averaged F1

Average F1 across all classes (gives equal weight to rare and common classes):
```
Macro-F1 = (Σ F1_class) / 42
```

### Micro-Averaged F1

Aggregate all predictions across classes:
```
Micro-Precision = Total correct / Total predictions
Micro-Recall = Total correct / Total ground truth
Micro-F1 = 2 × (Micro-Precision × Micro-Recall) / (Micro-Precision + Micro-Recall)
```

### Matching Rules

**Exact match:** Text must exactly match ground truth (after normalization)
- Case-insensitive
- Leading/trailing whitespace removed
- Numbers: exact match required (10.00 ≠ 10)

**Bounding box match:** Not required for parsing task (assumes OCR given), but can be evaluated for end-to-end systems.

### Class-Specific Metrics

Key classes often reported separately:
- Menu items (most common, most important)
- Total price (critical field)
- Store name (identification)
- Payment information (accounting)

## Example Data

**Typical Receipt Structure:**

```
╔═══════════════════════════════╗
║     WARUNG MAKAN PADANG       ║
║   Jl. Sudirman No. 123        ║
║   Jakarta, Indonesia          ║
║   Tel: 021-1234567            ║
╠═══════════════════════════════╣
║                               ║
║ 2x Nasi Goreng      @ 25000  ║
║                       50000   ║
║ 1x Es Teh            @ 5000   ║
║                        5000   ║
║ 1x Sate Ayam         @ 30000  ║
║                       30000   ║
║                               ║
╟───────────────────────────────╢
║ Subtotal:            85000    ║
║ Tax (10%):            8500    ║
║ Service:              4250    ║
╟───────────────────────────────╢
║ TOTAL:               97750    ║
║                               ║
║ Cash:               100000    ║
║ Change:               2250    ║
╚═══════════════════════════════╝
```

**Parsed Output:**
```json
{
  "store": {
    "store_name": "WARUNG MAKAN PADANG",
    "store_addr": "Jl. Sudirman No. 123, Jakarta",
    "store_tel": "021-1234567"
  },
  "menu": [
    {"nm": "Nasi Goreng", "num": "2", "unitprice": "25000", "price": "50000"},
    {"nm": "Es Teh", "num": "1", "unitprice": "5000", "price": "5000"},
    {"nm": "Sate Ayam", "num": "1", "unitprice": "30000", "price": "30000"}
  ],
  "subtotal": {
    "subtotal_price": "85000",
    "tax_price": "8500",
    "service_price": "4250"
  },
  "total": {
    "total_price": "97750",
    "cashprice": "100000",
    "changeprice": "2250"
  }
}
```

## Common Challenges

**Hierarchical Relationships**
Linking quantities to items, prices to items, and understanding which text belongs to which menu entry requires spatial and semantic reasoning.

**Fine-Grained Distinctions**
- Distinguishing `unitprice` from `price` (per-item vs. total)
- Separating `subtotal_price` from `total_price`
- Identifying voided items vs. regular items

**Language-Specific Issues**
Indonesian receipts contain:
- Mixed Indonesian/English text
- Local currency formatting (Rupiah)
- Indonesian number conventions
- Abbreviated local terms

**Variable Layouts**
Different stores use different receipt formats:
- Tabular (aligned columns) vs. free-form
- Prices before vs. after item names
- Quantity formats: "2x", "2 X", "QTY: 2"

**Noise and OCR Errors**
Models must handle OCR mistakes in amounts (critical for accounting) and item names (affects categorization).

**Class Imbalance**
Common classes (menu.nm, menu.price) have many examples, while rare classes (void transactions, specific payment types) have few, making learning difficult.

## SOTA Results

**Baseline (CORD Paper, 2019):**
- Graph Convolution + BiLSTM: ~85% Macro-F1
- BERT + Spatial Embeddings: ~87% Macro-F1

**Recent SOTA (2023-2024):**
- **LayoutLMv3:** ~92% Macro-F1
- **BROS (BERT Relying On Spatiality):** ~90% Macro-F1
- **DocFormer:** ~91% Macro-F1
- **Donut (end-to-end):** ~89% Macro-F1 (no external OCR)

**Key Improvements:**
- Multi-modal transformers (text + layout + image)
- Pre-training on large document datasets (IIT-CDIP, PubLayNet)
- Graph neural networks for spatial relationships
- Self-attention over 2D spatial positions

**Remaining Challenges:**
- Rare classes still difficult (void transactions)
- Fine-grained distinctions (unitprice vs. price)
- Generalization to unseen receipt formats
- Handling multi-page or stapled receipts

## Practical Applications

**Accounting Automation**
Automated bookkeeping systems that extract line items, taxes, and totals for financial records.

**Expense Management**
Corporate expense systems parsing receipts for reimbursement, with detailed item-level tracking.

**Retail Analytics**
Analyzing customer purchases at item level: product popularity, pricing strategies, upselling patterns.

**Tax Compliance**
Detailed receipt archival for tax audits, with line-item verification.

**Inventory Management**
Tracking product sales through receipt parsing, monitoring stock levels and trends.

**Consumer Price Comparison**
Apps comparing prices across stores by parsing receipts from multiple vendors.

## Dataset Advantages

**Hierarchical Annotations**
First dataset with multi-level semantic labels, enabling structured extraction beyond flat key-value pairs.

**Large Scale (with OCR-only data)**
10,000 additional receipts provide OCR training data for semi-supervised learning.

**Fine-Grained Classes**
42 subclasses cover diverse receipt elements, supporting detailed parsing applications.

**Real-World Diversity**
Indonesian receipts from varied establishments (restaurants, cafes, retail) with different formats.

**is_key Annotations**
Explicit labels for key fields that link to other elements, aiding relational extraction.

## Dataset Limitations

**Small Fully-Annotated Set**
Only 1,000 receipts with parsing labels; 100-image test set may not capture full format diversity.

**Language and Geographic Bias**
Limited to Indonesian receipts; may not generalize to Western receipt formats, tax structures, or languages.

**Limited Field Coverage**
While more comprehensive than SROIE, still doesn't cover all receipt fields: loyalty points, discounts, tips, etc.

**Annotation Complexity**
Requires significant expertise to annotate 42 classes correctly; annotation errors possible in complex cases.

**Format Specificity**
Trained models may overfit to Indonesian receipt conventions (currency, tax labels, layout patterns).

## See Also

- [SROIE](sroie.md) — Simpler 4-field receipt extraction
- [FUNSD](funsd.md) — Form understanding with entity linking
- [DocVQA](docvqa.md) — Question answering over documents
- [Document Benchmarks Overview](overview.md) — All document datasets
- [F1 Score](../metrics/f1-precision-recall.md) — Evaluation metric explanation
- [Document OCR Leaderboard](../leaderboards/document-ocr.md) — Current top models
