# F1, Precision, and Recall

> Standard classification metrics adapted for OCR detection tasks, measuring detection accuracy through precision (false positive rate), recall (coverage), and their harmonic mean (F1).

| Property | Value |
|----------|-------|
| **Precision Range** | [0, 1], higher is better |
| **Recall Range** | [0, 1], higher is better |
| **F1 Range** | [0, 1], higher is better |
| **Primary Use** | Text detection, object detection, information extraction |
| **Origin** | Information retrieval (1960s-1970s) |
| **Also Known As** | F-measure, F-score (for F1) |

## Definition

Precision, Recall, and F1-score are fundamental metrics from information retrieval and binary classification, widely adapted for OCR detection tasks including text localization, word detection, and information extraction. These metrics evaluate the quality of predictions by comparing detected regions or entities against ground truth annotations.

**Precision** measures what fraction of detections are correct—it answers "Of all the text regions the model detected, how many actually contain text?" High precision means few false alarms but says nothing about missed detections.

**Recall** (also called sensitivity) measures what fraction of ground truth instances are detected—it answers "Of all the text regions that exist, how many did the model find?" High recall means comprehensive coverage but says nothing about false positives.

**F1-score** is the harmonic mean of precision and recall, providing a single metric that balances both. It reaches its maximum (1.0) only when both precision and recall are perfect, and heavily penalizes imbalanced performance. F1 is particularly useful for comparing models on a single axis while considering both error types.

In OCR contexts, these metrics are adapted using **Intersection over Union (IoU)** thresholds: a detection is considered a true positive only if its IoU with a ground truth bounding box exceeds a threshold (typically 0.5). This adaptation accounts for localization accuracy, not just the existence of a detection.

## Formula

### Binary Classification Definitions

Given predictions and ground truth labels:

| Actual | Predicted Positive | Predicted Negative |
|--------|-------------------|-------------------|
| **Positive** | True Positive (TP) | False Negative (FN) |
| **Negative** | False Positive (FP) | True Negative (TN) |

### Precision

```
Precision = TP / (TP + FP)
```

Interpretation: Fraction of positive predictions that are correct.

### Recall

```
Recall = TP / (TP + FN)
```

Interpretation: Fraction of actual positives that are detected.

**Also known as:** Sensitivity, True Positive Rate (TPR), Hit Rate

### F1-Score

```
F1 = 2 × (Precision × Recall) / (Precision + Recall)
```

**Alternative formula:**
```
F1 = 2TP / (2TP + FP + FN)
```

**Alternative formula (harmonic mean):**
```
F1 = 1 / ((1/Precision + 1/Recall) / 2)
```

### F-Beta Score (Generalization)

The F-beta score generalizes F1 by weighting precision and recall differently:

```
F_β = (1 + β²) × (Precision × Recall) / (β² × Precision + Recall)
```

Where:
- β < 1: Emphasizes precision
- β = 1: Equal weight (F1-score)
- β > 1: Emphasizes recall

Common values: F0.5 (favor precision), F1 (balanced), F2 (favor recall)

### H-mean (Harmonic Mean)

In some ICDAR competitions, harmonic mean is reported directly:

```
H-mean = 2 × (Precision × Recall) / (Precision + Recall)
```

This is identical to F1-score.

## OCR-Specific Adaptations

### IoU-Based Matching for Detection

For bounding box detection, TP/FP/FN are determined using IoU:

```python
def compute_iou(box1, box2):
    """Compute Intersection over Union between two boxes."""
    x1 = max(box1[0], box2[0])
    y1 = max(box1[1], box2[1])
    x2 = min(box1[2], box2[2])
    y2 = min(box1[3], box2[3])

    intersection = max(0, x2 - x1) * max(0, y2 - y1)
    area1 = (box1[2] - box1[0]) * (box1[3] - box1[1])
    area2 = (box2[2] - box2[0]) * (box2[3] - box2[1])
    union = area1 + area2 - intersection

    return intersection / union if union > 0 else 0


def match_detections(pred_boxes, gt_boxes, iou_threshold=0.5):
    """
    Match predictions to ground truth using IoU threshold.

    Returns:
        TP: Number of true positives
        FP: Number of false positives (unmatched predictions)
        FN: Number of false negatives (unmatched ground truths)
    """
    matched_gt = set()
    TP = 0
    FP = 0

    for pred_box in pred_boxes:
        best_iou = 0
        best_gt_idx = -1

        for idx, gt_box in enumerate(gt_boxes):
            if idx in matched_gt:
                continue

            iou = compute_iou(pred_box, gt_box)
            if iou > best_iou:
                best_iou = iou
                best_gt_idx = idx

        if best_iou >= iou_threshold:
            TP += 1
            matched_gt.add(best_gt_idx)
        else:
            FP += 1

    FN = len(gt_boxes) - len(matched_gt)

    return TP, FP, FN
```

