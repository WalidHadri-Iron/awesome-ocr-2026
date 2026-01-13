# Benchmarks and Metrics

Evaluating OCR systems requires standardized metrics and benchmark datasets. This document covers the fundamental metrics used to measure OCR accuracy, the major benchmark datasets for different OCR tasks, and practical guidance on running evaluations.

---

## Core Evaluation Metrics

### Character Error Rate (CER)

The most fundamental OCR metric. CER measures the percentage of characters incorrectly recognized.

**Formula:**
```
CER = (S + D + I) / N × 100%

Where:
  S = Substitutions (wrong characters)
  D = Deletions (missing characters)
  I = Insertions (extra characters)
  N = Total characters in ground truth
```

**Example:**
```
Ground truth: "The quick brown fox"
OCR output:   "Teh quikc brown f0x"

Errors: "Teh" (1 substitution), "quikc" (1 deletion of 'c', 1 insertion), "f0x" (1 substitution)
CER = (3 + 1 + 1) / 19 = 26.3%
```

**Interpretation:**
| CER | Quality Level |
|-----|---------------|
| < 1% | Excellent (clean printed text) |
| 1-3% | Very Good |
| 3-5% | Good |
| 5-10% | Acceptable |
| > 10% | Poor |

**Python Implementation:**
```python
def levenshtein_distance(s1, s2):
    """Calculate minimum edit distance between two strings."""
    if len(s1) < len(s2):
        return levenshtein_distance(s2, s1)
    
    if len(s2) == 0:
        return len(s1)
    
    previous_row = range(len(s2) + 1)
    for i, c1 in enumerate(s1):
        current_row = [i + 1]
        for j, c2 in enumerate(s2):
            insertions = previous_row[j + 1] + 1
            deletions = current_row[j] + 1
            substitutions = previous_row[j] + (c1 != c2)
            current_row.append(min(insertions, deletions, substitutions))
        previous_row = current_row
    
    return previous_row[-1]

def calculate_cer(ground_truth, ocr_output):
    """Calculate Character Error Rate."""
    distance = levenshtein_distance(ground_truth, ocr_output)
    return distance / len(ground_truth) * 100
```

### Word Error Rate (WER)

Measures accuracy at the word level, useful for natural language text.

**Formula:**
```
WER = (S_w + D_w + I_w) / N_w × 100%

Where operations are counted at word level
```

**Example:**
```
Ground truth: "The quick brown fox jumps"
OCR output:   "The quikc brown fox jump"

Word errors: "quikc" (substitution), "jump" (substitution)
WER = 2 / 5 = 40%
```

**When to use WER vs CER:**
- **CER**: Better for character-level accuracy, works for all scripts
- **WER**: Better for readability assessment, requires word boundaries

### Exact Match Rate (EMR)

Strictest metric: percentage of samples with perfect recognition.

```python
def exact_match_rate(ground_truths, predictions):
    """Calculate percentage of perfect matches."""
    matches = sum(1 for gt, pred in zip(ground_truths, predictions) if gt == pred)
    return matches / len(ground_truths) * 100
```

**Use case**: Critical for fields like serial numbers, IDs, or codes where partial accuracy is useless.

### Normalized Edit Distance

Edit distance normalized by string length for comparability across samples.

```python
def normalized_edit_distance(ground_truth, prediction):
    """Normalized edit distance (0 = perfect, 1 = completely wrong)."""
    distance = levenshtein_distance(ground_truth, prediction)
    max_len = max(len(ground_truth), len(prediction))
    return distance / max_len if max_len > 0 else 0
```

### ANLS (Average Normalized Levenshtein Similarity)

Standard metric for Document VQA tasks. Rewards partial matches.

```python
def anls(ground_truth, prediction, threshold=0.5):
    """
    Average Normalized Levenshtein Similarity.
    Returns 0 if similarity < threshold, otherwise returns similarity.
    """
    distance = levenshtein_distance(ground_truth.lower(), prediction.lower())
    max_len = max(len(ground_truth), len(prediction))
    similarity = 1 - (distance / max_len) if max_len > 0 else 1
    return similarity if similarity >= threshold else 0
```

---

## Structural Metrics

### TEDS (Tree Edit Distance-based Similarity)

The standard metric for table recognition. Compares HTML table structures.

**What it measures:**
- Table structure (rows, columns, spanning cells)
- Cell content accuracy
- Structural alignment

**Formula:**
```
TEDS = 1 - (TreeEditDistance(pred, gt) / max(|pred|, |gt|))
```

