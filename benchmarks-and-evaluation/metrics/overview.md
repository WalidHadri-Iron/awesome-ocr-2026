# OCR Evaluation Metrics

> How to measure OCR accuracy across text recognition, document understanding, and structured data extraction tasks.

## Introduction

OCR evaluation metrics quantify how accurately a model extracts and interprets text from images. Unlike computer vision tasks where metrics focus solely on visual predictions, OCR metrics must account for character-level errors, word boundaries, semantic correctness, and structural understanding. The choice of metric depends critically on the application: character-level precision matters for archival digitization, while semantic similarity suffices for document question answering.

The evolution of OCR metrics reflects the field's progression from simple character recognition to complex document understanding. Early metrics like CER and WER (1990s-2000s) measured transcription accuracy. Modern metrics like ANLS (2019) and TEDS (2019) handle noisy OCR outputs and structured data like tables. The rise of vision-language models has further shifted evaluation toward task-specific metrics that measure end-to-end capabilities rather than isolated OCR performance.

Understanding these metrics is essential for researchers comparing models, practitioners evaluating commercial systems, and engineers debugging OCR pipelines. Each metric has specific use cases, strengths, and limitations that must be matched to the application requirements.

## Core Metrics Categories

### Character-Level Metrics

**[CER (Character Error Rate)](cer-wer.md)**
CER measures the percentage of incorrectly recognized characters using edit distance normalized by the ground truth length. It provides fine-grained accuracy assessment, critical for applications requiring exact transcription like legal documents or historical manuscripts.

**Formula:** `CER = (S + D + I) / N`
- S: Substitutions, D: Deletions, I: Insertions, N: Total characters

**Use cases:** Manuscript digitization, archive transcription, quality assurance

**[WER (Word Error Rate)](cer-wer.md)**
WER is analogous to CER but operates at the word level, treating any word with a character error as completely wrong. This makes WER harsher than CER but more aligned with human readability perception.

**Formula:** `WER = (S + D + I) / N`
- S, D, I: Word-level operations, N: Total words

**Use cases:** Document OCR, speech recognition (adapted), natural language applications

### Edit Distance Metrics

**[Edit Distance (Levenshtein Distance)](edit-distance.md)**
The fundamental metric underlying CER and WER, edit distance counts the minimum number of single-character operations (insertion, deletion, substitution) needed to transform one string into another. It's the building block for most OCR metrics.

**Properties:**
- Symmetric: distance(A, B) = distance(B, A)
- Non-negative: distance ≥ 0
- Triangle inequality: distance(A, C) ≤ distance(A, B) + distance(B, C)

**Use cases:** Spell checking, similarity detection, metric computation

### Document Understanding Metrics

**[ANLS (Average Normalized Levenshtein Similarity)](anls.md)**
Proposed by Biten et al. (ICCV 2019) for document VQA tasks, ANLS normalizes edit distance and applies a 0.5 threshold to distinguish OCR errors from wrong answers. This gracefully handles OCR mistakes: if a model selects the correct answer region but OCR misreads it, ANLS gives partial credit.

**Formula:** `NLS = 1 - (edit_distance / max(len(pred), len(gt)))`

`ANLS = NLS if NLS ≥ 0.5 else 0`

**Use cases:** Document VQA (DocVQA, InfographicVQA), visual question answering with OCR

**[TEDS (Tree Edit Distance Score)](teds.md)**
TEDS evaluates table structure recognition by modeling tables as HTML-like trees and computing normalized edit distance between predicted and ground truth tree structures. It captures both cell content accuracy and structural correctness (rows, columns, spans).

**Formula:** Tree edit distance normalized by maximum tree size

**Use cases:** Table detection and recognition, structured document parsing

### Detection and Localization Metrics

**[F1, Precision, Recall](f1-precision-recall.md)**
Standard classification metrics adapted for OCR detection tasks. Precision measures what fraction of detected text regions are correct, recall measures what fraction of ground truth regions are detected, and F1 combines both as harmonic mean.