### DetEval Protocol (ICDAR Standard)

ICDAR competitions use a more sophisticated matching:

1. **One-to-one matching:** One detection matches one ground truth
2. **One-to-many:** One detection matches multiple ground truths (split case)
3. **Many-to-one:** Multiple detections match one ground truth (merge case)

This handles cases where text lines are split or merged.

### Multi-Threshold Evaluation

Report metrics at multiple IoU thresholds:

```python
for threshold in [0.5, 0.6, 0.7, 0.8, 0.9]:
    TP, FP, FN = match_detections(preds, gts, threshold)
    precision = TP / (TP + FP) if (TP + FP) > 0 else 0
    recall = TP / (TP + FN) if (TP + FN) > 0 else 0
    f1 = 2 * precision * recall / (precision + recall) if (precision + recall) > 0 else 0
    print(f"IoU@{threshold}: P={precision:.3f}, R={recall:.3f}, F1={f1:.3f}")
```

## Python Implementation

### Basic Implementation

```python
def compute_precision_recall_f1(TP: int, FP: int, FN: int) -> tuple:
    """
    Compute precision, recall, and F1 from counts.

    Args:
        TP: True positives
        FP: False positives
        FN: False negatives

    Returns:
        (precision, recall, f1)
    """
    precision = TP / (TP + FP) if (TP + FP) > 0 else 0.0
    recall = TP / (TP + FN) if (TP + FN) > 0 else 0.0

    if precision + recall == 0:
        f1 = 0.0
    else:
        f1 = 2 * (precision * recall) / (precision + recall)

    return precision, recall, f1


# Example usage
TP, FP, FN = 85, 15, 10
precision, recall, f1 = compute_precision_recall_f1(TP, FP, FN)
print(f"Precision: {precision:.3f}")  # 0.850
print(f"Recall: {recall:.3f}")        # 0.895
print(f"F1: {f1:.3f}")                # 0.872
```

### Complete Detection Evaluation

```python
import numpy as np
from typing import List, Tuple

def evaluate_detection(predictions: List[dict],
                       ground_truths: List[dict],
                       iou_threshold: float = 0.5) -> dict:
    """
    Evaluate text detection performance.

    Args:
        predictions: List of dicts with 'bbox' key (x1, y1, x2, y2)
        ground_truths: List of dicts with 'bbox' key
        iou_threshold: IoU threshold for positive match

    Returns:
        Dictionary with precision, recall, F1, and counts
    """
    pred_boxes = [p['bbox'] for p in predictions]
    gt_boxes = [g['bbox'] for g in ground_truths]

    TP, FP, FN = match_detections(pred_boxes, gt_boxes, iou_threshold)

    precision, recall, f1 = compute_precision_recall_f1(TP, FP, FN)

    return {
        'precision': precision,
        'recall': recall,
        'f1': f1,
        'TP': TP,
        'FP': FP,
        'FN': FN,
        'num_predictions': len(pred_boxes),
        'num_ground_truths': len(gt_boxes)
    }
```

### Micro vs. Macro Averaging

For multi-image evaluation:

```python
def micro_average(results: List[dict]) -> dict:
    """
    Micro-average: pool all TP/FP/FN across images.
    Weights images by number of instances.
    """
    total_TP = sum(r['TP'] for r in results)
    total_FP = sum(r['FP'] for r in results)
    total_FN = sum(r['FN'] for r in results)

    return compute_precision_recall_f1(total_TP, total_FP, total_FN)


def macro_average(results: List[dict]) -> dict:
    """
    Macro-average: average metrics across images.
    Gives equal weight to each image.
    """
    precisions = [r['precision'] for r in results]
    recalls = [r['recall'] for r in results]
    f1s = [r['f1'] for r in results]

    return {
        'precision': np.mean(precisions),
        'recall': np.mean(recalls),
        'f1': np.mean(f1s)
    }
```

