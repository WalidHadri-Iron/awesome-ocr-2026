# CER and WER

> Character Error Rate and Word Error Rate: fundamental metrics for evaluating OCR and text recognition accuracy using edit distance.

## Definition

**CER (Character Error Rate)** and **WER (Word Error Rate)** are error metrics that quantify transcription accuracy by measuring the percentage of characters or words that differ between predicted and ground truth text. Both metrics are based on Levenshtein edit distance and originated in speech recognition before being adapted for OCR evaluation.

CER measures fine-grained accuracy at the character level, counting how many character insertions, deletions, and substitutions are needed to transform the predicted text into the ground truth. WER operates at the word level, treating any word containing errors as completely wrong. Lower values indicate better performance, with 0% being perfect and values >100% possible when predictions are longer than ground truth.

## Formula

### Character Error Rate (CER)

```
CER = (S + D + I) / N × 100%

Where:
S = Number of character substitutions
D = Number of character deletions
I = Number of character insertions
N = Total number of characters in ground truth
```

### Word Error Rate (WER)

```
WER = (S + D + I) / N × 100%

Where:
S = Number of word substitutions
D = Number of word deletions
I = Number of word insertions
N = Total number of words in ground truth
```

**Key Properties:**
- Range: [0, ∞) - Can exceed 100% if many insertions
- Lower is better: 0% = perfect, 100% = complete mismatch
- Asymmetric: Different when swapping prediction and ground truth
- Additive: Can aggregate across multiple examples

## Python Implementation

### Using editdistance Library

```python
import editdistance

def calculate_cer(prediction, ground_truth):
    """Calculate Character Error Rate."""
    # Normalize (optional): lowercase, remove extra spaces
    pred = prediction.lower().strip()
    gt = ground_truth.lower().strip()
    
    # Compute edit distance at character level
    distance = editdistance.eval(pred, gt)
    
    # Normalize by ground truth length
    cer = distance / max(len(gt), 1)  # Avoid division by zero
    return cer * 100  # Convert to percentage

def calculate_wer(prediction, ground_truth):
    """Calculate Word Error Rate."""
    # Normalize and split into words
    pred_words = prediction.lower().strip().split()
    gt_words = ground_truth.lower().strip().split()
    
    # Compute edit distance at word level
    distance = editdistance.eval(pred_words, gt_words)
    
    # Normalize by ground truth word count
    wer = distance / max(len(gt_words), 1)
    return wer * 100

# Example usage
ground_truth = "The quick brown fox jumps"
prediction = "The quik brown fox jump"

cer = calculate_cer(prediction, ground_truth)
wer = calculate_wer(prediction, ground_truth)

print(f"CER: {cer:.2f}%")  # ~7.69% (2 errors in 26 chars)
print(f"WER: {wer:.2f}%")  # ~40% (2 errors in 5 words)
```

### Using fastwer Library

```python
from fastwer import score_sent

ground_truth = "The quick brown fox jumps"
prediction = "The quik brown fox jump"

wer = score_sent(ground_truth, prediction)
print(f"WER: {wer:.2f}%")
```

### Using jiwer Library (Advanced)

```python
import jiwer

# Configure transformations
transformation = jiwer.Compose([
    jiwer.ToLowerCase(),
    jiwer.RemoveWhiteSpace(replace_by_space=True),
    jiwer.RemoveMultipleSpaces(),
    jiwer.ExpandCommonEnglishContractions(),
    jiwer.RemovePunctuation(),
    jiwer.Strip()
])

ground_truth = "The quick brown fox jumps!"
prediction = "The quik brown fox jump"

wer = jiwer.wer(
    ground_truth,
    prediction,
    truth_transform=transformation,
    hypothesis_transform=transformation
)

print(f"WER: {wer * 100:.2f}%")
```

## When to Use

### Use CER When:

**1. Character-Level Precision Matters**
- Historical manuscript digitization (every character critical)
- Form field extraction (dates, IDs, amounts)
- Handwriting recognition (char-by-char evaluation)

**2. Multilingual or Non-Space Languages**
- Chinese, Japanese, Korean (no clear word boundaries)
- Compound words in German, Finnish
- Code or identifiers (not natural language)

**3. Short Text Sequences**
- License plates, serial numbers
- Signatures, short form fields

### Use WER When:

**1. Natural Language OCR**
- Document transcription
- Scene text recognition (signs, menus)
- Speech-to-text (original WER domain)

**2. Human-Aligned Evaluation**
- Word-level errors align with human perception
- "Th quick" feels like one error, not two (WER agrees)

**3. Downstream NLP Tasks**
- Document understanding, VQA, retrieval
- Word errors impact meaning more than character errors

### Use Both When:

**Comprehensive Evaluation**
- Report both to understand error granularity
- Low CER + High WER: Many minor errors affecting many words
- High CER + Low WER: Few words completely wrong

## Example Walkthrough

**Ground Truth:**
```
"Hello World"
```

**Prediction 1:**
```
"Hello Wrld"
```

