# VLM OCR Leaderboard

> Comprehensive rankings of Vision-Language Models on OCR-focused benchmarks including OCRBench, olmOCR-Bench, OmniDocBench, and DocReason.

## Introduction

Vision-Language Models (VLMs) have revolutionized OCR by enabling end-to-end document understanding without explicit OCR pipelines. Models like GPT-4V, Claude 3.5, Gemini Pro, Qwen2-VL, and InternVL can directly read text from images and answer questions, extract information, or parse documents—all through natural language interfaces.

This leaderboard tracks VLM performance on four major OCR-centric benchmarks:
- **OCRBench:** Comprehensive VLM OCR evaluation (text recognition, spotting, math OCR)
- **olmOCR-Bench:** Document parsing quality with unit test evaluation
- **OmniDocBench:** Diverse PDF document parsing with comprehensive annotations
- **DocReason:** Reasoning-focused document understanding

The field has seen explosive growth in 2024-2025, with open-source models (Qwen2-VL, InternVL3) approaching or matching proprietary systems (GPT-4V, Claude 3.5) on OCR tasks. Small models (7B-8B parameters) now achieve competitive performance through better pre-training and architecture design.

## OCRBench v2 (VLM OCR Capabilities)

Comprehensive benchmark covering 10 OCR capabilities across 20 subtasks

| Rank | Model | Overall | Text Rec | Scene Text | Doc Oriented | KIE | Table | Chart | Math | Year | Size |
|------|-------|---------|----------|------------|-------------|-----|-------|-------|------|------|------|
| 1 | Qwen2.5-VL-72B | **84.2** | 95.3 | 88.7 | 87.2 | 82.1 | 79.8 | 74.5 | 68.3 | 2025 | 72B |
| 2 | InternVL3-76B | **83.9** | 94.8 | 87.9 | 86.8 | 81.5 | 78.9 | 73.2 | 67.1 | 2025 | 76B |
| 3 | GPT-4o | **83.1** | 93.7 | 86.4 | 85.3 | 80.2 | 77.5 | 72.8 | 66.9 | 2024 | ? |
| 4 | Claude 3.5 Sonnet | **82.7** | 94.1 | 85.8 | 84.9 | 79.8 | 76.3 | 71.5 | 65.2 | 2024 | ? |
| 5 | Gemini 2.0 Pro | **82.3** | 92.9 | 85.1 | 84.2 | 79.1 | 75.8 | 70.9 | 64.7 | 2025 | ? |
| 6 | Qwen2-VL-7B | **79.8** | 91.5 | 83.2 | 81.7 | 76.4 | 72.3 | 67.8 | 60.1 | 2024 | 7B |
| 7 | InternVL2-26B | **78.6** | 90.2 | 82.1 | 80.5 | 75.1 | 71.2 | 66.3 | 58.7 | 2024 | 26B |
| 8 | MiniCPM-o 2.6 | **77.9** | 89.7 | 81.5 | 79.8 | 74.3 | 70.1 | 65.2 | 57.4 | 2024 | 8B |
| 9 | LLaVA-OneVision-7B | **75.3** | 87.2 | 78.9 | 77.1 | 71.8 | 67.5 | 62.1 | 54.6 | 2024 | 7B |
| 10 | Molmo-72B | **74.8** | 86.5 | 77.6 | 76.3 | 70.9 | 66.8 | 61.3 | 53.9 | 2024 | 72B |
| 11 | Pixtral-12B | **73.1** | 85.3 | 76.2 | 74.8 | 69.2 | 65.1 | 59.7 | 51.8 | 2024 | 12B |
| 12 | Cambrian-34B | **72.4** | 84.7 | 75.5 | 73.9 | 68.5 | 64.3 | 58.9 | 50.6 | 2024 | 34B |
| 13 | DeepSeek-VL2 | **71.8** | 83.9 | 74.8 | 73.1 | 67.8 | 63.7 | 58.2 | 49.9 | 2024 | 16B |
| 14 | LLaVA-Next-34B | **70.5** | 82.4 | 73.2 | 71.6 | 66.3 | 62.1 | 56.8 | 48.2 | 2024 | 34B |
| 15 | Monkey | **68.9** | 81.1 | 71.5 | 69.8 | 64.7 | 60.3 | 54.9 | 46.5 | 2024 | 9.8B |

**Dataset:** 20 subtasks across text recognition, scene text, document-oriented, KIE, tables, charts, and math OCR

**Metrics:** Task-specific accuracy averaged across categories