### Using Scikit-Learn

```python
from sklearn.metrics import precision_recall_fscore_support, f1_score

# Binary classification
y_true = [0, 1, 1, 0, 1, 1, 0, 0, 1, 0]
y_pred = [0, 1, 1, 0, 1, 0, 0, 1, 1, 0]

precision, recall, f1, support = precision_recall_fscore_support(
    y_true, y_pred, average='binary'
)

print(f"Precision: {precision:.3f}")
print(f"Recall: {recall:.3f}")
print(f"F1: {f1:.3f}")
```

## When to Use

### Appropriate Scenarios

**Text Detection**
Evaluating bounding box predictions for text localization in scenes or documents.

**Word Spotting**
Measuring detection accuracy for specific words or keywords in documents.

**Information Extraction**
Evaluating entity detection (dates, amounts, names) from forms or receipts.

**End-to-End OCR Pipelines**
Assessing detection component separately from recognition accuracy.

**Imbalanced Datasets**
When negative examples (background) far outnumber positive examples (text regions).

### Metric Selection by Use Case

**High Precision Required (Few False Positives)**
Medical document processing, financial data extraction—prioritize precision, report F0.5 or optimize for precision@recall_threshold.

**High Recall Required (Few Misses)**
Archive digitization, accessibility features—prioritize recall, report F2 or optimize for recall@precision_threshold.

**Balanced Performance**
General text detection—use F1 as primary metric with precision/recall as secondary.

## When NOT to Use

**Pure Recognition Tasks**
If detection is given and only character recognition is evaluated, use CER/WER instead.

**Ranking/Ordering Tasks**
When evaluating retrieval or ranking quality, use Average Precision (AP) or Mean Average Precision (MAP).

**Multi-Class Without Binary Reduction**
For multi-class classification, these metrics must be computed per-class or with averaging strategies (micro/macro/weighted).

**When Localization Quality Matters Differently**
If you need to separately evaluate whether text is detected vs. how precisely it's localized, report IoU distributions alongside F1.

## Example

### Example 1: Perfect Detection

**Ground Truth:** 10 text regions
**Predictions:** 10 detected, all correct with IoU > 0.5

```python
TP = 10 (all detections match ground truth)
FP = 0  (no false alarms)
FN = 0  (no missed regions)

Precision = 10 / (10 + 0) = 1.0
Recall = 10 / (10 + 0) = 1.0
F1 = 2 × (1.0 × 1.0) / (1.0 + 1.0) = 1.0
```

### Example 2: High Precision, Low Recall (Conservative Model)

**Ground Truth:** 100 text regions
**Predictions:** 50 detected, all correct

```python
TP = 50 (all predictions are correct)
FP = 0  (no false alarms)
FN = 50 (missed half of ground truth)

Precision = 50 / (50 + 0) = 1.0   (perfect precision)
Recall = 50 / (50 + 50) = 0.5     (only 50% coverage)
F1 = 2 × (1.0 × 0.5) / (1.0 + 0.5) = 0.667

Interpretation: Model is very conservative, only detecting what it's confident about,
but missing many text regions.
```

### Example 3: Low Precision, High Recall (Aggressive Model)

**Ground Truth:** 100 text regions
**Predictions:** 200 detected, 95 correct

```python
TP = 95  (95 correct detections)
FP = 105 (200 - 95 = 105 false alarms)
FN = 5   (100 - 95 = 5 missed regions)

Precision = 95 / (95 + 105) = 0.475  (less than half are correct)
Recall = 95 / (95 + 5) = 0.95        (excellent coverage)
F1 = 2 × (0.475 × 0.95) / (0.475 + 0.95) = 0.633

Interpretation: Model is aggressive, detecting almost everything but producing
many false positives. Useful if downstream filtering is possible.
```

### Example 4: Impact of IoU Threshold