**Interpretation:**
| TEDS | Quality |
|------|---------|
| > 95% | Excellent |
| 90-95% | Good |
| 80-90% | Acceptable |
| < 80% | Poor |

**TEDS-S (Structure only)**: Ignores cell content, evaluates only table structure.

### F1 Score for Detection

For text detection tasks (locating text regions).

```
Precision = TP / (TP + FP)
Recall = TP / (TP + FN)
F1 = 2 × (Precision × Recall) / (Precision + Recall)
```

**IoU (Intersection over Union)** determines if detection is correct:
```
IoU = Area of Overlap / Area of Union
Match if IoU > threshold (typically 0.5)
```

### mAP (Mean Average Precision)

Standard object detection metric applied to text detection.

**Calculation:**
1. Rank detections by confidence
2. Calculate precision-recall curve
3. Compute Average Precision (area under curve)
4. Average across all document types/classes

---

## Document Parsing Benchmarks

### OmniDocBench (CVPR 2025)

The most comprehensive document parsing benchmark.

**Dataset:**
- 1,355 PDF pages (v1.5)
- 9 document types: academic papers, textbooks, slides, exam papers, research reports, magazines, books, newspapers, handwritten notes
- 4 layout types: single-column, double-column, three-column, complex
- 3 language types: English, Chinese, mixed

**Annotations:**
- 15 block-level categories (text, titles, tables, figures, formulas, etc.)
- 4 span-level categories (text lines, inline formulas, subscripts, etc.)
- 20,000+ block annotations, 80,000+ span annotations
- Reading order annotations

**Metrics:**
| Component | Metrics |
|-----------|---------|
| Text | Normalized Edit Distance, BLEU, METEOR |
| Tables | TEDS, Edit Distance |
| Formulas | CDM, Edit Distance, BLEU |
| Reading Order | Normalized Edit Distance |
| Layout | mAP |

**Leaderboard (2025):**
| Model | Overall | Text | Table | Formula |
|-------|---------|------|-------|---------|
| MinerU | ~85% | 89% | 78% | 72% |
| Marker | ~80% | 85% | 75% | 68% |
| DocLayout-YOLO | - | - | - | - |

### olmOCR-Bench (AllenAI, 2025)

Unit-test based evaluation for document OCR.

**Dataset:**
- 1,400+ PDF pages
- 7,000+ unit test cases
- Document types: arXiv papers, historical scans, legal documents, math textbooks

**Key Innovation:** Binary pass/fail unit tests instead of fuzzy metrics.

**Test Types:**
| Test Type | Description |
|-----------|-------------|
| Text Presence | Check if text appears in output |
| Text Absence | Ensure headers/footers excluded |
| Reading Order | Verify relative text ordering |
| Table Structure | Check cell relationships |
| Math Equations | Verify LaTeX rendering |

**Leaderboard (October 2025):**
| Model | Overall | Tables | Math | Tiny Text |
|-------|---------|--------|------|-----------|
| Chandra | 83.1% | 88.0% | 80.3% | 92.3% |
| olmOCR 2 | 82.4% | 85% | 78% | 90% |
| DeepSeek-OCR | 75.4% | 72% | 70% | 85% |
| Marker | 76.1% | 70% | 65% | 82% |
| GPT-4o | 69.9% | 68% | 72% | 78% |

### OCRBench v2

Comprehensive LMM evaluation for text-centric tasks.

**Dataset:**
- 10,000 human-verified QA pairs
- 1,500 private test images
- 23 tasks across 8 core capabilities

**Task Categories:**
1. **Recognition**: Basic text reading
2. **Referring**: Text localization
3. **Spotting**: Find specific text
4. **Extraction**: Key-value pairs
5. **Parsing**: HTML/Markdown/JSON output
6. **Calculation**: Math from images
7. **Understanding**: Comprehension
8. **Reasoning**: Inference from text

**Metrics by Task:**
| Task Type | Metric |
|-----------|--------|
| Parsing | TEDS |
| Localization | IoU |
| Extraction | F1 Score |
| Recognition | Accuracy |

---

## Scene Text Benchmarks

### Standard Recognition Datasets

| Dataset | Images | Description | Challenge |
|---------|--------|-------------|-----------|
| **IIIT5K** | 5,000 | Street scenes + web | Mixed difficulty |
| **SVT** | 647 | Google Street View | Noise, blur, low-res |
| **IC13** | 1,095 | ICDAR 2013 | Focused scene text |
| **IC15** | 2,077 | ICDAR 2015 | Incidental text |
| **SVTP** | 645 | SVT-Perspective | Perspective distortion |
| **CUTE80** | 288 | Curved text | Arbitrary shapes |