**CER Calculation:**
```
Ground truth: "Hello World" (11 chars including space)
Prediction:    "Hello Wrld"  (10 chars)

Character alignment:
H e l l o   W o r l d
H e l l o   W r l d

Operations:
- 'o' deleted from "World"

Edit distance: 1
CER = 1/11 × 100% = 9.09%
```

**WER Calculation:**
```
Ground truth: ["Hello", "World"] (2 words)
Prediction:    ["Hello", "Wrld"]  (2 words)

Word alignment:
Hello  World
Hello  Wrld

Operations:
- "World" substituted with "Wrld"

Edit distance: 1
WER = 1/2 × 100% = 50%
```

**Interpretation:**
CER is low (9.09%) because only one character error, but WER is high (50%) because an entire word is wrong. This demonstrates WER's harshness: any character error in a word makes the whole word wrong.

**Prediction 2:**
```
"Helo Wrld"
```

**CER Calculation:**
```
Character operations:
H e l l o   W o r l d
H e l o     W r l d

- 'l' deleted from "Hello"
- 'o' deleted from "World"

Edit distance: 2
CER = 2/11 × 100% = 18.18%
```

**WER Calculation:**
```
Word operations:
Hello  World
Helo   Wrld

- "Hello" substituted with "Helo"
- "World" substituted with "Wrld"

Edit distance: 2
WER = 2/2 × 100% = 100%
```

**Interpretation:**
Two character errors (CER 18.18%) result in both words being wrong (WER 100%). This shows how WER heavily penalizes errors.

## Limitations

### CER Limitations

**1. No Semantic Understanding**
- "red" vs "read": 1 char difference, completely different meanings
- "their" vs "there": High CER similarity, totally different words

**2. Ordering Sensitivity**
- "abc" vs "acb": CER = 33% (1 substitution), but only transposition

**3. Normalization Dependency**
- Case sensitivity: "Hello" vs "hello" = 20% CER if not normalized
- Whitespace handling: "Hello  World" vs "Hello World" (extra space)

### WER Limitations

**1. Overly Harsh**
- Single character error makes entire word wrong
- "running" vs "runing": 1 missing 'n' → 100% word error

**2. Word Boundary Dependency**
- Splitting "New York" → 2 words vs "NewYork" → 1 word changes WER
- Hyphenated words: "self-driving" (1 or 2 words?)

**3. Language-Specific**
- Doesn't work for non-space-delimited languages (Chinese, Japanese)
- Compound words in German penalized heavily

### General Limitations

**No Context Awareness**
- Critical errors (numbers in invoices) weighted same as minor typos
- "2024" vs "2014": 25% CER, but changes meaning drastically

**Metric Gaming**
- Models can optimize CER/WER without improving usefulness
- E.g., predicting nothing → 0% WER on empty ground truth

**Aggregation Issues**
- Averaging across examples: short texts dominate or get drowned out

## Best Practices

### Normalization

**Always specify normalization rules:**
```python
def normalize_text(text):
    # Lowercase
    text = text.lower()
    
    # Remove leading/trailing whitespace
    text = text.strip()
    
    # Collapse multiple spaces
    text = ' '.join(text.split())
    
    # Optional: Remove punctuation
    text = text.translate(str.maketrans('', '', string.punctuation))
    
    return text
```

### Handling Edge Cases

```python
def safe_cer(prediction, ground_truth):
    """CER with edge case handling."""
    if len(ground_truth) == 0:
        return 0.0 if len(prediction) == 0 else 100.0
    
    distance = editdistance.eval(prediction, ground_truth)
    return (distance / len(ground_truth)) * 100
```

### Reporting

**Report comprehensively:**
- CER and WER (both perspectives)
- Mean, median, std dev across test set
- Per-category breakdown (if applicable)
- Worst cases for error analysis

**Example:**
```
Overall Performance:
- CER: 5.2% ± 3.1% (mean ± std)
- WER: 15.8% ± 8.4%

By Category:
- Printed text:   CER 2.1%, WER 7.3%
- Handwritten:    CER 12.3%, WER 35.2%
- Low resolution: CER 8.7%, WER 24.1%
```

## Alternatives and Related Metrics

**1-NED (1 - Normalized Edit Distance)**
- Range [0, 1], higher is better
- Same as (1 - CER/100), inverted for consistency with accuracy metrics

**ANLS (Average Normalized Levenshtein Similarity)**
- For document VQA, handles OCR errors gracefully
- See [ANLS page](anls.md)

**Accuracy**
- Percentage of perfectly correct predictions
- Stricter than CER/WER (all-or-nothing)

**F1-Score**
- For detection tasks, not applicable to recognition

## See Also

- [Edit Distance](edit-distance.md) — Underlying distance metric
- [ANLS](anls.md) — OCR-error-tolerant metric for VQA
- [Metrics Overview](overview.md) — Complete metrics landscape
- [Scene Text Benchmarks](../scene-text-benchmarks/overview.md) — Benchmarks using CER/WER
- [Document Benchmarks](../document-benchmarks/overview.md) — Document-level evaluation