**Formulas:**
- `Precision = TP / (TP + FP)`
- `Recall = TP / (TP + FN)`
- `F1 = 2 × (Precision × Recall) / (Precision + Recall)`

**Use cases:** Text detection, region-level evaluation, end-to-end OCR pipelines

**IoU-Based Metrics**
Detection tasks often use Intersection over Union (IoU) thresholds to determine if a prediction matches ground truth:
- **DetEval:** Protocol from ICDAR competitions using area overlap and one-to-one matching
- **TIoU-Hmean:** Total IoU combined with harmonic mean of precision and recall

## Metrics Comparison Table

| Metric | Granularity | Range | Lower is Better? | Handles OCR Errors? | Primary Use Case |
|--------|-------------|-------|------------------|---------------------|------------------|
| [CER](cer-wer.md) | Character | [0, ∞) | Yes | N/A | Transcription accuracy |
| [WER](cer-wer.md) | Word | [0, ∞) | Yes | N/A | Document OCR |
| [Edit Distance](edit-distance.md) | Character | [0, ∞) | Yes | N/A | String comparison |
| [ANLS](anls.md) | String | [0, 1] | No | Yes | Document VQA |
| [TEDS](teds.md) | Structure | [0, 1] | No | No | Table recognition |
| [F1](f1-precision-recall.md) | Region/Word | [0, 1] | No | N/A | Detection tasks |
| [Precision](f1-precision-recall.md) | Region/Word | [0, 1] | No | N/A | False positive rate |
| [Recall](f1-precision-recall.md) | Region/Word | [0, 1] | No | N/A | False negative rate |

## Selecting the Right Metric

### For Text Recognition (Single Lines)
**Primary:** [CER](cer-wer.md) or [WER](cer-wer.md)
- Use CER for character-critical applications (manuscripts, forms)
- Use WER for natural language applications where word accuracy matters

**When to use both:** Report both to understand character vs. word-level performance. A model with low CER but high WER makes minor errors in many words.

### For Text Detection
**Primary:** [F1-score](f1-precision-recall.md) with IoU threshold
- Standard threshold: IoU ≥ 0.5 for a true positive
- Report precision (false positive rate) and recall (coverage) separately
- Use DetEval for ICDAR-style competitions

**Trade-off:** High precision avoids false alarms, high recall ensures complete coverage. Balance depends on application.

### For End-to-End OCR
**Combined metrics:** Detection F1 + Recognition CER/WER
- Evaluate detection and recognition independently
- Report end-to-end: only count correctly detected AND recognized text
- Consider 1 - Normalized Edit Distance (1-NED) for combined score

### For Document VQA
**Primary:** [ANLS](anls.md)
- Handles OCR errors gracefully
- 0.5 threshold distinguishes wrong answers from OCR mistakes
- Standard metric for DocVQA, InfographicVQA, TextVQA

**Alternative:** Exact match accuracy (stricter, no partial credit)

### For Table Recognition
**Primary:** [TEDS](teds.md)
- Evaluates both structure (rows, columns) and content
- Normalized score [0, 1] where 1 is perfect
- TEDS-Struct: structure only (ignore cell content OCR errors)

**Alternative:** Cell-level F1 score (simpler but ignores structure)

### For Information Extraction
**Primary:** [F1-score per field](f1-precision-recall.md)
- Evaluate each extracted field (name, date, amount) separately
- Exact match: all characters must match
- Fuzzy match: allow minor OCR errors (use ANLS-style threshold)

**Aggregate:** Macro-averaged F1 across all fields

## Metric Limitations and Pitfalls

### CER and WER Limitations
- **No semantic understanding:** "red" vs "read" treated as 3-character difference despite different meanings
- **Ordering sensitivity:** Transpositions counted as multiple operations
- **Normalization issues:** Case sensitivity, punctuation, whitespace handling affects scores
- **Language dependency:** Character errors more severe in logographic languages

### ANLS Limitations
- **Threshold arbitrariness:** 0.5 cutoff somewhat arbitrary, not universally optimal
- **Case and space sensitivity:** Sensitive to spaces but not case, may not match application needs
- **List answers:** Original ANLS struggles with multi-item answers (use ANLSL variant)