**State-of-the-Art Results (2024-2025):**
| Model | IIIT5K | SVT | IC13 | IC15 | SVTP | CUTE |
|-------|--------|-----|------|------|------|------|
| PARSeq | 97.0% | 93.6% | 97.0% | 86.5% | 92.2% | 94.6% |
| DTrOCR | 97.5% | 94.1% | 97.5% | 87.2% | 93.0% | 95.8% |
| ABINet | 96.2% | 93.5% | 97.4% | 86.0% | 89.3% | 89.2% |

### Text Detection Datasets

| Dataset | Images | Annotations | Focus |
|---------|--------|-------------|-------|
| **ICDAR 2015** | 1,500 | Word-level boxes | Incidental text |
| **Total-Text** | 1,555 | Polygon annotations | Curved text |
| **CTW1500** | 1,500 | Polygon annotations | Chinese + curved |
| **MSRA-TD500** | 500 | Line-level boxes | Multi-language |

### Multilingual Scene Text

**ICDAR-MLT 2019:**
- 20,000 images
- 10 languages: Arabic, Bangla, Chinese, Devanagari, English, French, German, Italian, Japanese, Korean
- Tasks: Detection, Script ID, End-to-end recognition

---

## Document Understanding Benchmarks

### Key Information Extraction

| Dataset | Documents | Type | Task |
|---------|-----------|------|------|
| **FUNSD** | 199 | Scanned forms | Entity extraction |
| **CORD** | 1,000 | Receipts | Field extraction |
| **SROIE** | 1,000 | Receipts | 4 key fields |
| **XFUND** | 1,393 | Forms (7 languages) | Multilingual KIE |

**FUNSD Performance (F1 Score):**
| Model | Semantic Entity | Entity Linking |
|-------|-----------------|----------------|
| LayoutLMv3 | 90.29% | - |
| BROS | 83.05% | - |
| LayoutLM | 79.27% | - |

### Document Visual QA

| Dataset | QA Pairs | Documents | Focus |
|---------|----------|-----------|-------|
| **DocVQA** | 50,000 | 12,767 | General documents |
| **InfographicsVQA** | 30,000 | 5,485 | Infographics |
| **ChartQA** | 32,701 | 21,953 | Charts |
| **TextVQA** | 45,336 | 28,408 | Scene text VQA |

**DocVQA Leaderboard (ANLS):**
| Model | ANLS |
|-------|------|
| GPT-4V | 88.4% |
| Gemini 1.5 Pro | 89.6% |
| TextHawk2 | 89.6% |
| ARIAL | 88.7% |

---

## Handwriting Benchmarks

### IAM Handwriting Database

The standard English handwriting benchmark.

**Dataset:**
- 657 writers
- 13,353 text lines
- 115,320 words
- English sentences from Lancaster-Oslo/Bergen corpus

**State-of-the-Art (Line Level):**
| Model | CER | WER |
|-------|-----|-----|
| MetaWriter (2025) | 3.36% | 10.32% |
| CNN-BiLSTM+TTA | 3.59% | 9.44% |
| TrOCR-Large | 2.89% | 8.23% |
| Gated-CRNN | 1.9% | 7.9% |

### RIMES (French)

French handwriting recognition benchmark.

**Dataset:**
- 12,723 pages
- Business correspondence
- Multiple writing styles

**Results (Line Level):**
| Model | CER | WER |
|-------|-----|-----|
| VAN | 1.8% | 6.3% |
| SPAN | 2.1% | 7.2% |

### Other Handwriting Datasets

| Dataset | Language | Samples | Notes |
|---------|----------|---------|-------|
| **KHATT** | Arabic | 2,000 pages | Modern Arabic |
| **KOHTD** | Kazakh | 140,335 images | First Kazakh HTR |
| **CVL** | English | 310 writers | High quality scans |
| **Bentham** | English | Historical | 18th century |

---

## Table Recognition Benchmarks

### PubTabNet

Largest table recognition dataset.

**Dataset:**
- 568,000 table images
- Scientific articles from PubMed
- HTML structure annotations

**Metrics:** TEDS, TEDS-S

### Other Table Datasets

| Dataset | Tables | Source | Challenge |
|---------|--------|--------|-----------|
| **TableBank** | 417,000 | Word + LaTeX | Detection + recognition |
| **SciTSR** | 15,000 | Scientific papers | Complex structures |
| **WTQ** | 22,033 | Wikipedia | Question answering |
| **FinTabNet** | 112,887 | Financial reports | Dense numeric |

---

## Running Your Own Benchmarks

### Setting Up Evaluation

