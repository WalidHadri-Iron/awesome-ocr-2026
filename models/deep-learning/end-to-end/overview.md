# End-to-End OCR

> Joint detection and recognition in a unified system — complete OCR pipelines that handle full documents from raw image to structured text output.

| | |
|---|---|
| **Type** | Full OCR systems |
| **Scope** | Detection + recognition + layout (+ more) |
| **Key Trend** | Unified models replacing separate pipelines |
| **Target** | Production-ready document understanding |

---

## Overview

End-to-end OCR systems integrate text detection, recognition, and often layout analysis into a cohesive pipeline or unified model. Rather than treating detection and recognition as independent problems, these systems optimize the full workflow from raw image input to structured text output.

There are two main approaches:

1. **Pipeline systems** — Separate but tightly integrated detection + recognition modules (PaddleOCR, Surya)
2. **Truly unified models** — Single model that jointly performs detection and recognition (ABCNet, GLASS)

---

## Architecture Approaches

### 1. Pipeline (Modular)

```
Input Image / PDF
      ↓
┌─────────────────────┐
│  Preprocessing       │
│  • PDF rendering     │
│  • Deskew/denoise    │
└─────────────────────┘
      ↓
┌─────────────────────┐
│  Layout Analysis     │
│  • Region detection  │
│  • Type classification│
│  (text, table, image)│
└─────────────────────┘
      ↓
┌─────────────────────┐
│  Text Detection      │
│  • DBNet / CRAFT     │
│  • Line-level boxes  │
└─────────────────────┘
      ↓
┌─────────────────────┐
│  Text Recognition    │
│  • CRNN / SVTR / etc│
│  • Per-line output   │
└─────────────────────┘
      ↓
┌─────────────────────┐
│  Post-processing     │
│  • Reading order     │
│  • Line merging      │
│  • Table structure   │
└─────────────────────┘
      ↓
Structured Output
```

### 2. Unified (Joint)

```
Input Image
      ↓
┌──────────────────────────┐
│  Shared Backbone          │
│  (CNN / Transformer)      │
└──────────────────────────┘
      ↓
┌──────────┬───────────────┐
│ Detection│ Recognition   │
│ Branch   │ Branch        │
│          │               │
│ Bboxes ──→ RoI features │
│          │      ↓        │
│          │ Text output   │
└──────────┴───────────────┘
      ↓
Joint Output: (bbox, text) pairs
```

---

## Pipeline vs Unified

| Aspect | Pipeline | Unified |
|--------|----------|---------|
| **Modularity** | High (swap components) | Low (single model) |
| **Training** | Train separately | Joint training |
| **Error propagation** | Detection errors cascade | Shared features help |
| **Speed** | Two forward passes | One forward pass |
| **Flexibility** | Mix best models | Fixed architecture |
| **Production use** | More common | Less mature |
| **Maintenance** | Update parts independently | Update whole model |

---

## Key Components

### Text Detection Methods

| Method | Type | Key Feature |
|--------|------|-------------|
| **DBNet** | Segmentation | Differentiable binarization |
| **CRAFT** | Character affinity | Character-level detection |
| **EAST** | Regression | Fast, simple |
| **PSENet** | Segmentation | Progressive expansion |
| **FCENet** | Contour | Fourier-based |

### Text Recognition Methods

| Method | Type | Best For |
|--------|------|---------|
| **CRNN + CTC** | CNN-RNN | Fast, simple |
| **SVTR** | Transformer | Balanced accuracy/speed |
| **PARSeq** | Permuted AR | High accuracy |
| **TrOCR** | ViT + GPT | Best accuracy |

### Layout Analysis

| Method | Approach | Output |
|--------|----------|--------|
| **LayoutLMv3** | Transformer | Semantic regions |
| **YOLO-based** | Detection | Region boxes |
| **DocTR layout** | Segmentation | Page structure |
| **Surya layout** | Custom | Lines + order |

---

## Full System Features

### Beyond Basic OCR

Modern end-to-end systems handle:

| Feature | Description | Systems |
|---------|-------------|---------|
| **Table recognition** | HTML table output | PaddleOCR, Surya |
| **Layout analysis** | Region types | PaddleOCR, Surya |
| **Reading order** | Logical text flow | Surya |
| **Formula detection** | Math equations | Surya, Nougat |
| **KIE** | Key info extraction | PaddleOCR |
| **Multi-page** | PDF processing | Surya, docTR |

---

## Advantages

1. **Complete solution** — Single tool for full OCR workflow
2. **Optimized pipeline** — Components tuned to work together
3. **Joint optimization** — Detection quality improves recognition
4. **Practical** — Ready for production use
5. **Feature-rich** — Layout, tables, reading order

---

## Limitations

1. **Complexity** — More moving parts than recognition-only
2. **Speed** — Full pipeline slower than detection or recognition alone
3. **Error cascade** — Detection mistakes affect recognition
4. **Customization** — Harder to swap individual components in unified models
5. **Domain specificity** — May need retraining for new document types

---

## Models

| Model | Type | Notes |
|-------|------|-------|
| [Surya](surya.md) | Pipeline | Document-focused, reading order |
| [PP-OCRv4/v5](ppocrv4-5.md) | Pipeline | Production-optimized |

---

## See Also

- [CNN-LSTM-CTC](../cnn-lstm-ctc/overview.md) — Recognition component
- [CNN-Attention](../cnn-attention/overview.md) — Recognition architecture
- [Transformer-Based](../transformer-based/overview.md) — Modern recognition