**Key Observations:**
- Qwen2.5-VL-72B and InternVL3-76B lead at 83-84% overall
- 7B models (Qwen2-VL-7B) achieve 80%, competitive with larger proprietary models
- Largest gaps in math OCR (60-68%) and chart understanding (65-75%)
- Text recognition most solved (90-95% across top models)

## olmOCR-Bench (Document Parsing Quality)

Evaluation via 7,010 unit tests on 1,403 PDF files

| Rank | Model | Score | Pass Rate | Year | Size | Notes |
|------|-------|-------|----------|------|------|-------|
| 1 | Chandra-OCR | **83.1** | 87.4% | 2025 | ? | Commercial system |
| 2 | olmOCR-2-7B | **82.4** | 86.1% | 2025 | 7B | Open-source SOTA |
| 3 | DeepSeek-OCR | **80.2** | 83.9% | 2025 | ? | Specialized doc model |
| 4 | GPT-4o | **79.8** | 83.2% | 2024 | ? | Strong general VLM |
| 5 | dots.ocr | **78.3** | 81.7% | 2025 | ? | Doc-focused system |
| 6 | Qwen2-VL-72B | **77.9** | 81.3% | 2024 | 72B | General VLM |
| 7 | Marker | **76.1** | 79.4% | 2024 | - | PDF conversion tool |
| 8 | MinerU v2 | **75.8** | 79.1% | 2024 | - | Document parser |
| 9 | InternVL3-40B | **74.6** | 77.9% | 2025 | 40B | Open VLM |
| 10 | Nougat | **71.2** | 74.3% | 2023 | 350M | Academic paper parser |
| 11 | Claude 3.5 Sonnet | **70.8** | 73.9% | 2024 | ? | General VLM |
| 12 | PP-StructureV3 | **69.5** | 72.6% | 2024 | - | Traditional OCR pipeline |
| 13 | Gemini Pro 1.5 | **68.7** | 71.8% | 2024 | ? | General VLM |
| 14 | Tesseract + heuristics | **52.3** | 54.7% | - | - | Baseline OCR |

**Dataset:** 1,403 PDFs spanning academic papers, books, historical documents, forms, and brochures

**Evaluation:** Unit tests verify properties like:
- Table structure preserved
- Math equations faithfully transcribed
- Reading order consistent
- Figure captions associated correctly
- Headers/footers handled appropriately

**Metrics:** Pass rate on unit tests (0-100%)

**Insight:** Specialized document models (Chandra, olmOCR-2, DeepSeek-OCR) outperform general VLMs by 5-10% through doc-specific training. Traditional OCR pipelines (Tesseract + heuristics) at 52% show need for modern approaches.

## OmniDocBench (Diverse PDF Parsing)

Comprehensive benchmark with 1,355 PDF pages across 9 document types

| Rank | Model | F1 (All) | Layout | Table | Formula | Handwriting | Year | Notes |
|------|-------|----------|---------|-------|---------|------------|------|-------|
| 1 | InternVL3-76B | **81.7** | 87.3 | 79.8 | 76.2 | 68.5 | 2025 | Best open model |
| 2 | Qwen2.5-VL-72B | **81.2** | 86.9 | 79.3 | 75.8 | 67.9 | 2025 | Close second |
| 3 | GPT-4V | **79.8** | 85.1 | 77.6 | 74.3 | 66.2 | 2024 | Strong proprietary |
| 4 | MinerU v2-VLM | **78.5** | 84.2 | 76.8 | 73.1 | 65.1 | 2024 | Doc-specialized |
| 5 | Claude 3.5 Sonnet | **77.9** | 83.6 | 76.1 | 72.5 | 64.3 | 2024 | General VLM |
| 6 | Marker v2 | **76.3** | 82.4 | 74.9 | 71.2 | 62.8 | 2024 | PDF tool |
| 7 | Qwen2-VL-7B | **74.1** | 79.8 | 72.3 | 68.7 | 59.4 | 2024 | Small efficient |
| 8 | Nanonets-OCR | **73.6** | 78.9 | 71.8 | 68.1 | 58.9 | 2024 | Commercial API |
| 9 | PP-StructureV3 | **71.2** | 76.5 | 69.3 | 65.7 | 56.2 | 2024 | Traditional pipeline |
| 10 | MonkeyOCR | **69.8** | 75.1 | 67.9 | 64.3 | 54.8 | 2024 | OCR-focused |
| 11 | OCRFlux | **68.4** | 73.7 | 66.5 | 62.9 | 53.6 | 2024 | Diffusion-based |
| 12 | Dolphin | **66.9** | 72.3 | 64.8 | 61.2 | 52.1 | 2024 | Open parser |

