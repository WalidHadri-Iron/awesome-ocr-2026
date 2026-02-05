# Classical Layout Analysis

> Document structure analysis before deep learning — segmenting pages into text blocks, columns, and reading order.

Layout analysis is the critical preprocessing step that determines document structure before OCR. Classical methods (1980s–2015) used geometric algorithms and heuristics to segment pages into regions, detect columns, identify tables, and establish reading order.

---

## Why Layout Analysis Matters

Without layout analysis, OCR produces jumbled text:

```
Multi-column document:

┌─────────────┬─────────────┐
│ Column A    │ Column B    │
│ Line 1      │ Line 1      │
│ Line 2      │ Line 2      │
│ Line 3      │ Line 3      │
└─────────────┴─────────────┘

Without layout: "Column A Column B Line 1 Line 1 Line 2..."
With layout:    "Column A Line 1 Line 2 Line 3 Column B Line 1..."
```

---

## The Layout Analysis Problem

### Tasks

| Task | Description |
|------|-------------|
| **Page segmentation** | Separate text from images, graphics |
| **Column detection** | Identify multi-column layouts |
| **Block detection** | Find paragraphs, headers, captions |
| **Line segmentation** | Extract individual text lines |
| **Reading order** | Determine correct sequence |
| **Table detection** | Identify tabular structures |

### Challenges

- Complex layouts (newspapers, magazines, journals)
- Mixed content (text, images, figures, tables)
- Variable spacing and fonts
- Skewed or rotated documents
- Noise and artifacts

---

## Classical Approaches

### Top-Down Methods

Start with whole page, recursively split:

```
Page
├── Column 1
│   ├── Block 1 (title)
│   ├── Block 2 (paragraph)
│   └── Block 3 (paragraph)
└── Column 2
    ├── Block 1 (figure)
    └── Block 2 (caption)
```

**Examples:** XY-Cut, Projection profiles

### Bottom-Up Methods

Start with primitives (connected components), merge:

```
Characters → Words → Lines → Blocks → Columns → Page
```

**Examples:** Docstrum, RLSA

### Hybrid Methods

Combine both approaches for robustness.

---

## Key Algorithms

| Algorithm | Type | Best For |
|-----------|------|----------|
| [XY-Cut](xy-cut.md) | Top-down | Manhattan layouts |
| [Projection Profiles](projection-profiles.md) | Top-down | Simple documents |
| [RLSA](rlsa.md) | Bottom-up | Text/non-text separation |
| [Docstrum](docstrum.md) | Bottom-up | Skewed documents |
| [Voronoi](voronoi.md) | Bottom-up | Complex layouts |

---

## Pipeline

### Typical Processing Flow

```
Input Image
    ↓
Preprocessing
    ├── Binarization
    ├── Noise removal
    └── Deskewing
    ↓
Connected Component Analysis
    ↓
Layout Analysis
    ├── Region segmentation
    ├── Classification (text/image/table)
    └── Reading order
    ↓
For each text region:
    ├── Line segmentation
    ├── Word segmentation
    └── OCR
    ↓
Output (structured text)
```

---

## Page Segmentation

### Region Types

| Type | Description | Treatment |
|------|-------------|-----------|
| **Text** | Paragraphs, titles | → OCR |
| **Image** | Photos, graphics | → Skip or caption |
| **Table** | Tabular data | → Table extraction |
| **Figure** | Charts, diagrams | → Skip or caption |
| **Noise** | Artifacts | → Remove |

### Classification Features

- Density of black pixels
- Aspect ratio
- Connected component statistics
- Texture features

---

## Multi-Column Detection

### Whitespace Analysis

Find vertical gutters (column separators):

```
Page:
█████   █████   █████
█████   █████   █████
█████   █████   █████
      ↑       ↑
   gutters detected
```

### Projection Profile Method

Sum pixels per column → valleys indicate gutters:

```
Profile:  ▄▄▄▄▄▁▁▄▄▄▄▄▁▁▄▄▄▄▄
               ↑       ↑
           valleys = gutters
```

---

## Line Segmentation

### Horizontal Projection

```
Text block:
████████████████
████████████████
                  ← gap
████████████████
████████████████
```

Profile valleys indicate line boundaries.

### Connected Component Grouping

Group components with similar y-coordinates:

```
Components: ●●● ●●● ●●●
           ●●● ●●● ●●●

Lines:     [● ● ●  ● ● ●  ● ● ●]  Line 1
           [● ● ●  ● ● ●  ● ● ●]  Line 2
```

---

## Reading Order

### Rules-Based

- Left-to-right, top-to-bottom (Western)
- Right-to-left (Arabic, Hebrew)
- Column-first or row-first

### Graph-Based

Build adjacency graph, topological sort:

```
Block A → Block B → Block C
    ↓
Block D → Block E
```

---

## Evaluation Metrics

| Metric | Description |
|--------|-------------|
| **Pixel accuracy** | % pixels correctly classified |
| **Region F1** | Precision/recall of region detection |
| **Reading order** | Kendall's tau correlation |
| **mAP** | Mean average precision for detection |

---

## Historical Development

| Year | Milestone |
|------|-----------|
| 1982 | Projection profiles for segmentation |
| 1986 | XY-Cut algorithm |
| 1987 | RLSA introduced |
| 1993 | Docstrum algorithm |
| 1998 | Voronoi-based segmentation |
| 2000s | Hybrid methods mature |
| 2015+ | Deep learning methods emerge |

---

## Transition to Deep Learning

Classical methods were replaced because:

1. **End-to-end learning** — No hand-tuned thresholds
2. **Better generalization** — Learn from diverse layouts
3. **Semantic understanding** — Classify by content, not just geometry
4. **Robustness** — Handle noise and degradation

Modern alternatives:
- **LayoutLM** — Transformer for document understanding
- **YOLO-based** — Object detection for regions
- **Mask R-CNN** — Instance segmentation

---

## Further Reading

- [Layout, Structure, and KIE](../../../docs/06-layout-structure-and-kie.md) — Comprehensive guide
- [How OCR Works](../../../docs/02-how-ocr-works.md) — Pipeline context
