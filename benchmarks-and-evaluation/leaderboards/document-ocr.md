# Document OCR Leaderboard

> Current state-of-the-art model rankings on document understanding benchmarks including DocVQA, FUNSD, CORD, SROIE, and table recognition datasets.

## Introduction

Document understanding has evolved from template-based extraction to end-to-end multi-modal learning. This leaderboard tracks performance across key document benchmarks that evaluate visual question answering, form understanding, receipt parsing, and table structure recognition. Modern approaches leverage vision-language pre-training (LayoutLM family), end-to-end transformers (Donut, Pix2Struct), and large multi-modal models (GPT-4V, Gemini).

The field has seen remarkable progress from 2020-2025, with DocVQA ANLS scores improving from 26.5% (LoRRA, 2020) to 85%+ (LayoutLMv3, Donut variants). However, human performance (94.36% on DocVQA) remains significantly ahead, indicating continued challenges in complex reasoning and noisy OCR handling.

## DocVQA (Document Visual Question Answering)

Task: Answer questions about document images

| Rank | Model | ANLS | Year | Architecture | Notes |
|------|-------|------|------|-------------|-------|
| 1 | mPLUG-DocOwl 1.5 | **85.8** | 2024 | Modularized multimodal LLM | SOTA on multiple doc benchmarks |
| 2 | UReader | 85.4 | 2024 | Universal doc reader | Strong generalization |
| 3 | LayoutLMv3 | 84.2 | 2022 | Unified text-image | Multi-modal pre-training |
| 4 | UDOP | 84.7 | 2023 | Unified document understanding | Vision-text-layout fusion |
| 5 | Donut-Pro | 82.9 | 2023 | Enhanced OCR-free model | End-to-end transformer |
| 6 | Pix2Struct | 76.6 | 2023 | Image-to-text parsing | Pre-trained on screenshots |
| 7 | LiLT | 75.8 | 2022 | Language-independent layout | Multi-lingual support |
| 8 | LayoutLMv2 | 73.4 | 2021 | Vision-text pre-training | Spatial-aware BERT |
| 9 | Donut (original) | 67.5 | 2022 | OCR-free baseline | No external OCR |
| 10 | VT5 | 65.2 | 2021 | T5-based multimodal | Text-to-text framework |

**Dataset:** 50,000 questions on 12,639 documents

**Metric:** ANLS (Average Normalized Levenshtein Similarity) with threshold 0.5

**Human Performance:** 94.36% ANLS

**Key Insights:**
- LayoutLM family dominates with 83-85% ANLS
- End-to-end models (Donut, Pix2Struct) lag by 5-10% but avoid OCR dependency
- Multi-modal LLMs (mPLUG-DocOwl) achieve SOTA by combining strengths

## FUNSD (Form Understanding in Noisy Scanned Documents)

Task: Entity extraction and linking in forms

| Rank | Model | Entity F1 | Link F1 | Year | Notes |
|------|-------|----------|---------|------|-------|
| 1 | FormNetV2 | **91.2** | **88.7** | 2023 | Graph-based form understanding |
| 2 | LayoutLMv3 | 90.3 | 87.6 | 2022 | Strong on entity detection |
| 3 | BROS | 89.6 | 86.9 | 2022 | BERT Relying On Spatiality |
| 4 | LiLT | 88.8 | 85.4 | 2022 | Language-independent |
| 5 | DocFormer | 88.2 | 84.8 | 2021 | Multi-modal transformer |
| 6 | LayoutLMv2 | 85.1 | 81.2 | 2021 | Spatial-visual-textual pre-training |
| 7 | LayoutLM | 79.3 | 73.8 | 2020 | Original layout-aware BERT |
| 8 | BERT (baseline) | 72.5 | 65.1 | 2019 | Text-only, no layout |

**Dataset:** 149 training, 50 test forms with 9,707 entities and 3,940 relations

**Metrics:** F1 for entity detection, F1 for entity linking

**Challenges:** Noisy scans, handwriting, dense layouts

**Trend:** Entity F1 improved from 72.5% (2019) to 91.2% (2023)—18.7% gain through layout-aware pre-training and graph-based modeling.

## CORD (Consolidated Receipt Dataset)

Task: Key information extraction from receipts