```python
import json
from pathlib import Path

class OCRBenchmark:
    def __init__(self, dataset_path):
        self.dataset_path = Path(dataset_path)
        self.results = []
    
    def evaluate_sample(self, image_path, ground_truth, ocr_func):
        """Evaluate single sample."""
        prediction = ocr_func(image_path)
        
        cer = calculate_cer(ground_truth, prediction)
        wer = calculate_wer(ground_truth, prediction)
        exact = ground_truth == prediction
        
        return {
            'image': str(image_path),
            'cer': cer,
            'wer': wer,
            'exact_match': exact,
            'ground_truth': ground_truth,
            'prediction': prediction
        }
    
    def run_benchmark(self, ocr_func):
        """Run full benchmark."""
        samples = self.load_samples()
        
        for sample in samples:
            result = self.evaluate_sample(
                sample['image'],
                sample['text'],
                ocr_func
            )
            self.results.append(result)
        
        return self.compute_summary()
    
    def compute_summary(self):
        """Compute aggregate metrics."""
        return {
            'mean_cer': sum(r['cer'] for r in self.results) / len(self.results),
            'mean_wer': sum(r['wer'] for r in self.results) / len(self.results),
            'exact_match_rate': sum(r['exact_match'] for r in self.results) / len(self.results) * 100,
            'total_samples': len(self.results)
        }
```

### Using Standard Benchmarks

**olmOCR-Bench:**
```bash
pip install olmocr[bench]
python -m olmocr.bench.run --model your_model_output/
```

**OmniDocBench:**
```bash
git clone https://github.com/opendatalab/OmniDocBench
cd OmniDocBench
python evaluate.py --pred_path your_predictions/ --gt_path ground_truth/
```

### Best Practices

1. **Use multiple metrics**: CER alone doesn't capture everything
2. **Report confidence intervals**: Bootstrap with 10k samples
3. **Test on diverse data**: Don't over-optimize for one dataset
4. **Document preprocessing**: Normalization affects scores
5. **Version control**: Lock dataset versions for reproducibility

---

## Metric Selection Guide

| Use Case | Primary Metric | Secondary Metrics |
|----------|---------------|-------------------|
| General OCR | CER | WER, Exact Match |
| Document parsing | Edit Distance | TEDS (tables), BLEU (formulas) |
| Form extraction | F1 Score | Precision, Recall |
| Document VQA | ANLS | Accuracy |
| Text detection | F1 @ IoU 0.5 | mAP |
| Table recognition | TEDS | TEDS-S, Edit Distance |
| Handwriting | CER | WER |
| Scene text | Word Accuracy | CER |

---

## Common Pitfalls

### Metric Manipulation

**Problem**: Optimizing for metrics instead of real quality
- Example: Removing all punctuation to lower CER

**Solution**: Use multiple metrics, manual review samples

### Dataset Contamination

**Problem**: Training on test data
- Example: Fine-tuning on benchmark images

**Solution**: Use private test sets, monitor for overfitting

### Inconsistent Preprocessing

**Problem**: Different normalization in train vs test
- Example: Lowercasing ground truth but not predictions

**Solution**: Document all preprocessing, apply consistently

### Ignoring Edge Cases

**Problem**: High average scores hide failures
- Example: 95% accuracy but fails on all tables

**Solution**: Report per-category scores, analyze failure modes

---

## References

### Benchmark Papers

- **OmniDocBench**: "Benchmarking Diverse PDF Document Parsing" (CVPR 2025)
- **olmOCR**: "Unlocking Trillions of Tokens in PDFs with VLMs" (2025)
- **OCRBench v2**: "Evaluating LMMs on Visual Text Localization" (2025)
- **ICDAR-MLT**: "Multi-lingual Scene Text Detection and Recognition" (2019)

### Dataset Links

- **OmniDocBench**: https://huggingface.co/datasets/opendatalab/OmniDocBench
- **olmOCR-Bench**: https://huggingface.co/datasets/allenai/olmOCR-bench
- **FUNSD**: https://guillaumejaume.github.io/FUNSD/
- **DocVQA**: https://www.docvqa.org/
- **IAM**: https://fki.tic.heia-fr.ch/databases/iam-handwriting-database
- **PubTabNet**: https://github.com/ibm-aur-nlp/PubTabNet

### Evaluation Tools

- **olmOCR Benchmark**: https://github.com/allenai/olmocr
- **OmniDocBench Eval**: https://github.com/opendatalab/OmniDocBench
- **fastwer**: `pip install fastwer` (CER/WER calculation)
- **jiwer**: `pip install jiwer` (WER calculation)