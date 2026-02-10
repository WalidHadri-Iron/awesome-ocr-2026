# OmniDocBench

> Comprehensive benchmark for diverse PDF document parsing with 1,355 pages across 9 document types, featuring fine-grained evaluation with 19 layout categories and 15 attribute labels.

| Property | Value |
|----------|-------|
| **Full Name** | OmniDocBench: Benchmarking Diverse PDF Document Parsing with Comprehensive Annotations |
| **Release** | December 2024 (CVPR 2025) |
| **Developer** | OpenDataLab, Shanghai AI Laboratory |
| **Size** | 1,355 PDF pages, 20,000+ block-level elements, 80,000+ span-level elements |
| **Tasks** | Text recognition, formula parsing, table extraction, layout analysis |
| **Languages** | English, Chinese, mixed multi-lingual |
| **Paper** | ["OmniDocBench: Benchmarking Diverse PDF Document Parsing with Comprehensive Annotations"](https://arxiv.org/abs/2412.07626) |
| **GitHub** | [opendatalab/OmniDocBench](https://github.com/opendatalab/OmniDocBench) |
| **Hugging Face** | [opendatalab/OmniDocBench](https://huggingface.co/datasets/opendatalab/OmniDocBench) |
| **Leaderboard** | [Official Benchmark Results](https://github.com/opendatalab/OmniDocBench) |

## Overview

OmniDocBench represents a paradigm shift in document parsing evaluation, moving beyond single-document-type benchmarks to comprehensive, diversity-focused assessment. Released in December 2024 and accepted to CVPR 2025, it addresses a critical gap: existing benchmarks like DocVQA focus on forms and receipts, olmOCR-Bench emphasizes academic papers, but real-world document parsing systems must handle everything from handwritten notes to densely typeset newspapers to financial reports.

The benchmark arose from observations that models achieving high scores on standard benchmarks often fail catastrophically on document types outside their training distribution. A system scoring 85% on arXiv papers might achieve only 40% on handwritten notes or newspapers with complex multi-column layouts. OmniDocBench's 9 document types—academic papers, textbooks, books, exams, notes, newspapers, magazines, research reports, and financial reports—span the full spectrum of real-world document complexity.

Unlike previous benchmarks that report single aggregate scores, OmniDocBench provides multi-level evaluation: end-to-end document reconstruction, task-specific assessment (text vs. formulas vs. tables), and attribute-based analysis (dense text vs. sparse, simple layouts vs. complex, printed vs. handwritten). This granularity reveals that pipeline methods like MinerU excel at academic papers (76.5% text accuracy) but struggle with handwritten content (58% accuracy), while vision-language models like GPT-4o show more uniform performance across document types.

The benchmark's impact has been immediate: MinerU 2.5, trained specifically to address OmniDocBench weaknesses, improved overall scores by 8.2 points through better handling of complex layouts and formula recognition. The benchmark has quickly become the standard for evaluating production-grade PDF parsing systems, with major commercial tools (Mathpix, Adobe PDF Extract) and open-source models (Qwen2-VL, InternVL) reporting results.

## Dataset Composition

### Document Type Distribution (1,355 pages)

**Academic Papers (180 pages, 13%)**
- Source: arXiv, conference proceedings
- Characteristics: Multi-column layouts, mathematical formulas, tables, figures with captions
- Challenge: Formula complexity, citation formatting, figure-text separation
- Evaluation focus: Formula accuracy (LaTeX), table structure, reading order

**Textbooks (160 pages, 12%)**
- Source: Educational publishers, open courseware
- Characteristics: Structured chapters, equations, diagrams, sidebars, callout boxes
- Challenge: Complex layouts with mixed content, equation numbering, cross-references
- Evaluation focus: Layout preservation, formula recognition, caption association

**Books (155 pages, 11%)**
- Source: E-books, digital libraries
- Characteristics: Continuous prose, chapter headings, footnotes, page numbers
- Challenge: Reading order with footnotes, hyphenation, special typography
- Evaluation focus: Text continuity, footnote handling, typography preservation

**Exams and Worksheets (145 pages, 11%)**
- Source: Educational materials, standardized tests
- Characteristics: Questions, answer spaces, diagrams, multiple-choice formats
- Challenge: Question-answer association, diagram interpretation, specialized symbols
- Evaluation focus: Structure preservation, formula recognition, layout fidelity

**Handwritten Notes (140 pages, 10%)**
- Source: Lecture notes, meeting minutes, personal notes
- Characteristics: Variable handwriting styles, mixed print/cursive, annotations, sketches
- Challenge: Handwriting recognition, layout irregularity, mixed content
- Evaluation focus: Text recognition accuracy, layout understanding, annotation handling

**Newspapers (150 pages, 11%)**
- Source: Digital archives, news websites
- Characteristics: Dense multi-column layouts, headlines, images with captions, advertisements
- Challenge: Column ordering, headline-body association, ad separation
- Evaluation focus: Reading order, column detection, content segmentation

**Magazines (140 pages, 10%)**
- Source: Digital magazines, periodicals
- Characteristics: Artistic layouts, sidebars, pull quotes, varied fonts, images
- Challenge: Non-standard layouts, decorative text, content prioritization
- Evaluation focus: Layout analysis, text extraction completeness, quote handling

**Research Reports (145 pages, 11%)**
- Source: Corporate reports, white papers, government documents
- Characteristics: Executive summaries, tables of contents, multi-level headings, data tables
- Challenge: Hierarchical structure, large tables, mixed content types
- Evaluation focus: Structure preservation, table accuracy, hierarchy detection

**Financial Reports (140 pages, 10%)**
- Source: Annual reports, earnings statements, prospectuses
- Characteristics: Complex financial tables, footnotes, legal disclaimers, charts
- Challenge: Multi-page tables, numerical precision, table relationships
- Evaluation focus: Table accuracy, numerical fidelity, cross-table references

### Annotation Granularity

**Block-Level Elements (20,000+ annotations)**
- Text paragraphs
- Titles and headings (5 levels)
- Tables (including multi-page)
- Figures and images
- Formulas (display equations)
- Headers and footers
- Footnotes and endnotes
- Captions (figure, table, equation)
- Lists (ordered, unordered, nested)

**Span-Level Elements (80,000+ annotations)**
- Text lines (reading order)
- Inline formulas
- Superscripts and subscripts
- Bold, italic, underline
- Hyperlinks
- Special symbols
- Font size changes

### Attribute Labels (15 categories)

**Layout Complexity:**
- Simple (single column, clean)
- Moderate (2-3 columns, standard)
- Complex (multi-column, mixed content)
- Irregular (non-standard layouts)

**Text Density:**
- Sparse (< 30% coverage)
- Medium (30-70% coverage)
- Dense (> 70% coverage)

**Content Type:**
- Printed text only
- Mixed text and formulas
- Mixed text and tables
- Mixed text, formulas, and tables
- Handwritten content

**Quality Attributes:**
- High resolution (> 300 DPI)
- Medium resolution (150-300 DPI)
- Low resolution (< 150 DPI)
- Scan artifacts present
- Digital-born (native PDF)

## Task Description

Models must convert PDF pages into structured markdown representation preserving:

1. **Text Content**: All visible text accurately transcribed
2. **Layout Structure**: Headings, paragraphs, lists, indentation
3. **Mathematical Formulas**: LaTeX notation for inline and display equations
4. **Tables**: Markdown table format with proper alignment
5. **Reading Order**: Natural flow respecting columns and sections
6. **Metadata**: Captions, footnotes, headers, page numbers

**Input:** PDF page (as image or native PDF file)
**Output:** Structured markdown with LaTeX formulas
**Format:**
```markdown
# Heading 1
## Heading 2

Paragraph with inline formula $E = mc^2$ and text.

Display formula:
$$
\int_{-\infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}
$$

| Header 1 | Header 2 | Header 3 |
|----------|----------|----------|
| Cell 1   | Cell 2   | Cell 3   |

**Figure 1:** Caption text here.
```

## Evaluation Methodology

### Multi-Level Evaluation Framework

**Level 1: End-to-End Document Reconstruction**
- Overall similarity between predicted and ground truth markdown
- Edit distance normalized by document length
- F1 score for element detection (paragraphs, tables, formulas identified)
- **Metric:** Normalized Edit Distance (NED), lower is better

**Level 2: Task-Specific Assessment**
Three specialized sub-tasks evaluated independently:

**Text Recognition (Text-NED)**
- Character-level accuracy on plain text
- Excludes formulas and tables
- Measures: Edit distance on text-only content
- Weight: 40% of overall score

**Formula Parsing (CDM - Content and Display Matching)**
- LaTeX formula correctness
- Both inline ($...$) and display ($$...$$) equations
- Exact match for simple formulas, structural similarity for complex
- Weight: 30% of overall score

**Table Extraction (TEDS - Tree Edit Distance-based Similarity)**
- Table structure accuracy (rows, columns, cells)
- Cell content correctness
- Merged cell handling
- Weight: 30% of overall score

**Level 3: Attribute-Based Analysis**
Performance broken down by:
- Document type (9 categories)
- Layout complexity (4 levels)
- Text density (3 levels)
- Content type (5 categories)
- Image quality (5 attributes)

This allows identifying specific model weaknesses: "Fails on handwritten notes" or "Struggles with complex multi-column layouts."

### Scoring Formula

```
Overall Score = 0.4 × Text-NED + 0.3 × Formula-CDM + 0.3 × Table-TEDS
```

All metrics normalized to [0, 100] range, higher is better.

**Penalties:**
- Missing blocks: -5 points per omitted paragraph/table/formula
- Incorrect reading order: -2 points per sequence error
- Hallucinated content: -3 points per spurious text insertion

## Current Leaderboard (2024-2025)

| Rank | Model/System | Overall | Text | Formula | Table | Type | Size |
|------|-------------|---------|------|---------|-------|------|------|
| 1 | **MinerU 2.5** | 77.8 | 79.5 | 78.2 | 75.7 | Pipeline | - |
| 2 | **Mathpix** | 76.9 | 78.1 | 80.3 | 72.4 | Commercial | - |
| 3 | **MinerU 2.0** | 75.5 | 76.6 | 76.9 | 73.2 | Pipeline | - |
| 4 | **GPT-4o** | 75.0 | 79.7 | 67.1 | 76.1 | VLM | ? |
| 5 | **Chandra-OCR** | 73.8 | 77.2 | 71.8 | 72.5 | VLM | 7B |
| 6 | **Marker 1.8** | 71.3 | 76.7 | 57.9 | 71.2 | Pipeline | - |
| 7 | **Qwen2.5-VL-72B** | 70.5 | 75.8 | 63.4 | 71.2 | VLM | 72B |
| 8 | **InternVL3-76B** | 69.2 | 74.3 | 61.5 | 70.8 | VLM | 76B |
| 9 | **Claude 3.5 Sonnet** | 68.7 | 73.9 | 60.2 | 71.0 | VLM | ? |
| 10 | **Adobe PDF Extract** | 67.4 | 72.1 | 58.5 | 71.6 | Commercial | - |

### Performance by Document Type (Top 3 Models)

| Document Type | MinerU 2.5 | Mathpix | GPT-4o |
|--------------|-----------|---------|---------|
| Academic Papers | 82.3 | 83.1 | 78.5 |
| Textbooks | 79.8 | 78.9 | 77.2 |
| Books | 81.5 | 80.2 | 79.8 |
| Exams | 76.4 | 75.8 | 74.1 |
| Handwritten Notes | 68.2 | 65.3 | 70.5 |
| Newspapers | 72.8 | 71.4 | 73.2 |
| Magazines | 74.1 | 72.8 | 74.8 |
| Research Reports | 80.6 | 81.2 | 77.9 |
| Financial Reports | 78.9 | 82.5 | 75.3 |

**Key Observations:**
- Pipeline methods (MinerU, Mathpix) excel on structured documents (academic, financial)
- VLMs (GPT-4o) show more uniform performance across document types
- Handwritten notes remain challenging for all systems (65-70%)
- Formula recognition is bottleneck for VLMs (60-67% vs. 76-80% for pipelines)
- Commercial systems (Mathpix, Adobe) competitive but not dominant

## Why It Matters

### Addresses Document Diversity Gap

Previous benchmarks focused on narrow domains: DocVQA on forms, olmOCR-Bench on academic papers, FUNSD on forms. Real-world applications require handling all document types. OmniDocBench's 9 categories force models to generalize beyond training distribution, revealing brittleness in seemingly high-performing systems.

### Enables Fine-Grained Diagnosis

Aggregate metrics hide failure modes. OmniDocBench's attribute-based analysis identifies specific weaknesses: "Model fails on dense multi-column layouts" or "Struggles with handwritten formulas." This diagnostic capability guides targeted improvements, as demonstrated by MinerU 2.5's +8.2 point improvement through addressing identified gaps.

### Drives Production System Evaluation

Companies deploying document parsing for knowledge base construction, legal document analysis, or research paper processing need confidence across document types. OmniDocBench provides production-grade evaluation, revealing that a model scoring 85% overall might drop to 65% on handwritten content—critical for deployment decisions.

### Bridges Pipeline and VLM Approaches

By evaluating both traditional pipelines (layout detection → OCR → formula recognition → assembly) and end-to-end VLMs, OmniDocBench clarifies trade-offs: pipelines achieve higher accuracy on structured documents but require task-specific tuning, while VLMs offer broader coverage with lower peak performance.

### Supports Multi-Modal Training

OmniDocBench's detailed annotations—19 layout categories, 15 attributes, 20K block-level and 80K span-level elements—provide training data for next-generation document understanding models. The benchmark doubles as a dataset for supervised fine-tuning and reinforcement learning.

## Common Challenges

### Handwritten Content Recognition

Handwritten notes score 15-20 points lower than printed documents (65-70% vs. 80-85%). Variable handwriting styles, mixed print/cursive, annotations in margins, and informal layouts challenge both OCR and layout analysis. Models trained primarily on typed text struggle with handwriting variability.

**Solution directions:** Fine-tuning on handwritten datasets (IAM, RIMES), augmentation with synthetic handwriting, hybrid models with specialized handwriting recognizers.

### Complex Multi-Column Layouts

Newspapers and magazines with 3+ columns, sidebars, pull quotes, and irregular spacing cause reading order errors. Models often read straight across columns or skip sections entirely. Current error rate: 15-25% reading order mistakes on complex layouts.

**Solution directions:** Layout-aware reading order prediction, graph-based document structure models, explicit column detection before linearization.

### Mathematical Formula Accuracy

VLMs achieve only 60-67% formula accuracy compared to 76-80% for specialized pipeline systems. Complex multi-line equations, nested fractions, matrices, and special symbols (∫, ∑, ∂) are particularly challenging. Formula recognition errors propagate to downstream applications (e.g., equation search).

**Solution directions:** Pre-training on LaTeX source code, specialized formula recognition modules (UniMERNet), post-processing validation against rendering.

### Multi-Page Table Handling

Financial reports often contain tables spanning multiple pages with repeated headers. Models either duplicate headers, lose table continuation context, or treat each page as separate table. Accuracy on multi-page tables: 50-60% vs. 75-80% for single-page tables.

**Solution directions:** Document-level context modeling, explicit page boundary handling, table continuation detection.

### Numerical Precision

Financial documents require exact numerical accuracy (8.25% vs. 8.26% matters). OCR errors on numbers, decimal points, percentage signs, and negative signs cause downstream calculation errors. Current numerical error rate: 2-5% on financial documents.

**Solution directions:** Numerical validation post-processing, confidence thresholds for numbers, specialized number recognition models.

### Mixed Language Documents

Documents with English text and Chinese formulas, or bilingual content, confuse models trained on monolingual data. Language switching within documents drops accuracy by 5-10 points. OmniDocBench includes mixed-language subset revealing this weakness.

**Solution directions:** Multilingual pre-training, language-agnostic architectures, explicit language detection and routing.

## Best Practices

### For Model Developers

1. **Evaluate across all document types**: Don't report only best-performing categories
2. **Analyze attribute-based breakdowns**: Identify systematic weaknesses
3. **Test on out-of-distribution types**: Generalization matters more than overfitting
4. **Balance text, formula, and table performance**: Weak formula recognition limits utility
5. **Monitor reading order separately**: High text accuracy with wrong order is useless

### For Production Deployment

1. **Match benchmark to use case**: If processing academic papers, weight academic paper performance
2. **Set per-category thresholds**: Require minimum performance on all relevant document types
3. **A/B test on internal documents**: Benchmark scores may not reflect your specific documents
4. **Implement fallback strategies**: Use specialized models for detected handwriting or complex layouts
5. **Monitor failure modes**: Track which document types cause errors in production

### For Research

1. **Report full evaluation details**: Overall score plus per-type, per-attribute breakdowns
2. **Compare to diverse baselines**: Pipeline methods, commercial systems, and VLMs
3. **Ablation studies on document types**: Understand which types drive overall performance
4. **Error analysis**: Characterize failure modes quantitatively
5. **Share predictions**: Enable community analysis of model outputs

## See Also

- [VLM Benchmarks Overview](overview.md) — All vision-language model evaluation benchmarks
- [olmOCR-Bench](olmocr-bench.md) — PDF extraction unit test evaluation
- [OCRBench](ocrbench.md) — Comprehensive LMM OCR evaluation across 10 capabilities
- [Document OCR Leaderboard](../leaderboards/document-ocr.md) — Current top document parsing models
- [TEDS Metric](../metrics/teds.md) — Table structure evaluation metric
- [Edit Distance Metric](../metrics/edit-distance.md) — Text similarity measurement

## Sources

- [OmniDocBench: Benchmarking Diverse PDF Document Parsing with Comprehensive Annotations](https://arxiv.org/abs/2412.07626) (arXiv 2412.07626, CVPR 2025)
- [OmniDocBench GitHub Repository](https://github.com/opendatalab/OmniDocBench)
- [OmniDocBench Dataset on Hugging Face](https://huggingface.co/datasets/opendatalab/OmniDocBench)
- [MinerU 2.5 Paper](https://arxiv.org/abs/2509.22186) — Improved document parsing system