**Scenario:** 100 ground truth boxes, 100 predictions

**At IoU ≥ 0.5:**
```python
TP = 85, FP = 15, FN = 15
Precision = 85/100 = 0.85
Recall = 85/100 = 0.85
F1 = 0.85
```

**At IoU ≥ 0.7 (stricter):**
```python
TP = 70, FP = 30, FN = 30
Precision = 70/100 = 0.70
Recall = 70/100 = 0.70
F1 = 0.70
```

Higher IoU thresholds require more precise localization, resulting in lower scores.

### Example 5: Multi-Threshold Evaluation

```python
predictions = [
    {'bbox': (10, 10, 50, 30)},
    {'bbox': (60, 20, 100, 40)},
    {'bbox': (110, 30, 150, 50)},
]

ground_truths = [
    {'bbox': (12, 12, 52, 32)},  # Close to first prediction
    {'bbox': (65, 20, 105, 40)},  # Close to second prediction
    {'bbox': (200, 100, 240, 120)},  # No match
]

for threshold in [0.3, 0.5, 0.7]:
    results = evaluate_detection(predictions, ground_truths, threshold)
    print(f"IoU@{threshold}: "
          f"P={results['precision']:.3f}, "
          f"R={results['recall']:.3f}, "
          f"F1={results['f1']:.3f}")
```

Output:
```
IoU@0.3: P=0.667, R=0.667, F1=0.667  # 2/3 predictions match
IoU@0.5: P=0.667, R=0.667, F1=0.667  # Still 2/3 match
IoU@0.7: P=0.333, R=0.333, F1=0.333  # Only 1/3 match (stricter)
```

## Limitations

### Threshold Sensitivity

Choice of IoU threshold dramatically affects scores. No single "correct" threshold exists—0.5 is conventional but may be too lenient or strict depending on application.

**Mitigation:** Report metrics at multiple thresholds (0.5, 0.7, 0.9) or use Average Precision (AP) which integrates across thresholds.

### Ignores Localization Quality

A box with IoU = 0.51 counts the same as IoU = 0.99. F1 doesn't capture localization precision beyond the binary threshold.

**Mitigation:** Report mean IoU separately, or use weighted F1 based on IoU values.

### Class Imbalance

In datasets with extreme imbalance (e.g., 1% positive, 99% negative), high accuracy can coexist with poor performance on the minority class.

**Mitigation:** F1 is better than accuracy for imbalanced data, but consider class-weighted metrics or resampling.

### No Confidence Consideration

F1 treats all predictions equally, ignoring model confidence scores.

**Mitigation:** Use Average Precision (AP) which considers confidence rankings, or report precision-recall curves.

### Harmonic Mean Penalty

F1's harmonic mean heavily penalizes imbalanced precision/recall:
- Precision = 1.0, Recall = 0.5 → F1 = 0.667 (not 0.75)
- Both at 0.7 → F1 = 0.7

This makes F1 a conservative metric that requires balanced performance.

### Arbitrary Trade-off Weight

F1 gives equal weight to precision and recall. Different applications may need different trade-offs (F0.5 or F2), but F1 is most commonly reported.

## Comparison with Similar Metrics

### Precision/Recall vs. Accuracy

**Accuracy:** (TP + TN) / (TP + TN + FP + FN)

**Precision/Recall:** Ignore true negatives (TN).

**Why:** In detection tasks, TN is undefined or extremely large (every non-text pixel is a TN). Precision/recall focus on positive class.

### F1 vs. Exact Match

**Exact Match:** Binary (1 if all predictions perfect, 0 otherwise).

**F1:** Continuous, partial credit for partial correctness.

**Use case:** F1 for most benchmarks; exact match for perfect-or-nothing scenarios.

### F1 vs. Average Precision (AP)

**F1:** Single operating point (fixed threshold).

**AP:** Integrates precision-recall curve across all thresholds.

**Trade-off:** F1 easier to interpret; AP more comprehensive but harder to optimize for.

### Precision/Recall vs. Specificity/Sensitivity

**Specificity:** TN / (TN + FP) (true negative rate).

**Recall = Sensitivity:** TP / (TP + FN) (true positive rate).