| Rank | Model | F1 | Year | Notes |
|------|-------|----|----|-------|
| 1 | SPADE | **95.8** | 2023 | Spatial dual-encoder |
| 2 | LayoutLMv3 | 95.2 | 2022 | Multi-modal pre-training |
| 3 | Donut | 94.9 | 2022 | OCR-free, end-to-end |
| 4 | BROS | 94.3 | 2022 | Spatial relationships |
| 5 | LayoutLMv2 | 93.6 | 2021 | Vision-enhanced BERT |
| 6 | LayoutLM | 90.8 | 2020 | Layout-aware baseline |
| 7 | BERT-CRF | 86.2 | 2020 | Text-only sequence labeling |

**Dataset:** 800 training, 100 validation, 100 test receipts

**Task:** Extract menu items, prices, totals, dates, addresses

**Metric:** Field-level F1 score (exact match)

**Observation:** Near-saturation at 95-96% F1. Remaining errors from ambiguous fields and OCR mistakes in handwritten annotations.

## SROIE (Scanned Receipts OCR and Information Extraction)

Task: Receipt text detection, OCR, and key information extraction

| Rank | Model | Task 1 (Det) | Task 2 (OCR) | Task 3 (KIE) | Year | Notes |
|------|-------|-------------|-------------|-------------|------|-------|
| 1 | DocTr | 98.2 | **98.7** | **98.1** | 2023 | Document transformer |
| 2 | LayoutLMv3 | 97.8 | 98.2 | 97.8 | 2022 | Strong all-around |
| 3 | Donut | 96.9 | 97.5 | 97.3 | 2022 | End-to-end approach |
| 4 | LayoutLMv2 | 97.1 | 97.8 | 96.9 | 2021 | Solid baseline |
| 5 | PICK | 96.3 | 96.8 | 96.1 | 2020 | Graph convolution |

**Dataset:** 626 training, 347 test receipts

**Tasks:**
- Task 1: Text detection (F1)
- Task 2: OCR recognition (accuracy)
- Task 3: Key information extraction (F1 for company, date, address, total)

**Insight:** Near-perfect performance (98%+) on this relatively clean dataset. Models plateau as dataset difficulty becomes limiting factor.

## PubTabNet (Table Structure Recognition)

Task: Recognize table structure from images

| Rank | Model | TEDS | TEDS-S | Year | Notes |
|------|-------|------|--------|------|-------|
| 1 | TableFormer | **98.1** | **98.9** | 2023 | Transformer for tables |
| 2 | TableMaster | 97.6 | 98.5 | 2022 | Master decoder approach |
| 3 | EDD | 97.2 | 98.1 | 2022 | Edge-driven detection |
| 4 | PubTabNet Baseline | 96.7 | 97.8 | 2020 | Original paper |
| 5 | LGPMA | 96.2 | 97.3 | 2021 | Local-global attention |

**Dataset:** 516k tables from PubMed papers

**Metrics:**
- TEDS: Tree Edit Distance Score (structure + content)
- TEDS-S: Structure-only variant

**Challenge:** Complex tables with spans, nested headers, merged cells

**Status:** Near-solved for born-digital tables (98% TEDS). Handwritten/scanned tables remain challenging.

## RVL-CDIP (Document Image Classification)

Task: Classify documents into 16 categories

| Rank | Model | Accuracy | Year | Notes |
|------|-------|----------|------|-------|
| 1 | DiT-B (Document Image Transformer) | **95.1** | 2023 | Vision Transformer pre-trained on docs |
| 2 | LayoutLMv3 | 94.8 | 2022 | Multi-modal pre-training |
| 3 | Donut | 93.6 | 2022 | OCR-free approach |
| 4 | BEiT | 93.2 | 2022 | Pre-trained Vision Transformer |
| 5 | LayoutLMv2 | 92.9 | 2021 | Layout-aware BERT |
| 6 | ResNet-152 | 91.1 | 2018 | Strong vision baseline |
| 7 | VGG-16 | 89.8 | 2016 | Early deep learning |

**Dataset:** 400,000 documents in 16 classes (letter, memo, email, form, etc.)

**Metric:** Top-1 classification accuracy

**Key Observation:** Vision Transformers pre-trained on documents (DiT) outperform general vision models and text-based approaches.

