# Stroke Analysis

> Decomposing handwritten characters into structural primitives for recognition.

| | |
|---|---|
| **Type** | Feature extraction technique |
| **Era** | 1960s–present |
| **Key Concept** | Characters as compositions of strokes |
| **Application** | Character recognition, writer identification |

---

## Overview

Stroke analysis treats handwritten characters as compositions of primitive strokes — lines, curves, loops, and junctions. By extracting and analyzing these structural primitives, recognition systems can describe characters in terms of their constituent parts rather than raw pixels.

This approach mirrors how humans perceive and write characters: as sequences of distinct strokes combined according to structural rules.

---

## Core Concept

### Characters as Stroke Graphs

```
Letter 'A':
    /\      Two ascending strokes meeting at apex
   /  \
  /----\    One horizontal crossing stroke
 /      \

Strokes: [asc-left, asc-right, horizontal]
Relations: [meet-at-top, cross-middle]
```

### Stroke Primitives

| Primitive | Symbol | Examples |
|-----------|--------|----------|
| **Vertical line** | \| | l, i, t, f |
| **Horizontal line** | — | t, f, e |
| **Ascending diagonal** | / | v, w, k |
| **Descending diagonal** | \\ | v, w, x |
| **Curve (open)** | ⌒ | c, s, n |
| **Loop (closed)** | ○ | o, a, d, b |
| **Dot** | • | i, j |

---

## Stroke Extraction

### From Offline Images

```
Binary Image
    ↓
Skeletonization (thinning)
    ↓
Skeleton Graph
    ↓
Junction Detection
    ↓
Stroke Segmentation
    ↓
Stroke Classification
```

### Skeletonization

Reduce character to 1-pixel-wide skeleton:

```
Original:       Skeleton:
███████          │
██   ██          │
██   ██    →     │
███████          ├──
██   ██          │
██   ██          │
```

**Algorithms:**
- Zhang-Suen thinning
- Morphological skeleton
- Distance transform medial axis

### Junction Detection

Find where strokes meet:

| Junction Type | Degree | Example |
|---------------|--------|---------|
| **Endpoint** | 1 | Stroke terminus |
| **Continuation** | 2 | Along stroke |
| **T-junction** | 3 | T, t, f |
| **X-junction** | 4 | X, crossings |
| **Star** | 5+ | Complex joins |

---

## Stroke Features

### Geometric Features

| Feature | Description |
|---------|-------------|
| **Length** | Stroke arc length |
| **Orientation** | Primary direction angle |
| **Curvature** | Bend amount (straight → curved) |
| **Start/end position** | Relative to bounding box |
| **Aspect ratio** | Width / height of stroke |

### Relational Features

| Feature | Description |
|---------|-------------|
| **Connectivity** | How strokes connect |
| **Relative position** | Above, below, left, right |
| **Intersection type** | Cross, touch, contain |
| **Sequence** | Order of strokes (online) |

### Statistical Features

| Feature | Description |
|---------|-------------|
| **Stroke count** | Number of primitives |
| **Total length** | Sum of stroke lengths |
| **Directional histogram** | Distribution of orientations |
| **Loop count** | Number of enclosed regions |

---

## Stroke-Based Recognition

### Template Matching

```
Input: stroke description
For each class:
    Compare stroke structure
    Compute similarity score
Return: best matching class
```

### Graph Matching

Characters as attributed graphs:
- Nodes: strokes
- Edges: relationships
- Attributes: geometric features

**Recognition:** Find best graph match

### Structural Rules

Define characters by rules:
```
'A' :=
    stroke1: ascending, left-to-center
    stroke2: ascending, right-to-center
    stroke3: horizontal, crosses both
    constraint: stroke1 meets stroke2 at top
```

---

## Online Stroke Analysis

### Pen-Down Segmentation

Natural stroke boundaries from pen lifts:

```
Writing "Hi":
Stroke 1: │     (H left vertical)
Stroke 2: ─     (H horizontal)
Stroke 3: │     (H right vertical)
Stroke 4: │     (i vertical)
Stroke 5: •     (i dot)
```

### Stroke Sequence

Order matters in online recognition:
```
'o' written clockwise vs counterclockwise
't' cross before or after vertical
```

### Velocity Features

| Feature | Description |
|---------|-------------|
| **Speed profile** | Fast/slow regions |
| **Acceleration** | Speed changes |
| **Pen pressure** | If available |

---

## Challenges

### Segmentation Ambiguity

Where does one stroke end and another begin?

```
Cursive 'e':
    Is this 1 stroke or 2?
    ╭───╮
    │   │
    ╰───╯
```

### Style Variation

Same character, different strokes:
```
'a' printed:  ○   (circle + vertical)
             │

'a' cursive:  ╭╮  (single connected stroke)
              ╰╯
```

### Noise and Artifacts

- Broken strokes from poor scanning
- False junctions from noise
- Missing segments

---

## Applications

### Character Recognition

Describe characters structurally:
```
'8': two stacked loops
'B': vertical + two bumps right
'D': vertical + one large curve right
```

### Writer Identification

Stroke patterns are writer-specific:
- Stroke order preferences
- Typical curvatures
- Junction formations

### Signature Verification

Analyze stroke sequence and dynamics:
- Stroke count
- Order consistency
- Timing patterns

---

## Historical Systems

| System | Year | Approach |
|--------|------|----------|
| **Ledeen** | 1960s | Early stroke grammar |
| **Sayre** | 1973 | Stroke-based cursive OCR |
| **Suen et al.** | 1980s | Structural/statistical hybrid |
| **Simon** | 1990s | Elastic stroke matching |

---

## Comparison with Other Methods

| Aspect | Stroke Analysis | Zoning | Neural Network |
|--------|-----------------|--------|----------------|
| Interpretability | High | Medium | Low |
| Robustness | Medium | Medium | High |
| Complexity | High | Low | High |
| Data needs | Low | Low | High |
| Accuracy | Medium | Medium | High |

---

## Modern Relevance

Stroke analysis concepts persist in:

1. **Data augmentation** — Generate stroke-based variations
2. **Attention mechanisms** — Neural nets learn stroke-like features
3. **Explainability** — Interpret what neural networks learn
4. **Synthetic data** — Generate training data from stroke models

---

## See Also

- [Classical Handwriting Overview](overview.md) — Context
- [Elastic Matching](elastic-matching.md) — DTW for strokes
- [Zoning Features](zoning-features.md) — Alternative approach
- [Feature-Based OCR](../feature-based/overview.md) — Related techniques
