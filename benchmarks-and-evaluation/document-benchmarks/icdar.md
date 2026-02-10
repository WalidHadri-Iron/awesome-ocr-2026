# ICDAR Document Analysis Competitions

> Long-running series of competitive benchmarks from the International Conference on Document Analysis and Recognition, covering table detection, historical documents, form understanding, and formula recognition since 1993.

| Property | Value |
|----------|-------|
| **Competition Series** | ICDAR (International Conference on Document Analysis and Recognition) |
| **Tasks** | Table detection/recognition, historical documents, formula recognition, layout analysis |
| **First Edition** | ICDAR 1993 |
| **Frequency** | Biennial (every 2 years) |
| **Organization** | IAPR TC-10 and TC-11 |
| **Website** | [icdar competitions](http://www.icdar.org/) |
| **Notable Competitions** | 2013 (tables), 2015 (historical), 2019 (tables, SROIE), 2021 (historical), 2024 (manuscripts) |
| **Impact** | Benchmark standards, evaluation protocols adopted field-wide |

## Overview

The ICDAR competition series represents the longest-running and most influential benchmarking effort in document analysis and recognition. Since 1993, ICDAR has hosted dozens of competitions that have shaped research priorities, established evaluation standards, and driven innovation in OCR, layout analysis, table understanding, and specialized document types. Unlike standalone datasets, ICDAR competitions provide comprehensive evaluation frameworks including datasets, metrics, baselines, and competitive leaderboards that push state-of-the-art forward every two years.

ICDAR competitions cover diverse document analysis challenges: recognizing text in historical manuscripts, extracting tables from PDFs, understanding mathematical formulas, analyzing chemical diagrams, and processing multilingual documents. Each competition typically runs for 6-12 months, allowing participants to develop and refine systems before final evaluation on held-out test sets. Winners present their approaches at the ICDAR conference, disseminating best practices and novel techniques to the research community.

The impact of ICDAR competitions extends far beyond academic research. Evaluation protocols developed for ICDAR (DetEval for text detection, TEDS for table recognition) have become industry standards. Benchmark datasets released through ICDAR (FUNSD, SROIE, historical document collections) are widely used for training and evaluation. Companies and research labs use ICDAR tasks to validate commercial systems and guide product development.

## Major ICDAR Competition Categories

### 1. Table Detection and Recognition

**ICDAR 2013: Table Competition**
- **Focus:** Table detection and structure recognition in born-digital PDFs
- **Datasets:** Scientific papers, business documents
- **Tasks:** Detect table regions, extract cell structure
- **Legacy:** Established table evaluation protocols

**ICDAR 2019: cTDaR (Competition on Table Detection and Recognition)**
- **Track A:** Table detection (locate table regions)
- **Track B:** Table structure recognition (extract rows, columns, cells)
- **Datasets:** Modern documents (Track A) and archival documents (Track B)
- **Innovation:** Combined detection and structure tasks
- **Metric:** TEDS (Tree Edit Distance Score) introduced

**ICDAR 2021: Table Recognition**
- **Focus:** Complex tables with merged cells, nested structures
- **Challenge:** Financial reports, scientific papers with complex tables

**Key Advances:**
- Deep learning methods (Faster R-CNN, Mask R-CNN) dominate
- Graph neural networks for structure understanding
- End-to-end approaches combining detection and recognition

### 2. Historical Document Analysis

**ICDAR 2015: Text Line Detection in Historical Documents**
- **Dataset:** ANDAR-TL-1K (1,300 images from 18th-19th century)
- **Challenge:** Text lines in manuscript form with variable spacing
- **Applications:** Digital humanities, archival digitization

**ICDAR 2019: Historical Book Analysis**
- **Tasks:** Page segmentation, text line detection, text recognition
- **Documents:** Historical books with complex layouts
- **Challenges:** Degraded paper, faded ink, printing artifacts

**ICDAR 2021: Historical Document Classification**
- **Goal:** Classify historical documents by type and period
- **Methods:** CNN-based classification, transfer learning

**ICDAR 2024: HTR-Simancas**
- **Task:** Handwritten text recognition in difficult historical documents
- **Challenge:** 16th-century manuscripts with challenging paleography

**Key Advances:**
- Specialized models for historical text (degradation-aware training)
- Transfer learning from printed to handwritten text
- Multi-task learning (layout + recognition)

### 3. Formula and Mathematical Notation Recognition

**ICDAR 2013-2021: CROHME (Competition on Recognition of Online Handwritten Mathematical Expressions)**
- **Focus:** Recognizing handwritten mathematical formulas
- **Input:** Online (stroke-level) and offline (image) formats
- **Output:** LaTeX or MathML representation
- **Challenges:** Complex notation (fractions, matrices, integrals), ambiguous symbols

**ICDAR 2024: Printed Formula Recognition**
- **Focus:** Recognizing typeset mathematical formulas from documents
- **Applications:** Scientific paper parsing, educational technology

**Key Advances:**
- Attention-based sequence models
- Tree-structured decoders for hierarchical formulas
- Vision transformers for formula recognition

### 4. Scene Text and Document Layout

**ICDAR 2003-2015: Robust Reading Competitions**
- Covered in [Scene Text Benchmarks](../scene-text-benchmarks/overview.md)

**ICDAR 2017-2019: Page Object Detection**
- **Task:** Detect various page elements (text, figures, tables, formulas)
- **Datasets:** Scientific papers, books, magazines
- **Applications:** Content extraction, accessibility

### 5. Information Extraction

**ICDAR 2019: SROIE (Scanned Receipt OCR and Information Extraction)**
- Detailed in [SROIE page](sroie.md)
- Three tasks: localization, OCR, key information extraction
- Real-world receipts with challenging conditions

**ICDAR 2021: Document Visual Question Answering**
- Based on DocVQA dataset (see [DocVQA page](docvqa.md))
- Question answering on document images

## ICDAR Evaluation Protocols

### DetEval (Text Detection Evaluation)

**Standard protocol for text detection:**
- One-to-one matching between predictions and ground truth
- Area overlap ratio (typically 0.5 threshold)
- Precision, Recall, H-mean (F1-score)

**Handling:**
- Many-to-one matches: Multiple detections for one ground truth (precision penalty)
- One-to-many matches: One detection covering multiple ground truth (recall penalty)

**Variations:**
- TIoU (Total Intersection over Union): Sum IoU across all matches
- Polygon-based evaluation: For curved text

### TEDS (Tree Edit Distance Score)

**For table structure evaluation:**
- Represent table as HTML tree
- Compute edit distance between predicted and ground truth trees
- Normalize by max tree size
- **TEDS-Struct:** Structure only (ignore cell content)
- **TEDS:** Structure + content

**Formula:**
```
TEDS = 1 - (EditDistance(pred_tree, gt_tree) / max(|pred_tree|, |gt_tree|))
```

### CER/WER for Recognition

Character Error Rate and Word Error Rate for OCR evaluation.

See [CER-WER page](../metrics/cer-wer.md) for details.

## Competition Structure

**Typical Timeline:**
1. **Announcement (T-12 months):** Task definition, registration opens
2. **Training Data Release (T-9 months):** Participants receive training set
3. **Development Phase (T-9 to T-3 months):** Teams develop systems
4. **Test Data Release (T-1 month):** Test set released (labels withheld)
5. **Submission Deadline (T-2 weeks):** Teams submit predictions
6. **Results Announcement (T):** Evaluation results released
7. **Conference Presentation (T+1 month):** Winners present at ICDAR

**Participation:**
- Open to academic and industrial teams
- Multiple tracks (with/without additional training data)
- Baseline systems usually provided
- Detailed evaluation reports published

## Historical Impact

**1993-2005: Establishing Foundations**
- Early competitions on character recognition, text detection
- Focus on Latin scripts, printed documents
- Baselines from traditional computer vision

**2005-2015: Scale and Diversity**
- Larger datasets (thousands of images)
- Multilingual text, diverse scripts (Chinese, Arabic, Indic)
- Deep learning begins outperforming traditional methods

**2015-2020: Deep Learning Era**
- CNN-based methods dominate
- End-to-end trainable systems
- Attention mechanisms, transformers emerge

**2020-2025: Multimodal and VLM Era**
- Vision-language models applied to document tasks
- Large-scale pre-training on documents
- Zero-shot and few-shot evaluation

## Key Insights from ICDAR Competitions

**1. Evaluation Matters**
Well-designed evaluation protocols (DetEval, TEDS) enable fair comparison and guide research.

**2. Transfer Learning Works**
Pre-training on large datasets (ImageNet, IIT-CDIP, PubLayNet) consistently improves performance on ICDAR tasks.

**3. Domain Gap is Significant**
Models trained on modern documents often fail on historical documents; domain adaptation crucial.

**4. Multi-Task Learning Helps**
Joint training on detection + recognition, or layout + semantics, outperforms pipeline approaches.

**5. Data Augmentation is Essential**
Especially for small datasets (historical documents), augmentation dramatically improves generalization.

## Recent Competitions (2024-2025)

**ICDAR 2024 Highlights:**
- Few and Many Shot Layout Segmentation of Ancient Manuscripts
- Handwritten Text Recognition in Difficult Historical Documents
- Multi-page Document Visual Question Answering
- Scientific Figure and Table Extraction

**Emerging Trends:**
- Multi-page document understanding
- Cross-lingual and multilingual evaluation
- Few-shot learning for rare document types
- Integration of VLMs (GPT-4V, Claude) as baselines

## Accessing ICDAR Datasets

**Official Resources:**
- **RRC (Robust Reading Competition):** [rrc.cvc.uab.es](https://rrc.cvc.uab.es/)
- **ICDAR Conference Archives:** [icdar.org](http://www.icdar.org/)
- **Papers:** Competition reports published in ICDAR proceedings

**Third-Party Mirrors:**
- Hugging Face Datasets
- Kaggle
- Roboflow Universe

**Licensing:**
Most ICDAR datasets are free for research use; commercial use may require permission.

## Practical Applications

**Digital Libraries**
ICDAR historical document competitions directly support library digitization efforts.

**Academic Publishing**
Table detection/recognition enables automated extraction from scientific papers.

**Financial Services**
Formula recognition supports processing of financial reports and quantitative documents.

**Healthcare**
Handwriting recognition in medical forms and prescriptions.

**Legal and Compliance**
Document classification and information extraction for legal discovery.

## See Also

- [Document Benchmarks Overview](overview.md) — Complete document benchmark landscape
- [SROIE](sroie.md) — ICDAR 2019 receipt competition
- [Scene Text Benchmarks](../scene-text-benchmarks/overview.md) — ICDAR robust reading competitions
- [TEDS Metric](../metrics/teds.md) — Table evaluation metric from ICDAR 2019
- [Document OCR Leaderboard](../leaderboards/document-ocr.md) — Current top models
