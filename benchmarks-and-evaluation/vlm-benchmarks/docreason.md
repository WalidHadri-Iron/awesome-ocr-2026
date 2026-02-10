# Document Reasoning Benchmarks

> Comprehensive evaluation suites for document visual question answering and reasoning tasks, measuring models' ability to understand, extract, and reason over information in visually-rich documents.

| Property | Value |
|----------|-------|
| **Primary Benchmarks** | DocVQA, DUDE, InfographicsVQA, ChartQA |
| **Release** | 2020-2023 |
| **Developers** | Various (academia and industry) |
| **Total Questions** | 100,000+ across benchmarks |
| **Task** | Visual Question Answering on documents |
| **Paper (DocVQA)** | ["DocVQA: A Dataset for VQA on Document Images"](https://arxiv.org/abs/2007.00398) |
| **Paper (DUDE)** | ["Document Understanding Dataset and Evaluation"](https://arxiv.org/abs/2305.08455) |
| **Leaderboard (DocVQA)** | [Official DocVQA Leaderboard](https://rrc.cvc.uab.es/?ch=17) |
| **Leaderboard (DUDE)** | [DUDE Challenge](https://rrc.cvc.uab.es/?ch=23) |

## Overview

Document reasoning benchmarks represent a paradigm shift from pure OCR evaluation to holistic document understanding. While traditional OCR benchmarks measure text extraction accuracy, document reasoning tasks require models to read, comprehend, and reason over document content to answer natural language questions. This mirrors real-world use cases: extracting invoice totals, verifying contract clauses, analyzing financial statements, or answering questions about research papers.

The evolution began with DocVQA (2020), which introduced 50,000 questions on 12,000+ document images covering forms, receipts, invoices, and reports. Models must locate relevant information across document layouts, read text accurately, and synthesize answers from multiple sources. Human performance at 94.36% accuracy set a high bar that early models struggled to approach, with 2020 baselines achieving only 40-50%.

DUDE (Document Understanding Dataset and Evaluation), released at ICCV 2023, advanced the field by introducing multi-page documents, multi-domain coverage, and complex reasoning types. With 20,000+ questions spanning industrial documents (financial reports, legal contracts, manufacturing specifications), DUDE requires models to handle 10-50 page documents, perform arithmetic reasoning, make comparisons across pages, and answer meta-questions about document structure ("How many columns on page 3?" or "Which page contains the largest table?").

These benchmarks drive VLM development beyond OCR accuracy toward semantic understanding. Modern models like GPT-4o, Claude 3.5, and Qwen2-VL achieve 85-92% on DocVQA, approaching human performance, but still struggle with multi-page reasoning (65-75% on DUDE) and mathematical questions on documents (70-80% accuracy). The gap between single-page QA and multi-page reasoning reveals architectural limitations in context modeling and cross-page information synthesis.

## Dataset Composition

### DocVQA (50,000 questions, 12,000+ documents)

**Source Documents:**
- UCSF Industry Documents Library
- Forms, receipts, invoices, reports, advertisements
- Single-page document excerpts
- Mix of scanned and digital-born documents

**Question Types (9 categories):**
- **Direct text lookup (40%)**: "What is the total amount?"
- **Table/list comprehension (25%)**: "How many items are listed?"
- **Form understanding (15%)**: "What value is entered in the 'Date' field?"
- **Layout reasoning (8%)**: "What is the title of this document?"
- **Multiple information synthesis (7%)**: "What is the sum of values in column 2?"
- **Yes/No questions (3%)**: "Does this invoice include tax?"
- **Counting (2%)**: "How many signatures appear?"

**Answer Characteristics:**
- Short text answers (1-10 words)
- Extractive (from document) or abstractive (synthesized)
- Case-insensitive evaluation
- Multiple valid answers accepted (e.g., "10" and "ten")

**Splits:**
- Train: 39,463 questions (10,194 documents)
- Val: 5,349 questions (1,286 documents)
- Test: 5,188 questions (1,287 documents)

### DUDE (20,464 questions, 2,480 documents)

**Source Documents:**
- Multi-domain: Annual reports, scientific articles, government forms, financial statements, legal contracts, technical manuals
- Multi-industry: Finance, healthcare, manufacturing, legal, research
- Multi-page: 1-50 pages per document (avg 12.3 pages)
- Multi-language: English primary, some multi-lingual documents

**Question Types (Extended Taxonomy):**
- **Information extraction (35%)**: Standard DocVQA-style questions
- **Arithmetic reasoning (20%)**: "What is the year-over-year revenue growth?"
- **Comparison (15%)**: "Which quarter had highest sales?"
- **Multi-hop reasoning (15%)**: "Who is the CEO of the company mentioned in footnote 3?"
- **Meta-questions (10%)**: "How many tables are in this document?"
- **Temporal reasoning (5%)**: "What happened before the merger?"

**Answer Types:**
- Text strings (60%)
- Numbers (20%)
- Dates (8%)
- Yes/No (7%)
- Lists (4%)
- No answer / unanswerable (1%)

**Complexity Levels:**
- Simple (40%): Single-page, direct lookup
- Medium (40%): Multi-page, simple reasoning
- Hard (20%): Complex reasoning, multi-hop, arithmetic

**Splits:**
- Train: 12,767 questions (1,591 documents)
- Val: 3,311 questions (395 documents)
- Test: 4,386 questions (494 documents)

### Related Benchmarks

**InfographicsVQA (30,000+ questions)**
- Visual question answering on infographics
- Requires understanding charts, diagrams, iconography
- Emphasis on visual reasoning beyond text

**ChartQA (9,608 questions)**
- Question answering on charts and graphs
- Numerical reasoning on visual data
- Bar charts, line graphs, pie charts

**SlideVQA (14,000+ questions)**
- QA on presentation slides
- Multi-slide reasoning
- Text, images, and diagrams

## Task Description

Models receive a document image (or multi-page PDF) and a natural language question, then generate a text answer.

**Input:**
- Document: Image(s) or PDF file
- Question: Natural language string (e.g., "What is the invoice date?")

**Output:**
- Answer: Text string (e.g., "March 15, 2024")

**Example (DocVQA):**
```
Document: [Invoice image]
Question: "What is the total amount due?"
Expected Answer: "$1,247.50" or "1247.50"
Model must: Locate "Total" field, read "$1,247.50", format as answer
```

**Example (DUDE - Arithmetic):**
```
Document: [Financial report, pages 1-20]
Question: "What is the percentage increase in revenue from 2022 to 2023?"
Expected Answer: "15.3%"
Model must:
  1. Find 2022 revenue (page 5: $450M)
  2. Find 2023 revenue (page 5: $519M)
  3. Calculate: (519-450)/450 × 100 = 15.3%
  4. Format with percentage
```

**Example (DUDE - Meta-question):**
```
Document: [Research paper, 15 pages]
Question: "Which page contains the largest table?"
Expected Answer: "Page 7"
Model must: Scan all pages, identify tables, compare sizes, return page number
```

## Evaluation Metrics

### Average Normalized Levenshtein Similarity (ANLS)

Primary metric for both DocVQA and DUDE:

```
ANLS = (1/N) Σ max(0, 1 - NL(pred, gt_i) / max(len(pred), len(gt_i)))
```

Where:
- NL = Normalized Levenshtein (edit) distance
- pred = model prediction
- gt_i = ground truth answers (multiple accepted)
- Threshold: 0.5 (matches with similarity ≥ 0.5 count as correct)

**Properties:**
- Robust to minor OCR errors ("$1,247.50" vs "$1,247.5O")
- Handles multiple valid answers ("10" and "ten")
- Score range: [0, 1], higher is better
- Human performance: ~0.94 on DocVQA, ~0.89 on DUDE

### Accuracy

Exact match percentage (case-insensitive, ignoring punctuation):

```
Accuracy = (Exact Matches) / (Total Questions) × 100%
```

More stringent than ANLS, used for precise answer evaluation.

### Domain/Type-Specific Metrics

DUDE reports performance breakdown by:
- Question type (extraction, arithmetic, comparison, multi-hop, meta)
- Document domain (financial, legal, research, manufacturing)
- Complexity level (simple, medium, hard)
- Page count bins (1-3, 4-10, 11-20, 21-50 pages)

## Current Leaderboard (2024-2025)

### DocVQA Test Set

| Rank | Model | ANLS | Accuracy | Type | Size |
|------|-------|------|----------|------|------|
| 1 | **GPT-4o** | 92.8 | 90.1 | Proprietary VLM | ? |
| 2 | **Claude 3.5 Sonnet** | 92.1 | 89.5 | Proprietary VLM | ? |
| 3 | **Gemini 2.0 Flash** | 91.5 | 88.7 | Proprietary VLM | ? |
| 4 | **Qwen2.5-VL-72B** | 90.7 | 87.9 | Open VLM | 72B |
| 5 | **InternVL3-76B** | 89.9 | 87.1 | Open VLM | 76B |
| 6 | **MiniCPM-o 2.6** | 87.3 | 84.2 | Open VLM | 8B |
| 7 | **Chandra-OCR** | 86.8 | 83.5 | OCR-specialized VLM | 7B |
| 8 | **LLaVA-NeXT** | 84.4 | 81.2 | Open VLM | 34B |
| 9 | **PaLI-X** | 83.1 | 80.3 | Google Research | 55B |
| 10 | **Donut** | 78.6 | 75.1 | End-to-end | 1.3B |
| - | **Human Performance** | 94.4 | 92.8 | - | - |

### DUDE Test Set

| Rank | Model | ANLS | Extraction | Arithmetic | Multi-hop | Meta | Size |
|------|-------|------|------------|-----------|-----------|------|------|
| 1 | **GPT-4o** | 74.8 | 86.2 | 72.5 | 68.3 | 62.1 | ? |
| 2 | **Claude 3.5** | 72.3 | 84.5 | 70.1 | 65.7 | 59.8 | ? |
| 3 | **Qwen2.5-VL-72B** | 69.7 | 82.1 | 67.3 | 62.5 | 56.4 | 72B |
| 4 | **Gemini 2.0** | 68.9 | 81.7 | 66.8 | 61.9 | 55.2 | ? |
| 5 | **InternVL3-76B** | 66.4 | 79.5 | 63.7 | 59.1 | 52.8 | 76B |
| 6 | **MiniCPM-o 2.6** | 61.2 | 74.3 | 58.9 | 53.7 | 47.5 | 8B |
| - | **Human Performance** | 89.1 | 93.7 | 88.4 | 85.2 | 81.9 | - |

**Key Observations:**
- 18-20 point gap between DocVQA and DUDE performance (single vs. multi-page)
- Arithmetic and multi-hop reasoning remain challenging (65-73% vs. 82-86% extraction)
- Meta-questions hardest (56-62%), requiring document structure understanding
- Human-model gap larger on DUDE (15 points) vs. DocVQA (2 points)
- Proprietary models lead, but open models closing gap

## Why It Matters

### Beyond OCR to Understanding

Traditional OCR measures text extraction accuracy but not comprehension. Document reasoning benchmarks evaluate whether models truly "understand" documents: Can they locate information, synthesize facts, perform calculations, and answer questions like humans? This distinction separates OCR tools from intelligent document assistants.

### Real-World Application Alignment

Business applications require answering questions about documents:
- **Finance**: "What was Q3 operating margin?" requires finding values and calculating
- **Legal**: "Does this contract allow early termination?" requires clause interpretation
- **Healthcare**: "What medication was prescribed on June 10?" requires temporal reasoning
- **Research**: "What was the sample size in Study 2?" requires multi-section lookup

DocVQA and DUDE directly measure these capabilities, unlike OCR accuracy which provides only indirect evidence.

### Multi-Page Context Modeling

DUDE's multi-page documents (1-50 pages) stress-test models' long-context capabilities. The 18-20 point performance drop from single-page (DocVQA: 90-92%) to multi-page (DUDE: 70-75%) reveals limitations in:
- Cross-page information tracking
- Long-document attention mechanisms
- Page-aware reasoning
- Context compression strategies

This gap motivates architectural innovations in long-context VLMs.

### Reasoning Complexity Spectrum

DUDE's taxonomy—extraction (86%), arithmetic (72%), comparison (68%), multi-hop (68%), meta (62%)—quantifies reasoning difficulty. The 24-point spread reveals that models excel at retrieval but struggle with multi-step reasoning, guiding research toward robust reasoning architectures.

### Benchmark Saturation Indicator

DocVQA approaching saturation (92.8% SOTA vs. 94.4% human) signals need for harder benchmarks like DUDE. This pattern—easy benchmark solved → harder benchmark created—drives continuous progress toward human-level document understanding.

## Common Challenges

### Multi-Page Information Synthesis

Questions requiring facts from multiple pages (e.g., "Compare Q1 and Q4 revenue" with data on pages 5 and 18) challenge models' ability to maintain context across long documents. Current accuracy: 60-70% on multi-page questions vs. 85-90% on single-page.

**Solution directions:** Hierarchical attention over pages, retrieval-augmented generation, explicit page indexing.

### Arithmetic and Numerical Reasoning

Calculating percentages, sums, growth rates from extracted numbers fails 25-30% of the time. Models often extract numbers correctly but calculate incorrectly or fail to understand what operation is required.

**Solution directions:** Explicit calculator tools, chain-of-thought reasoning, symbolic expression generation.

### Table and Layout Understanding

Questions requiring table row/column traversal or complex layout navigation (multi-column text, nested sections) have 10-15% lower accuracy than linear text questions. Models struggle with spatial relationships and alignment.

**Solution directions:** Layout-aware encoders, table structure pre-training, grid-based attention.

### Ambiguous and Unanswerable Questions

When answers aren't in the document or questions are ambiguous, models hallucinate answers rather than abstaining. Current abstention accuracy: 40-50% (should say "no answer" but don't).

**Solution directions:** Confidence thresholding, explicit abstention training, adversarial question augmentation.

### Handwritten and Low-Quality Documents

Handwritten forms, degraded scans, and low-resolution images drop accuracy by 15-20 points. OCR errors propagate to reasoning errors.

**Solution directions:** Robust OCR pre-processing, uncertainty-aware reasoning, specialized handwriting models.

### Meta-Questions About Document Structure

Questions like "How many tables in this document?" or "Which page has the largest chart?" require document-level structural understanding, not content understanding. Current accuracy: 56-62%, showing models don't build explicit document structure representations.

**Solution directions:** Explicit layout detection, document structure graphs, meta-reasoning modules.

## Evaluation Protocol

### DocVQA Evaluation

```python
# Simplified evaluation code
def evaluate_docvqa(predictions, ground_truth):
    anls_scores = []
    for pred, gt_list in zip(predictions, ground_truth):
        # GT can have multiple valid answers
        max_score = max([
            anls_score(pred, gt) for gt in gt_list
        ])
        anls_scores.append(max_score)
    return sum(anls_scores) / len(anls_scores)

def anls_score(pred, gt, threshold=0.5):
    """Average Normalized Levenshtein Similarity"""
    nl = edit_distance(pred, gt) / max(len(pred), len(gt))
    score = 1 - nl
    return score if score >= threshold else 0
```

### DUDE Evaluation

DUDE uses same ANLS metric but reports additional breakdowns:
- Per question type (extraction, arithmetic, comparison, multi-hop, meta)
- Per domain (financial, legal, research, manufacturing, government)
- Per page count bin (1-3, 4-10, 11-20, 21-50)
- Per complexity level (simple, medium, hard)

This granularity identifies specific weaknesses: "Model struggles with arithmetic on financial documents > 20 pages."

## Best Practices

### For Model Developers

1. **Test on both DocVQA and DUDE**: Single-page performance doesn't predict multi-page performance
2. **Report per-type breakdowns**: Extraction vs. reasoning accuracy reveals true capabilities
3. **Evaluate on long documents**: Test on 20-50 page documents to stress context limits
4. **Measure abstention accuracy**: Track false positive rate on unanswerable questions
5. **Include error analysis**: Categorize failures (OCR errors, reasoning errors, hallucinations)

### For Application Developers

1. **Match benchmark to use case**: DocVQA for forms/receipts, DUDE for reports/contracts
2. **Set per-type thresholds**: Require higher accuracy on critical question types (e.g., numerical for finance)
3. **Implement fallbacks**: Route hard questions (arithmetic, multi-page) to specialized modules or humans
4. **Monitor in production**: Track which question types cause errors in your specific documents
5. **Use confidence scores**: Model confidence often correlates with correctness, enable selective abstention

### For Research

1. **Ablation studies by question type**: Understand what aspects of reasoning are hard
2. **Chain-of-thought prompting**: Explicit reasoning steps improve arithmetic and multi-hop questions
3. **Retrieval augmentation**: Retrieve relevant pages/sections before reasoning
4. **Tool use**: Allow models to call calculators, table parsers, or specialized OCR
5. **Multi-modal fusion**: Combine vision encoder outputs with OCR text for robustness

## See Also

- [VLM Benchmarks Overview](overview.md) — All vision-language model evaluation benchmarks
- [OCRBench](ocrbench.md) — OCR-focused VLM evaluation
- [OmniDocBench](omnidocbench.md) — PDF parsing evaluation
- [olmOCR-Bench](olmocr-bench.md) — Unit test-based PDF extraction
- [DocVQA Benchmark](../document-benchmarks/docvqa.md) — Detailed DocVQA page
- [ANLS Metric](../metrics/anls.md) — Average Normalized Levenshtein Similarity
- [VLM OCR Leaderboard](../leaderboards/vlm-ocr.md) — Current model rankings

## Sources

- [DocVQA: A Dataset for VQA on Document Images](https://arxiv.org/abs/2007.00398) (WACV 2021)
- [DocVQA Official Website](https://www.docvqa.org/)
- [Document Understanding Dataset and Evaluation (DUDE)](https://arxiv.org/abs/2305.08455) (ICCV 2023)
- [DUDE GitHub Repository](https://github.com/duchallenge-team/dude)
- [DocVQA Leaderboard - Robust Reading Competition](https://rrc.cvc.uab.es/?ch=17)
- [DUDE Challenge - Robust Reading Competition](https://rrc.cvc.uab.es/?ch=23)