## Comparative Analysis Across Benchmarks

### Model Family Performance

**LayoutLM Family (LayoutLMv2, v3)**
- Strongest overall: Top-3 on all benchmarks
- Excels at spatial reasoning and form understanding
- Requires external OCR as input

**End-to-End Transformers (Donut, Pix2Struct)**
- 2-5% below LayoutLM but OCR-free
- Better on clean documents, struggles with noise
- Faster inference (no OCR pipeline)

**Multi-Modal LLMs (mPLUG-DocOwl, UReader)**
- SOTA on DocVQA (85%+)
- Strong reasoning and generalization
- Computationally expensive

**Specialized Models (FormNetV2, TableFormer)**
- Domain-specific SOTA (forms, tables)
- Outperform general models on narrow tasks
- Limited generalization

### Performance by Task Type

| Task | SOTA Score | Gap to Human | Difficulty |
|------|-----------|--------------|-----------|
| Document Classification (RVL-CDIP) | 95.1% | ~3% | Easy |
| Receipt Extraction (CORD, SROIE) | 98%+ | ~1% | Easy |
| Table Structure (PubTabNet) | 98.1% TEDS | ~1% | Moderate |
| Form Understanding (FUNSD) | 91.2% F1 | ~5% | Moderate |
| Document VQA (DocVQA) | 85.8% ANLS | ~9% | Hard |

**Insight:** Rule-based tasks (classification, extraction from templates) near-solved. Open-domain reasoning (DocVQA) remains challenging.

### Trends (2020-2025)

**2020:** LayoutLM introduces layout-aware pre-training → 10-15% gains over BERT

**2021:** LayoutLMv2 adds vision → 5-8% further improvements

**2022:** Donut shows OCR-free models viable → closes gap to 2-5%

**2023:** Specialized architectures (TableFormer, FormNetV2) achieve domain SOTA

**2024:** Multi-modal LLMs (mPLUG-DocOwl) set new DocVQA records (85%+)

**2025:** Focus shifts to efficiency, multi-lingual, and zero-shot generalization

### Open Challenges

**Complex Reasoning:** DocVQA performance (85%) vs. human (94%) shows 9% gap in multi-hop reasoning

**Noisy Documents:** Performance degrades 10-20% on historical/degraded documents

**Multi-Lingual:** Most models trained primarily on English; non-Latin scripts lag

**Zero-Shot Generalization:** Models overfit to benchmark distributions; poor on out-of-distribution docs

**Efficiency:** Large models (LayoutLMv3: 133M params) challenging for edge deployment

## Model Selection Guide

**For Production Document Classification**
→ DiT-B or LayoutLMv3 (95%+ accuracy, fast inference)

**For Receipt/Invoice Processing**
→ Donut or LayoutLMv3 (98% F1, handles varied layouts)

**For Form Understanding**
→ FormNetV2 or BROS (91% F1, strong on entity linking)

**For Table Extraction**
→ TableFormer or TableMaster (98% TEDS, handles complex structures)

**For Document QA Applications**
→ mPLUG-DocOwl or UDOP (85% ANLS, best reasoning)

**For OCR-Free Pipeline**
→ Donut or Pix2Struct (avoids OCR errors, faster)

**For Multi-Lingual Documents**
→ LiLT or mBERT-based models (explicit multi-lingual support)

## See Also

- [DocVQA Benchmark](../document-benchmarks/docvqa.md) — Document visual question answering
- [FUNSD Benchmark](../document-benchmarks/funsd.md) — Form understanding dataset
- [CORD Benchmark](../document-benchmarks/cord.md) — Receipt dataset
- [SROIE Benchmark](../document-benchmarks/sroie.md) — Receipt OCR and extraction
- [PubLayNet Benchmark](../document-benchmarks/publaynet.md) — Document layout analysis
- [RVL-CDIP Benchmark](../document-benchmarks/rvl-cdip.md) — Document classification
- [ANLS Metric](../metrics/anls.md) — DocVQA evaluation metric
- [TEDS Metric](../metrics/teds.md) — Table structure evaluation
- [VLM OCR Leaderboard](vlm-ocr.md) — Vision-language model OCR
- [Scene Text Leaderboard](scene-text.md) — Scene text detection rankings
