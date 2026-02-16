# Hybrid & Ensemble OCR

> Combining multiple OCR engines to achieve higher accuracy than any single system through voting, confidence-based selection, and pipeline composition.

## Overview

Hybrid OCR combines multiple OCR engines or approaches to achieve accuracy beyond what any single system provides. The core insight is that different OCR engines make different errors: Tesseract may misread a character that PaddleOCR gets right, and vice versa. By combining their outputs intelligently, the ensemble corrects errors that individual engines miss.

Three main ensemble strategies exist: **voting** (run multiple engines, take the majority result), **confidence-based selection** (use the engine with the highest confidence per word/line), and **pipeline composition** (use different engines for different stages, like one for detection and another for recognition).

## Strategies

```
Ensemble OCR Strategies
========================

1. Parallel Voting
   ┌─────────┐   ┌─────────┐   ┌─────────┐
   │ Engine A │   │ Engine B │   │ Engine C │
   │ Tesseract│   │ PaddleOCR│   │ EasyOCR │
   └────┬─────┘   └────┬─────┘   └────┬─────┘
        |              |              |
        v              v              v
   ┌──────────────────────────────────────┐
   │ Character/Word-Level Voting          │
   │ "Invoice" vs "lnvoice" vs "Invoice" │
   │ → Majority: "Invoice"               │
   └──────────────────────────────────────┘

2. Confidence-Based Selection
   ┌────────────────────────────┐
   │ Engine A: "Total: $1,234"  │ conf: 0.95
   │ Engine B: "Total: $1,234"  │ conf: 0.98 ← selected
   │ Engine C: "Totai: $1,234"  │ conf: 0.72
   └────────────────────────────┘

3. Pipeline Composition
   Detection (CRAFT)  →  Recognition (TrOCR)
   Best at finding text   Best at reading text
```

## Requirements

| Requirement | Consideration |
|-------------|---------------|
| **Accuracy gain** | 1-5% improvement over best single engine |
| **Latency budget** | 2-3x single engine (parallel), 1.5x (pipeline) |
| **Compute cost** | Running N engines costs N× resources |
| **Alignment** | Output alignment is the hardest technical challenge |

## Recommended Combinations

| Combination | Accuracy Gain | Use Case |
|-------------|---------------|----------|
| **PaddleOCR + Tesseract** | +2-3% | Budget ensemble (both free) |
| **Surya + PaddleOCR** | +1-3% | Best open-source accuracy |
| **CRAFT detection + TrOCR recognition** | +3-5% | Pipeline composition |
| **Cloud API + local verification** | +1-2% | Cloud with validation |
| **VLM + traditional OCR** | +2-4% | VLM understanding + OCR precision |

## Implementation Guide

### Character-Level Voting

```python
from collections import Counter

def vote_on_outputs(outputs: list[str]) -> str:
    """Simple word-level voting across OCR engine outputs."""
    if len(outputs) == 1:
        return outputs[0]

    # Split into words, vote per position
    word_lists = [output.split() for output in outputs]
    max_len = max(len(wl) for wl in word_lists)

    result = []
    for i in range(max_len):
        candidates = [wl[i] for wl in word_lists if i < len(wl)]
        winner = Counter(candidates).most_common(1)[0][0]
        result.append(winner)

    return ' '.join(result)

# Example
texts = [
    "Invoice Total: $1,234.56",   # Engine A
    "lnvoice Total: $1,234.56",   # Engine B (l vs I error)
    "Invoice Total: $1,234.56",   # Engine C
]
print(vote_on_outputs(texts))
# → "Invoice Total: $1,234.56"
```

### Confidence-Based Selection

```python
def confidence_merge(results: list[list[dict]]) -> list[dict]:
    """Select highest-confidence result per text region.

    Each result: [{"text": str, "confidence": float, "bbox": [x1,y1,x2,y2]}]
    """
    merged = []
    used = set()

    all_items = [(eng_idx, item)
                 for eng_idx, engine in enumerate(results)
                 for item in engine]

    for i, (eng_i, item_i) in enumerate(all_items):
        if i in used:
            continue

        group = [(i, item_i)]
        used.add(i)

        for j, (eng_j, item_j) in enumerate(all_items):
            if j in used:
                continue
            if bbox_overlap(item_i["bbox"], item_j["bbox"]) > 0.5:
                group.append((j, item_j))
                used.add(j)

        best = max(group, key=lambda x: x[1]["confidence"])
        merged.append(best[1])

    return merged

def bbox_overlap(b1, b2) -> float:
    """Calculate IoU between two [x1,y1,x2,y2] boxes."""
    x1, y1 = max(b1[0], b2[0]), max(b1[1], b2[1])
    x2, y2 = min(b1[2], b2[2]), min(b1[3], b2[3])
    inter = max(0, x2-x1) * max(0, y2-y1)
    a1 = (b1[2]-b1[0]) * (b1[3]-b1[1])
    a2 = (b2[2]-b2[0]) * (b2[3]-b2[1])
    return inter / (a1 + a2 - inter) if (a1+a2-inter) > 0 else 0
```

### Pipeline Composition

```python
from paddleocr import PaddleOCR
from transformers import TrOCRProcessor, VisionEncoderDecoderModel
from PIL import Image

paddle = PaddleOCR(use_angle_cls=True, lang='en')
processor = TrOCRProcessor.from_pretrained("microsoft/trocr-large-printed")
trocr = VisionEncoderDecoderModel.from_pretrained("microsoft/trocr-large-printed")

def hybrid_pipeline(image_path: str) -> list[dict]:
    """PaddleOCR detection + TrOCR recognition."""
    img = Image.open(image_path)

    # Detection with PaddleOCR
    det_result = paddle.ocr(image_path, rec=False)

    results = []
    for bbox in det_result[0]:
        x_coords = [p[0] for p in bbox]
        y_coords = [p[1] for p in bbox]
        crop = img.crop((
            min(x_coords), min(y_coords),
            max(x_coords), max(y_coords)
        ))

        # Recognition with TrOCR
        pixels = processor(images=crop, return_tensors="pt").pixel_values
        ids = trocr.generate(pixels)
        text = processor.batch_decode(ids, skip_special_tokens=True)[0]

        results.append({"text": text, "bbox": bbox})
    return results
```

## Best Practices

### When to Use Ensemble OCR
- When single-engine accuracy is insufficient for critical documents
- When documents have mixed quality (some pages degraded)
- When processing diverse document types with no single best engine
- When the cost of OCR errors exceeds the cost of extra compute

### When NOT to Use Ensemble OCR
- When a single engine already achieves 99%+ accuracy
- When latency is critical (real-time processing)
- When compute budget is constrained
- For simple, clean documents where any engine works well

### Implementation Tips
- Start with 2 engines before adding more (diminishing returns)
- Pipeline composition often beats parallel voting
- VLM verification as a final pass is cost-effective for high-value documents
- Monitor per-engine accuracy to detect and remove underperformers

## See Also

- [Document OCR](document-ocr.md) for single-engine pipeline guidance
- [Best for Documents](../comparisons/best-for-documents.md) for choosing a primary engine
- [Monitoring and Quality](../deployment/monitoring-and-quality.md) for tracking performance
- [CER and WER](../benchmarks-and-evaluation/metrics/cer-wer.md) for measuring improvement
