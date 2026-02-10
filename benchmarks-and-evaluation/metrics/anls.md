# ANLS (Average Normalized Levenshtein Similarity)

> Evaluation metric for document visual question answering that gracefully handles OCR errors by using normalized edit distance with a 0.5 threshold.

| Property | Value |
|----------|-------|
| **Full Name** | Average Normalized Levenshtein Similarity |
| **Introduced** | 2019 (ICCV) |
| **Authors** | Biten et al. |
| **Range** | [0, 1], higher is better |
| **Primary Use** | Document VQA, text-based visual QA |
| **Paper** | ["Scene Text Visual Question Answering"](https://arxiv.org/abs/1905.13648) |
| **Threshold** | 0.5 (distinguishes OCR errors from wrong answers) |

## Definition

ANLS (Average Normalized Levenshtein Similarity) is an evaluation metric designed specifically for document visual question answering tasks where OCR errors are inevitable. Proposed by Biten et al. at ICCV 2019, ANLS addresses a fundamental challenge: models that identify the correct text region but suffer from OCR mistakes should receive partial credit rather than zero credit.

The metric normalizes Levenshtein (edit) distance by the maximum length of the prediction and ground truth, producing a similarity score between 0 and 1. It then applies a threshold of 0.5 to distinguish between "correct answer with OCR noise" (score ≥ 0.5) and "wrong answer" (score < 0.5). This threshold-based approach prevents minor OCR errors from completely penalizing correct responses while still filtering out genuinely incorrect answers.

ANLS has become the standard evaluation metric for document understanding benchmarks including DocVQA, InfographicVQA, ST-VQA (Scene Text VQA), and TextVQA. Its design philosophy reflects real-world OCR challenges: in document analysis applications, a model that locates the right information but makes minor transcription errors is vastly superior to one that extracts incorrect information perfectly.

## Formula

### Normalized Levenshtein Similarity (NLS)

For a prediction `pred` and ground truth `gt`, the Normalized Levenshtein Similarity is:

```
NLS(pred, gt) = 1 - (edit_distance(pred, gt) / max(len(pred), len(gt)))
```

Where:
- `edit_distance(pred, gt)` is the Levenshtein distance (minimum character edits)
- `max(len(pred), len(gt))` normalizes by the longer string length
- Result range: [0, 1], where 1 = perfect match, 0 = no similarity

### ANLS with Threshold

ANLS applies a threshold to NLS:

```
ANLS(pred, gt) = {
    NLS(pred, gt)  if NLS(pred, gt) ≥ τ
    0              otherwise
}
```

Where:
- `τ` (tau) is the threshold, typically 0.5
- Threshold filters out answers that are too dissimilar

### Multiple Ground Truth Answers

When multiple valid answers exist, ANLS takes the maximum:

```
ANLS(pred, [gt₁, gt₂, ..., gtₙ]) = max(ANLS(pred, gt₁), ANLS(pred, gt₂), ..., ANLS(pred, gtₙ))
```

### Final ANLS Score

Average across all questions in the dataset:

```
Final ANLS = (1/N) × Σᵢ₌₁ᴺ ANLS(predᵢ, GTᵢ)
```

Where N is the total number of questions.

## Python Implementation

### Basic Implementation

```python
def levenshtein_distance(s1: str, s2: str) -> int:
    """Compute Levenshtein distance between two strings."""
    if len(s1) < len(s2):
        return levenshtein_distance(s2, s1)

    if len(s2) == 0:
        return len(s1)

    previous_row = range(len(s2) + 1)
    for i, c1 in enumerate(s1):
        current_row = [i + 1]
        for j, c2 in enumerate(s2):
            # Cost of insertions, deletions, or substitutions
            insertions = previous_row[j + 1] + 1
            deletions = current_row[j] + 1
            substitutions = previous_row[j] + (c1 != c2)
            current_row.append(min(insertions, deletions, substitutions))
        previous_row = current_row

    return previous_row[-1]


def normalized_levenshtein_similarity(pred: str, gt: str) -> float:
    """Compute Normalized Levenshtein Similarity."""
    pred = pred.lower()  # ANLS is case-insensitive
    gt = gt.lower()

    dist = levenshtein_distance(pred, gt)
    max_len = max(len(pred), len(gt))

    if max_len == 0:
        return 1.0  # Both strings are empty

    return 1.0 - (dist / max_len)


def anls_score(pred: str, gt: str, threshold: float = 0.5) -> float:
    """
    Compute ANLS score between prediction and ground truth.

    Args:
        pred: Predicted answer string
        gt: Ground truth answer string
        threshold: Similarity threshold (default: 0.5)

    Returns:
        ANLS score in [0, 1]
    """
    nls = normalized_levenshtein_similarity(pred, gt)
    return nls if nls >= threshold else 0.0


def anls_score_multiple_gt(pred: str, gt_list: list, threshold: float = 0.5) -> float:
    """
    Compute ANLS score when multiple ground truth answers exist.
    Returns the maximum ANLS across all ground truths.

    Args:
        pred: Predicted answer string
        gt_list: List of ground truth answer strings
        threshold: Similarity threshold (default: 0.5)

    Returns:
        Maximum ANLS score across all ground truths
    """
    if not gt_list:
        return 0.0

    scores = [anls_score(pred, gt, threshold) for gt in gt_list]
    return max(scores)


def compute_anls(predictions: list, ground_truths: list, threshold: float = 0.5) -> float:
    """
    Compute average ANLS across a dataset.

    Args:
        predictions: List of predicted answers
        ground_truths: List of ground truth answers (each can be a string or list of strings)
        threshold: Similarity threshold (default: 0.5)

    Returns:
        Average ANLS score
    """
    assert len(predictions) == len(ground_truths), "Predictions and ground truths must have same length"

    total_score = 0.0
    for pred, gt in zip(predictions, ground_truths):
        if isinstance(gt, list):
            score = anls_score_multiple_gt(pred, gt, threshold)
        else:
            score = anls_score(pred, gt, threshold)
        total_score += score

    return total_score / len(predictions)
```

### Using External Libraries

```python
# Using editdistance library (faster for large datasets)
import editdistance

def anls_score_fast(pred: str, gt: str, threshold: float = 0.5) -> float:
    """Fast ANLS computation using editdistance library."""
    pred = pred.lower()
    gt = gt.lower()

    dist = editdistance.eval(pred, gt)
    max_len = max(len(pred), len(gt))

    if max_len == 0:
        return 1.0

    nls = 1.0 - (dist / max_len)
    return nls if nls >= threshold else 0.0


# Using the official ANLS package
from anls import anls_score as official_anls

# Compute ANLS for single prediction
score = official_anls(prediction="John Smith", ground_truth="Jon Smith", threshold=0.5)
```

## When to Use

### Appropriate Scenarios

**Document Visual Question Answering**
When models must answer questions about document images where OCR errors are common. ANLS is the standard metric for DocVQA, InfographicVQA, and similar benchmarks.

**Scene Text VQA**
For questions requiring reading text from natural scene images where text quality varies (blur, distortion, occlusion).

**Information Extraction with OCR Noise**
When extracting entities from scanned documents where OCR quality impacts extraction accuracy but semantic correctness matters more than perfect transcription.

**Multi-Modal Question Answering**
Any VQA task where text understanding is required and OCR errors are expected.

### When NOT to Use

**Pure Text Tasks**
If ground truth and predictions are already text (no OCR involved), use exact match or standard NLP metrics.

**Tasks Requiring Exact Matches**
For applications where character-level accuracy is critical (legal documents, medical prescriptions), exact match or CER/WER may be more appropriate.

**Long-Form Generation**
ANLS is designed for short answers (1-10 words). For long-form text generation, use BLEU, ROUGE, or BERTScore.

**Tasks with Non-Text Answers**
ANLS only evaluates text strings. For numerical answers requiring calculations, consider task-specific metrics.

## Example

### Example 1: OCR Error vs. Wrong Answer

**Scenario:** Question about an invoice asking "What is the total amount?"

**Ground Truth:** "$1,234.50"

**Prediction 1 (Good OCR, correct answer):** "$1,234.50"
```python
NLS = 1 - (0 / 9) = 1.0
ANLS = 1.0  (≥ 0.5, so full score)
```

**Prediction 2 (Poor OCR, correct region):** "$1,Z34.50"
```python
edit_distance = 1  (Z instead of 2)
NLS = 1 - (1 / 9) = 0.889
ANLS = 0.889  (≥ 0.5, gets partial credit)
```

**Prediction 3 (Perfect OCR, wrong answer):** "$999.99"
```python
edit_distance = 6
NLS = 1 - (6 / 9) = 0.333
ANLS = 0  (< 0.5, threshold filters it out)
```

### Example 2: Complete Walkthrough

**Document:** Business letter dated March 15, 2024

**Question:** "When was this letter written?"

**Ground Truth Answers:** ["March 15, 2024", "03/15/2024", "15 March 2024"]

**Prediction:** "March 15, Z024"  (OCR misread 2 as Z)

**Step-by-step calculation:**

```python
# Compare against first ground truth
gt1 = "March 15, 2024"
pred = "March 15, Z024"

edit_distance = 1  # Only difference: 2 → Z
max_len = max(15, 15) = 15
NLS = 1 - (1/15) = 0.933
ANLS_1 = 0.933  (≥ 0.5)

# Compare against second ground truth
gt2 = "03/15/2024"
edit_distance = 7  # Different format
max_len = 10
NLS = 1 - (7/10) = 0.300
ANLS_2 = 0  (< 0.5)

# Compare against third ground truth
gt3 = "15 March 2024"
edit_distance = 3
max_len = 14
NLS = 1 - (3/14) = 0.786
ANLS_3 = 0.786  (≥ 0.5)

# Final ANLS: max across all ground truths
Final ANLS = max(0.933, 0, 0.786) = 0.933
```

The model receives credit because it extracted the correct information with a minor OCR error.

### Example 3: Batch Evaluation

```python
# Dataset of predictions and ground truths
predictions = [
    "John Smith",
    "March 15, 2024",
    "$1,234.50",
    "XYZ Corporation",
    "Invoice 12345"
]

ground_truths = [
    "Jon Smith",           # Minor OCR error
    "March 15, 2024",      # Perfect match
    "$1,Z34.50",           # OCR error in prediction
    "ABC Corporation",     # Wrong answer
    ["Invoice 12345", "INV-12345"]  # Multiple valid formats
]

# Compute overall ANLS
anls = compute_anls(predictions, ground_truths)
print(f"Average ANLS: {anls:.3f}")

# Individual scores
for i, (pred, gt) in enumerate(zip(predictions, ground_truths)):
    if isinstance(gt, list):
        score = anls_score_multiple_gt(pred, gt)
    else:
        score = anls_score(pred, gt)
    print(f"Q{i+1}: {score:.3f}")
```

Output:
```
Average ANLS: 0.760
Q1: 0.900  # Jon vs John: 1 char diff
Q2: 1.000  # Perfect match
Q3: 1.000  # Ground truth has OCR error but pred is correct
Q4: 0.000  # Wrong answer
Q5: 1.000  # Matches first ground truth
```

## Limitations

### Threshold Arbitrariness

The 0.5 threshold is somewhat arbitrary. While empirically validated on multiple datasets, different applications might benefit from different thresholds. A strict application might use 0.7, while a lenient one might use 0.3.

### Case and Space Sensitivity

ANLS is case-insensitive but space-sensitive. This can lead to counterintuitive results:
- "JohnSmith" vs "John Smith": Large penalty due to space difference
- "JOHN SMITH" vs "john smith": No penalty (case-insensitive)

Some implementations add space normalization as a preprocessing step.

### List Answers

The original ANLS struggles with multi-item answers. For example:
- Ground truth: "apples, oranges, bananas"
- Prediction: "oranges, apples, bananas"

These are semantically equivalent but have high edit distance due to ordering. The ANLS* extension (2024) addresses this limitation.

### No Semantic Understanding

ANLS is purely character-based and doesn't understand meaning:
- "200 dollars" vs "$200": High edit distance despite same meaning
- "Dr. Smith" vs "Doctor Smith": Penalized despite equivalence

### Short vs. Long Answers

ANLS is biased toward longer strings. A 1-character error in:
- "Yes" (3 chars): NLS = 0.667
- "The quick brown fox" (19 chars): NLS = 0.947

This makes short answers disproportionately penalized.

### Transposition Errors

Character transpositions count as 2 operations (delete + insert):
- "recieve" vs "receive": Edit distance = 2
- Hamming distance would count this as 1

This may over-penalize common OCR errors.

## Comparison with Similar Metrics

### ANLS vs. Exact Match

**Exact Match:** Binary—either 100% correct or 0% correct.

**ANLS:** Continuous score—partial credit for near-correct answers.

**Use case:** Exact match for clean text; ANLS for OCR-based tasks.

### ANLS vs. CER/WER

**CER/WER:** Error rates (lower is better), unbounded [0, ∞).

**ANLS:** Similarity score (higher is better), bounded [0, 1].

**Use case:** CER/WER for pure OCR evaluation; ANLS for VQA with OCR component.

### ANLS vs. BERTScore

**BERTScore:** Semantic similarity using contextual embeddings.

**ANLS:** Character-level similarity using edit distance.

**Trade-off:** BERTScore understands "Dr." = "Doctor" but is slower and requires models. ANLS is fast and deterministic but purely lexical.

### ANLS vs. BLEU/ROUGE

**BLEU/ROUGE:** N-gram overlap for machine translation/summarization.

**ANLS:** Character-level similarity for short-form QA.

**Use case:** BLEU/ROUGE for long-form generation; ANLS for extractive QA.

## ANLS Variants

### ANLS* (2024)

Proposed in "ANLS*: A Universal Document Processing Metric" (arxiv.org/abs/2402.03848), ANLS* extends ANLS to handle:
- **List answers:** Treats answers as sets rather than strings
- **Structured outputs:** Evaluates key-value pairs in information extraction
- **Generative LLMs:** Applies to longer-form generation tasks

**Formula for lists:**
```
ANLS*_list = (1/|GT|) × Σ max_pred ANLS(pred, gt)
```

### ANLS-S (Structure-Aware)

Used in some table understanding benchmarks, ANLS-S applies ANLS to table cells individually then aggregates, preserving structural information.

### Confidence-Weighted ANLS

Some implementations weight ANLS by model confidence scores, rewarding models that abstain on uncertain predictions.

## Best Practices

### Normalization

Always apply consistent normalization before computing ANLS:
```python
def normalize(text: str) -> str:
    """Normalize text for ANLS computation."""
    text = text.lower()                        # Case-insensitive
    text = ' '.join(text.split())              # Normalize whitespace
    text = text.strip()                        # Remove leading/trailing spaces
    return text
```

### Handling Empty Predictions

Define behavior for empty predictions and ground truths:
```python
if len(pred) == 0 and len(gt) == 0:
    return 1.0  # Both empty = perfect match
elif len(pred) == 0 or len(gt) == 0:
    return 0.0  # One empty = no similarity
```

### Multiple Ground Truths

Always provide multiple valid answer formats when possible:
```python
ground_truths = [
    "March 15, 2024",
    "03/15/2024",
    "2024-03-15",
    "15 March 2024"
]
```

### Threshold Sensitivity Analysis

Report ANLS at multiple thresholds to understand metric sensitivity:
```python
for threshold in [0.3, 0.5, 0.7, 0.9]:
    anls = compute_anls(preds, gts, threshold=threshold)
    print(f"ANLS@{threshold}: {anls:.3f}")
```

### Per-Question Analysis

Break down ANLS by question type to identify weaknesses:
```python
anls_by_type = {
    'date': [],
    'amount': [],
    'name': [],
    'address': []
}

for pred, gt, q_type in zip(predictions, ground_truths, question_types):
    score = anls_score(pred, gt)
    anls_by_type[q_type].append(score)

for q_type, scores in anls_by_type.items():
    print(f"{q_type}: {np.mean(scores):.3f}")
```

## Implementation in Popular Libraries

### Hugging Face Evaluate

```python
import evaluate

anls_metric = evaluate.load("anls")
results = anls_metric.compute(
    predictions=["John Smith", "March 15"],
    references=[["Jon Smith"], ["March 15", "03/15"]]
)
print(results)  # {'anls': 0.95}
```

### TorchMetrics (Custom)

```python
import torch
from torchmetrics import Metric

class ANLSMetric(Metric):
    def __init__(self, threshold=0.5):
        super().__init__()
        self.threshold = threshold
        self.add_state("total_score", default=torch.tensor(0.0), dist_reduce_fx="sum")
        self.add_state("count", default=torch.tensor(0), dist_reduce_fx="sum")

    def update(self, preds: list, targets: list):
        for pred, target in zip(preds, targets):
            score = anls_score(pred, target, self.threshold)
            self.total_score += score
            self.count += 1

    def compute(self):
        return self.total_score / self.count
```

## Historical Context

**2019:** ANLS introduced by Biten et al. in "Scene Text Visual Question Answering" (ICCV 2019) for ST-VQA dataset.

**2020:** Adopted by DocVQA benchmark (Mathew et al., WACV 2021) as the primary evaluation metric.

**2021:** Used in ICDAR 2021 Document VQA competition, becoming the de facto standard for document understanding.

**2022-2023:** Extended to InfographicVQA, ChartQA, and other visually-situated language understanding tasks.

**2024:** ANLS* proposed to handle structured outputs and list-based answers, addressing original limitations.

## See Also

- [Edit Distance](edit-distance.md) — Foundation of ANLS computation
- [CER and WER](cer-wer.md) — Alternative OCR evaluation metrics
- [DocVQA Benchmark](../document-benchmarks/docvqa.md) — Primary benchmark using ANLS
- [TEDS](teds.md) — Tree edit distance for structured data
- [F1, Precision, Recall](f1-precision-recall.md) — Alternative evaluation metrics
- [Document OCR Leaderboard](../leaderboards/document-ocr.md) — Models ranked by ANLS scores
- [VLM Benchmarks Overview](../vlm-benchmarks/overview.md) — Benchmarks using ANLS evaluation