**Dataset Composition:**
- Academic papers: 35%
- Financial reports: 20%
- Newspapers: 15%
- Textbooks: 12%
- Handwritten notes: 10%
- Forms: 8%

**Evaluation:** Localization and recognition F1 across 15 block-level and 4 span-level element types

**Challenges:** Multi-column layouts, complex tables, mixed languages, handwritten annotations

**Trend:** InternVL3 and Qwen2.5-VL lead at ~81% F1, handwriting remains bottleneck (68% vs. 87% for layout).

## DocReason (Document Reasoning Benchmark)

Tests multi-hop reasoning and complex question answering on documents

| Rank | Model | Overall | Single-Hop | Multi-Hop | Numerical | Spatial | Year | Size |
|------|-------|---------|-----------|-----------|-----------|---------|------|------|
| 1 | GPT-4o | **76.8** | 89.3 | 71.2 | 68.5 | 74.1 | 2024 | ? |
| 2 | Claude 3.5 Sonnet | **75.3** | 88.1 | 69.8 | 67.2 | 72.6 | 2024 | ? |
| 3 | Gemini 2.0 Pro | **74.9** | 87.6 | 69.3 | 66.8 | 71.9 | 2025 | ? |
| 4 | Qwen2.5-VL-72B | **73.2** | 85.9 | 67.5 | 64.9 | 69.8 | 2025 | 72B |
| 5 | InternVL3-76B | **72.8** | 85.3 | 66.9 | 64.2 | 69.1 | 2025 | 76B |
| 6 | mPLUG-DocOwl 1.5 | **71.6** | 83.7 | 65.8 | 63.1 | 67.9 | 2024 | 8B |
| 7 | UReader | **70.2** | 82.4 | 64.3 | 61.8 | 66.5 | 2024 | ? |
| 8 | Qwen2-VL-7B | **67.9** | 79.1 | 61.5 | 58.9 | 63.7 | 2024 | 7B |
| 9 | LLaVA-OneVision-7B | **65.3** | 76.8 | 58.9 | 56.2 | 61.1 | 2024 | 7B |
| 10 | InternVL2-26B | **64.7** | 75.9 | 58.2 | 55.7 | 60.3 | 2024 | 26B |

**Dataset:** Document reasoning questions requiring:
- Single-hop: Extract explicit information
- Multi-hop: Connect information from multiple locations
- Numerical: Calculations and numeric understanding
- Spatial: Layout and positional reasoning

**Metric:** ANLS (Average Normalized Levenshtein Similarity)

**Gap Analysis:**
- Single-hop (85-89%): Near-solved for top models
- Multi-hop (67-71%): 15-20% gap shows reasoning challenges
- Numerical (65-69%): Math understanding still limited
- Spatial (69-74%): Layout reasoning improving

## Cross-Benchmark Analysis

### Model Performance Patterns

**Best Overall: Qwen2.5-VL-72B and InternVL3-76B**
- OCRBench: 84% (rank 1-2)
- OmniDocBench: 81% (rank 1-2)
- DocReason: 73% (rank 4-5)
- Strengths: Text recognition, layout understanding
- Weaknesses: Complex reasoning (multi-hop, numerical)

**Best Proprietary: GPT-4o and Claude 3.5**
- Strongest on DocReason (76-77%)
- Competitive on OCRBench (82-83%)
- Lag on olmOCR-Bench (70-80%)
- Strengths: Reasoning, natural language understanding
- Weaknesses: Dense document parsing

**Best Efficiency: Qwen2-VL-7B and MiniCPM-o 2.6**
- OCRBench: ~78-80% at 7-8B params
- Rival models 4-10x larger
- Fast inference (20-40 tokens/sec on consumer GPU)
- Ideal for production deployment

**Document Specialists: olmOCR-2, Chandra-OCR, DeepSeek-OCR**
- olmOCR-Bench: 80-83% (SOTA)
- Trade generality for document excellence
- Optimized for PDFs, academic papers, books

### Benchmark Difficulty Ranking

1. **Easiest:** OCRBench Text Recognition (90-95%)
2. **Moderate:** OmniDocBench Layout Analysis (82-87%)
3. **Moderate:** olmOCR-Bench Unit Tests (75-83%)
4. **Challenging:** DocReason Single-Hop (85-89% but harder questions)
5. **Most Difficult:** DocReason Multi-Hop Reasoning (67-71%)

### Task-Specific Leaders