### F1 Limitations
- **Threshold dependency:** IoU threshold choice significantly affects scores
- **Imbalanced data:** F1 can be misleading when positives/negatives are imbalanced
- **No localization quality:** A barely overlapping box (IoU = 0.51) scores same as perfect overlap

### TEDS Limitations
- **Complex to compute:** Tree building and edit distance computation is slow
- **HTML dependency:** Requires proper HTML table formatting
- **Span handling:** Merged cells (rowspan, colspan) add complexity
- **Content vs. structure:** Hard to isolate whether errors are OCR or structural

## Best Practices

### Normalization
Always specify normalization procedures:
- **Case folding:** Convert to lowercase to ignore capitalization
- **Punctuation:** Remove or normalize punctuation
- **Whitespace:** Strip leading/trailing, collapse multiple spaces
- **Unicode:** Normalize to NFC or NFKC to handle equivalent representations

### Reporting
Report multiple metrics for comprehensive evaluation:
- **Recognition:** CER and WER
- **Detection:** Precision, Recall, F1 at multiple IoU thresholds
- **End-to-end:** Combined detection+recognition metrics
- **Per-category:** Break down by text length, font size, or difficulty

### Statistical Significance
- Report mean and standard deviation across multiple runs
- Use confidence intervals for dataset-level aggregation
- Apply statistical tests (t-test, bootstrap) when comparing models

### Reproducibility
- Share exact metric implementation (library, version)
- Specify normalization and matching rules
- Provide evaluation scripts with benchmark datasets

## Python Libraries for OCR Metrics

**edit_distance**
```python
import editdistance
cer = editdistance.eval(pred, gt) / len(gt)
```

**fastwer**
```python
from fastwer import score_sent
wer = score_sent(gt, pred)
```

**torchmetrics**
```python
from torchmetrics.text import CharErrorRate, WordErrorRate
cer = CharErrorRate()
wer = WordErrorRate()
```

**anls (for ANLS computation)**
```python
from anls import anls_score
score = anls_score(prediction, ground_truth, threshold=0.5)
```

**scikit-learn (for F1, precision, recall)**
```python
from sklearn.metrics import precision_recall_fscore_support
precision, recall, f1, _ = precision_recall_fscore_support(y_true, y_pred)
```

## Historical Context

**1990s:** Edit distance adapted for OCR (CER, WER)
- Focus: Character-level accuracy
- Application: Manuscript digitization

**2000s:** Detection metrics from object recognition
- Focus: Localization accuracy
- Application: Scene text detection

**2010s:** ICDAR competition metrics standardized
- Focus: Reproducible evaluation
- Application: Benchmark competitions (DetEval, IoU-based metrics)

**2019:** Document understanding metrics emerge
- Focus: Semantic correctness, structure
- Application: ANLS for DocVQA, TEDS for tables

**2020s:** Task-specific metrics proliferate
- Focus: End-to-end evaluation
- Application: VLM benchmarks with custom metrics

## Recent Trends (2024-2025)

**Semantic Metrics**
Moving beyond character-level accuracy to semantic similarity using embeddings and LLM-based evaluation.

**Multi-Modal Metrics**
Evaluating OCR in context of downstream tasks (VQA, retrieval, summarization) rather than isolated text extraction.

**Robustness Metrics**
Measuring performance under adversarial perturbations, domain shift, and low-quality inputs.

**Efficiency Metrics**
Incorporating latency, throughput, and computational cost alongside accuracy for real-world deployment.

## See Also

- [CER and WER](cer-wer.md) — Character and word error rates
- [ANLS](anls.md) — Average normalized Levenshtein similarity
- [TEDS](teds.md) — Tree edit distance for tables
- [Edit Distance](edit-distance.md) — Fundamental string distance metric
- [F1, Precision, Recall](f1-precision-recall.md) — Classification metrics for detection
- [Document Benchmarks Overview](../document-benchmarks/overview.md) — Datasets using these metrics
- [Scene Text Benchmarks Overview](../scene-text-benchmarks/overview.md) — Detection and recognition evaluation