**Note:** Sensitivity and recall are identical. Specificity is rarely used in detection tasks where TN is ill-defined.

## Best Practices

### Always Report All Three Metrics

Never report F1 alone. Always include precision and recall:

```python
print(f"Precision: {precision:.3f}")
print(f"Recall: {recall:.3f}")
print(f"F1: {f1:.3f}")
```

This reveals whether model is biased toward precision or recall.

### Use Multiple IoU Thresholds

Report at multiple thresholds to show robustness:

```python
for threshold in [0.5, 0.75, 0.9]:
    results = evaluate(preds, gts, threshold)
    print(f"F1@{threshold}: {results['f1']:.3f}")
```

### Provide Per-Class Breakdown

For multi-class scenarios, report per-class metrics:

```python
from sklearn.metrics import classification_report

print(classification_report(y_true, y_pred,
                           target_names=['Background', 'Text', 'Table']))
```

### Consider Micro vs. Macro Averaging

**Micro:** Favored for imbalanced datasets (weights by instance count).
**Macro:** Gives equal weight to each class/image.

Report both for comprehensive evaluation.

### Confidence Thresholding

Evaluate at multiple confidence thresholds to find optimal operating point:

```python
for conf_threshold in [0.3, 0.5, 0.7, 0.9]:
    filtered_preds = [p for p in predictions if p['confidence'] >= conf_threshold]
    results = evaluate(filtered_preds, ground_truths)
    print(f"Conf@{conf_threshold}: F1={results['f1']:.3f}")
```

### Visualize Precision-Recall Curve

```python
from sklearn.metrics import precision_recall_curve
import matplotlib.pyplot as plt

precision, recall, thresholds = precision_recall_curve(y_true, y_scores)
plt.plot(recall, precision)
plt.xlabel('Recall')
plt.ylabel('Precision')
plt.title('Precision-Recall Curve')
plt.show()
```

## Implementation in Popular Libraries

### Scikit-Learn

```python
from sklearn.metrics import (
    precision_score,
    recall_score,
    f1_score,
    classification_report
)

# Binary classification
precision = precision_score(y_true, y_pred)
recall = recall_score(y_true, y_pred)
f1 = f1_score(y_true, y_pred)

# Multi-class
report = classification_report(y_true, y_pred,
                               target_names=class_names)
```

### TorchMetrics

```python
from torchmetrics import Precision, Recall, F1Score

precision = Precision(task='binary')
recall = Recall(task='binary')
f1 = F1Score(task='binary')

# Update with batches
precision.update(preds, targets)
recall.update(preds, targets)
f1.update(preds, targets)

# Get results
print(f"Precision: {precision.compute():.3f}")
print(f"Recall: {recall.compute():.3f}")
print(f"F1: {f1.compute():.3f}")
```

### MMOCR (for OCR detection)

```python
from mmocr.evaluation.metrics import HmeanIOUMetric

metric = HmeanIOUMetric(iou_thresholds=[0.5, 0.6, 0.7])
metric.process(data_batch, predictions)
results = metric.compute_metrics()
```

## Historical Context

**1960s-1970s:** Precision and recall introduced in information retrieval for evaluating search systems.

**1979:** Van Rijsbergen introduced F-measure in "Information Retrieval" textbook, generalizing precision-recall balance.

**1990s:** F1-score (β=1 case) became standard in NLP and machine learning evaluation.

**2000s:** Adapted to object detection in computer vision with IoU-based matching.

**2013+:** ICDAR competitions standardize DetEval protocol for scene text detection evaluation.

**2020s:** Remains primary metric for text detection alongside Average Precision (AP) in modern benchmarks.

## See Also

- [ANLS](anls.md) — Metric for document VQA with OCR errors
- [TEDS](teds.md) — Tree edit distance for table structure
- [CER and WER](cer-wer.md) — Character and word error rates for recognition
- [Edit Distance](edit-distance.md) — String similarity foundation
- [Scene Text Benchmarks](../scene-text-benchmarks/overview.md) — Benchmarks using F1 metrics
- [Document Benchmarks](../document-benchmarks/overview.md) — Document understanding evaluation
- [Leaderboards Overview](../leaderboards/README.md) — Model rankings across benchmarks