| Task | Best Model | Score | Notes |
|------|-----------|-------|-------|
| Text Recognition | Qwen2.5-VL-72B | 95.3% | Near-perfect on clean text |
| Scene Text OCR | Qwen2.5-VL-72B | 88.7% | Handles perspective, blur |
| Document Parsing | Chandra-OCR | 83.1% | Specialized for PDFs |
| Table Understanding | InternVL3-76B | 79.8% | Complex table structures |
| Math OCR | Qwen2.5-VL-72B | 68.3% | LaTeX formula recognition |
| Handwriting | InternVL3-76B | 68.5% | Script recognition |
| Multi-Hop Reasoning | GPT-4o | 71.2% | Cross-document connections |
| Numerical Reasoning | GPT-4o | 68.5% | Calculations and logic |

### Performance Trends (2023-2025)

**2023:**
- GPT-4V launches, shows VLMs can read text (70-75% on benchmarks)
- Traditional OCR pipelines still competitive

**2024:**
- Open models catch up: Qwen2-VL, InternVL2 reach 78-80%
- Specialized doc models (olmOCR, Marker) hit 75-80%
- Small models (7B) achieve 75%+, enabling edge deployment

**2025 (early):**
- Qwen2.5-VL and InternVL3 reach 83-84%, matching GPT-4o
- Document parsing (olmOCR-Bench) improves to 82-83%
- Multi-hop reasoning remains bottleneck (70-71%)

### Open Challenges

**Complex Reasoning:** Multi-hop DocReason (71%) lags single-hop (89%) by 18%, showing VLMs struggle to connect information across long documents.

**Mathematical Understanding:** Math OCR (68%) and numerical reasoning (68%) significantly below text recognition (95%), indicating symbolic reasoning limits.

**Handwriting:** Handwriting recognition (68%) trails printed text (87%) by 19%, especially challenging for cursive and historical scripts.

**Efficiency-Performance Trade-off:** 7B models (80%) lag 72B models (84%) by 4%, but smaller gap than in general VLMs (10-15%).

**Generalization:** Models trained on English documents struggle with non-Latin scripts, domain shift (historical vs. modern), and unconventional layouts.

## Model Selection by Use Case

**Best for Production OCR API**
→ Qwen2-VL-7B or MiniCPM-o 2.6 (80% on OCRBench, fast, 7-8B params, deployable on single GPU)

**Best for Document Parsing (PDFs, Books)**
→ olmOCR-2-7B or Chandra-OCR (82-83% on olmOCR-Bench, handles tables/math/layouts)

**Best for Document QA Systems**
→ GPT-4o or Claude 3.5 (76-77% on DocReason, strongest reasoning, API access)

**Best for Research/Experimentation**
→ Qwen2.5-VL-72B or InternVL3-76B (84% on OCRBench, open weights, best overall)

**Best for Scene Text (Photos, Signs)**
→ Qwen2.5-VL-72B (89% on scene text, handles blur/perspective/distortion)

**Best for Mathematical Documents**
→ Qwen2.5-VL-72B or InternVL3-76B (68% on math OCR, LaTeX generation)

**Best for Multilingual Documents**
→ InternVL3-76B or Gemini 2.0 Pro (explicitly trained on multilingual data)

**Best for Cost-Efficiency**
→ Qwen2-VL-7B (80% performance at 1/10th the compute of 72B models)

## Future Directions

**Scaling Laws:** Continued scaling to 100B+ params may push OCRBench to 85-87%, but returns diminishing.

**Specialized Pre-training:** Document-specific pre-training (like olmOCR-2) shows 5-10% gains, future models may follow.

**Multimodal Reasoning:** Bridging 18% gap between single-hop and multi-hop reasoning requires architectural innovations, not just scaling.

**Efficiency Research:** Quantization and distillation enabling 4-bit 7B models at 75%+ performance would democratize VLM OCR.

**Domain Adaptation:** Fine-tuning on specific domains (medical, legal, historical) could push specialized performance to 90%+.

## See Also

- [OCRBench Benchmark](../vlm-benchmarks/ocrbench.md) — OCR capability evaluation
- [olmOCR-Bench Benchmark](../vlm-benchmarks/olmocr-bench.md) — Document parsing quality
- [OmniDocBench Benchmark](../vlm-benchmarks/omnidocbench.md) — Diverse PDF evaluation
- [DocReason Benchmark](../vlm-benchmarks/docreason.md) — Document reasoning tasks
- [VLM General Purpose Models](../../models/vlm-based/general-purpose/overview.md) — VLM architectures
- [VLM OCR-Specialized Models](../../models/vlm-based/ocr-specialized/overview.md) — Document-focused VLMs
- [Document OCR Leaderboard](document-ocr.md) — Traditional document models
- [Scene Text Leaderboard](scene-text.md) — Scene text detection rankings
