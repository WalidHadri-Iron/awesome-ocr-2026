# olmOCR-Bench

> Comprehensive PDF content extraction benchmark evaluating text presence, reading order, table accuracy, and mathematical formula parsing through 7,010 unit tests across 1,402 documents.

| Property | Value |
|----------|-------|
| **Full Name** | olmOCR-Bench: Unit Test-Based PDF Extraction Evaluation |
| **Release** | 2024 (September) |
| **Developer** | Allen Institute for AI (Ai2) |
| **Size** | 7,010 unit tests, 1,402 PDF documents |
| **Task** | PDF-to-text linearization evaluation |
| **Paper** | ["olmOCR: Unlocking Trillions of Tokens in PDFs with Vision Language Models"](https://olmocr.allenai.org/papers/olmocr.pdf) |
| **GitHub** | [allenai/olmocr](https://github.com/allenai/olmocr) |
| **Hugging Face** | [allenai/olmOCR-bench](https://huggingface.co/datasets/allenai/olmOCR-bench) |
| **Leaderboard** | [Official olmOCR-Bench Rankings](https://github.com/allenai/olmocr/tree/main/olmocr/bench) |

## Overview

olmOCR-Bench addresses a critical challenge in AI training: extracting clean, structured text from the trillion-plus tokens locked in PDF documents. PDFs contain invaluable knowledge—academic papers, books, legal documents, technical manuals—but their visual formatting makes automated extraction notoriously difficult. Traditional OCR tools struggle with complex layouts, tables, mathematical formulas, and reading order, producing garbled text unsuitable for training large language models.

Released by the Allen Institute for AI in September 2024 alongside their olmOCR toolkit, this benchmark revolutionized PDF evaluation by introducing **unit tests as the evaluation paradigm**. Instead of computing aggregate metrics like CER or WER, olmOCR-Bench treats evaluation as executable tests: "Does this table preserve column structure?" "Is formula LaTeX correct?" "Does text follow natural reading order?" Each test is a binary pass/fail check that precisely identifies what extraction systems get right and wrong.

The benchmark's design philosophy mirrors software engineering: if you can check correctness programmatically, you can use that same check to supervise training. olmOCR 2 leverages this insight, using benchmark tests as reward signals for reinforcement learning, achieving 82.4 points—a +14.2 improvement over the initial release and matching proprietary systems like GPT-4o and Claude 3.5.

olmOCR-Bench quickly became the standard for evaluating PDF extraction quality, with major VLM developers (ByteDance Ocean-OCR, Nanonets, Chandra-OCR) reporting scores. Its focus on diverse document sources (arXiv, Internet Archive, Library of Congress) and granular capability testing makes it uniquely suited for assessing production-grade PDF processing systems.

## Dataset Composition

olmOCR-Bench sources documents from four repositories to ensure diversity:

**arXiv Papers (35%)**
- Scientific papers with complex layouts
- Mathematical equations, algorithms, theorems
- Multi-column text, figure captions, citations
- Emphasis on formula accuracy (LaTeX rendering)

**Internet Archive (25%)**
- Historical scanned documents
- Books, magazines, government reports
- OCR challenges: noise, skew, variable quality
- Reading order complexity (sidebars, headers)

**Library of Congress (20%)**
- Legal documents, congressional records
- Multi-page tables, legislative text
- Emphasis on table structure preservation

**Internal Crawls (20%)**
- Technical manuals, corporate reports
- Financial statements with complex tables
- Mixed content: text + charts + tables

**Total:** 1,402 distinct PDF documents spanning academic, legal, historical, and technical domains.

## Task Description

Models must convert PDF pages to clean markdown text that preserves:

1. **Text content** - All words correctly recognized
2. **Reading order** - Natural left-to-right, top-to-bottom flow
3. **Table structure** - Columns, rows, and cell relationships maintained
4. **Mathematical formulas** - LaTeX notation for equations
5. **Layout semantics** - Headings, lists, captions identified

**Input:** PDF page (as image or native PDF)
**Output:** Markdown-formatted text with inline LaTeX for math
**Format:** Plain text with markdown syntax (`#`, `**`, `|table|`, `$formula$`)

## Evaluation Methodology

### Unit Test Framework

olmOCR-Bench introduces **evaluation as unit tests**—each test asserts a specific property:

```python
# Example unit test structure
def test_table_column_count(extracted_text, ground_truth):
    """Verify table has correct number of columns"""
    extracted_cols = count_table_columns(extracted_text)
    expected_cols = count_table_columns(ground_truth)
    return extracted_cols == expected_cols  # Pass/Fail

def test_formula_matches(extracted_text, ground_truth_latex):
    """Verify mathematical formula matches ground truth"""
    extracted_latex = extract_latex(extracted_text)
    return normalized_match(extracted_latex, ground_truth_latex)
```

### Five Core Competencies (7,010 Tests)

**1. Text Presence (721 tests)**
- **What it checks:** Specific words/phrases exist in output
- **Example:** "Does the output contain 'Introduction' heading?"
- **Purpose:** Catch missing text, dropped sections
- **Pass rate:** 92-98% (modern VLMs)

**2. Text Absence (823 tests)**
- **What it checks:** Hallucinated text doesn't appear
- **Example:** "Output must NOT contain random artifacts"
- **Purpose:** Detect OCR hallucinations, garbage characters
- **Pass rate:** 88-94%

**3. Natural Reading Order (1,061 tests)**
- **What it checks:** Text sequence follows logical flow
- **Example:** "Sentence A appears before sentence B"
- **Purpose:** Ensure multi-column, sidebar, header order
- **Challenge:** Complex layouts (sidebars, footnotes)
- **Pass rate:** 78-85%

**4. Table Accuracy (1,020 tests)**
- **What it checks:** Table structure, column/row counts, cell values
- **Example:** "Table has 5 columns and 10 rows, cell[2,3] = '42.5'"
- **Purpose:** Preserve tabular data integrity
- **Challenge:** Merged cells, complex headers, nested tables
- **Pass rate:** 65-75% (hardest competency)

**5. Math Formula Accuracy (3,385 tests)**
- **What it checks:** LaTeX formula correctness
- **Example:** Ground truth: `$E = mc^2$`, Output must match
- **Purpose:** Scientific document fidelity
- **Challenge:** Complex multi-line equations, special symbols
- **Pass rate:** 70-82%

### Scoring

**Overall Score:** Percentage of passed tests across all competencies
```
Score = (Passed Tests / 7010) × 100
```

**Per-Competency Scores:** Track strengths and weaknesses
```
Table Score = (Table Tests Passed / 1020) × 100
Math Score = (Math Tests Passed / 3385) × 100
```

## Leaderboard (2025)

| Rank | Model | Overall Score | Text Pres. | Text Abs. | Reading Order | Tables | Math |
|------|-------|---------------|------------|-----------|---------------|--------|------|
| 1 | **Chandra-OCR** | 83.1 | 98 | 94 | 85 | 76 | 81 |
| 2 | **olmOCR 2** | 82.4 | 97 | 93 | 84 | 75 | 82 |
| 3 | **DeepSeek-VL2** | ~80 | 96 | 91 | 82 | 72 | 78 |
| 4 | **dots.ocr** | ~78 | 95 | 90 | 80 | 68 | 76 |
| 5 | **GPT-4o** | ~77 | 96 | 92 | 79 | 65 | 75 |
| 6 | **Marker** | 76.1 | 94 | 89 | 78 | 64 | 74 |
| 7 | **MinerU** | 75.8 | 93 | 88 | 77 | 63 | 73 |
| 8 | **GPT-4V** | ~73 | 92 | 87 | 75 | 60 | 70 |
| 9 | **Qwen2.5-VL** | ~71 | 91 | 85 | 74 | 58 | 69 |
| 10 | **Claude 3.5** | ~70 | 90 | 84 | 73 | 57 | 68 |

**Key Observations:**
- **Tables remain hardest:** Even top models achieve only 75-76% on table tests
- **Text presence/absence mostly solved:** 95%+ accuracy for modern VLMs
- **Math formulas improving rapidly:** 82% for olmOCR 2, up from 68% six months prior
- **Reading order critical:** Separates good (85%) from mediocre (73%) systems
- **Open-source competitive:** Chandra-OCR and olmOCR 2 match/exceed proprietary models

## Why olmOCR-Bench Matters

### 1. Trillion-Token Datasets

PDFs contain 1-2 trillion tokens of high-quality text critical for LLM training. olmOCR-Bench ensures extraction quality meets training data standards, preventing models from learning corrupted text representations.

### 2. Production-Grade Evaluation

Unit tests catch specific failure modes (table column swap, formula transcription error) that aggregate metrics (CER, BLEU) miss. This granularity is essential for production systems where downstream applications depend on extracted data accuracy.

### 3. Training Signal Integration

olmOCR-Bench tests double as reward functions for reinforcement learning. olmOCR 2 uses test outcomes to guide model improvements, closing the loop between evaluation and training.

### 4. Diverse Document Coverage

By sampling from arXiv, Internet Archive, and Library of Congress, the benchmark covers academic, legal, historical, and technical domains, avoiding dataset bias toward specific PDF types.

## Evaluation Protocol

**Running olmOCR-Bench:**

```bash
# Install olmocr toolkit
pip install olmocr

# Download benchmark
git clone https://github.com/allenai/olmocr.git
cd olmocr/olmocr/bench

# Evaluate your model
python run_benchmark.py \
    --model_output predictions.jsonl \
    --benchmark olmocr_bench.jsonl \
    --output_dir results/

# View results
cat results/scores.json
```

**Output format:**
```json
{
  "overall_score": 82.4,
  "text_presence": 97.2,
  "text_absence": 93.1,
  "reading_order": 84.3,
  "tables": 75.4,
  "math": 82.0,
  "failed_tests": [
    {"test_id": "table_123", "reason": "Column count mismatch"},
    {"test_id": "formula_456", "reason": "Subscript error"}
  ]
}
```

## Common Challenges

**Tables with Merged Cells**
Models struggle when table cells span multiple rows or columns, often duplicating content or misaligning data. Solution: Teach models to recognize `colspan` and `rowspan` patterns.

**Multi-Column Layouts**
Newspapers, academic papers, and magazines use multi-column text. Models often read straight across columns (A1, B1, A2, B2) instead of completing each column (A1, A2, B1, B2). Solution: Layout analysis before linearization.

**Mathematical Formulas**
Complex equations with nested fractions, matrices, and integrals are hard to render as LaTeX. Models confuse similar symbols (×/x, Σ/∑, α/a). Solution: Fine-tuning on arXiv paper formulas.

**Reading Order Edge Cases**
Sidebars, footnotes, figure captions, and headers disrupt linear reading flow. Models must infer semantic structure to order text correctly. Solution: Document structure understanding.

**Hallucinated Text**
Models sometimes generate text not present in the PDF (headers repeated, page numbers inserted mid-sentence). Text absence tests catch these hallucinations. Solution: Constrain generation to visible regions.

## Best Practices

**For Model Developers:**
- Use olmOCR-Bench tests as training rewards (reinforcement learning)
- Focus on weakest competency (usually tables or reading order)
- Analyze failed tests to identify systematic errors
- Fine-tune on diverse PDF types (not just arXiv)

**For Production Users:**
- Run benchmark on your target domain (if legal docs, add legal PDFs)
- Set minimum score thresholds per competency (e.g., 90% math for scientific papers)
- Monitor failure modes (table errors vs. reading order) to choose appropriate model
- Combine models: fast model for simple pages, powerful model for complex layouts

## See Also

- [VLM Benchmarks Overview](overview.md) — All VLM OCR evaluation benchmarks
- [OCRBench](ocrbench.md) — Comprehensive LMM OCR evaluation
- [OmniDocBench](omnidocbench.md) — Multi-task document understanding
- [DocReason](docreason.md) — Document reasoning and QA
- [Document OCR Leaderboard](../leaderboards/document-ocr.md) — Model rankings
- [olmOCR Model Page](../../models/vlm-based/ocr-specialized/olmocr.md) — olmOCR model details

## Sources

- [olmOCR: Unlocking Trillions of Tokens in PDFs with Vision Language Models](https://olmocr.allenai.org/papers/olmocr.pdf)
- [olmOCR 2: Unit Test Rewards for Document OCR](https://allenai.org/blog/olmocr-2)
- [olmocr GitHub Repository](https://github.com/allenai/olmocr)
- [olmOCR-Bench Dataset on Hugging Face](https://huggingface.co/datasets/allenai/olmOCR-bench)
- [OlmOCR-Bench Review: Insights and Pitfalls](https://www.llamaindex.ai/blog/olmocr-bench-review-insights-and-pitfalls-on-an-ocr-benchmark)
