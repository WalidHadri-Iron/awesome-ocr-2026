# Elastic Matching

> Dynamic Time Warping and deformable template matching for handwriting recognition.

| | |
|---|---|
| **Type** | Technique |
| **Era** | 1970s–2010s |
| **Key Algorithm** | Dynamic Time Warping (DTW) |
| **Application** | Online handwriting, signature verification |

---

## Overview

Elastic matching techniques allow comparison of handwritten characters that differ in size, speed, and local deformations. Unlike rigid template matching, elastic methods can stretch, compress, and warp templates to find optimal alignment with input samples.

Dynamic Time Warping (DTW) became the dominant elastic matching algorithm, originally developed for speech recognition and later adapted for handwriting.

---

## The Problem

Handwritten characters vary in:
- **Duration**: Same letter written fast vs. slow
- **Scale**: Large vs. small writing
- **Local timing**: Pauses, speed variations within strokes
- **Deformation**: Similar shapes with local differences

Rigid comparison fails:

```
Template:  ─────────────────
                ↕ poor alignment
Input:     ───────────────────────
           (same letter, different length)
```

---

## Dynamic Time Warping (DTW)

### Core Idea

Find optimal alignment between two sequences by warping time axis:

```
Template:  A ─── B ─── C ─── D ─── E
           │     │╲    │    ╱│     │
           │     │ ╲   │   ╱ │     │
Input:     a ─── b ─── c ─── d ─── e ─── f
```

### Algorithm

Given two sequences X = (x₁, ..., xₙ) and Y = (y₁, ..., yₘ):

```
DTW(X, Y):
    Create matrix D[n+1][m+1]
    D[0][0] = 0
    D[i][0] = ∞ for i > 0
    D[0][j] = ∞ for j > 0

    For i = 1 to n:
        For j = 1 to m:
            cost = distance(xᵢ, yⱼ)
            D[i][j] = cost + min(
                D[i-1][j],    # insertion
                D[i][j-1],    # deletion
                D[i-1][j-1]   # match
            )

    Return D[n][m]
```

### Complexity

- Time: O(n × m)
- Space: O(n × m), reducible to O(min(n, m)) for distance only

### Constraints

Common warping constraints to prevent pathological alignments:

| Constraint | Description |
|------------|-------------|
| **Sakoe-Chiba band** | Limit warping to diagonal band |
| **Itakura parallelogram** | Slope-constrained warping |
| **Step patterns** | Restrict allowed transitions |

---

## Application to Handwriting

### Online Handwriting

Sequences of pen coordinates:
```
X = [(x₁, y₁, t₁), (x₂, y₂, t₂), ...]
```

DTW aligns strokes despite timing differences:
```
Fast writing:     ●──●──●──●
                   ╲  │  ╱
Slow writing:  ●──●──●──●──●──●
```

### Feature Sequences

Extract features at each point:
- Position (x, y)
- Velocity (dx/dt, dy/dt)
- Direction (angle)
- Curvature

### Distance Functions

| Distance | Formula | Use |
|----------|---------|-----|
| **Euclidean** | √(Σ(xᵢ - yᵢ)²) | Position matching |
| **Angular** | |θ₁ - θ₂| | Direction matching |
| **Weighted** | Σwᵢ(xᵢ - yᵢ)² | Feature importance |

---

## Template Matching with DTW

### Recognition Pipeline

```
Input stroke sequence
    ↓
Preprocessing (normalization, resampling)
    ↓
Feature extraction
    ↓
DTW against all templates
    ↓
Select minimum distance template
    ↓
Output: recognized character
```

### Multi-template Approach

Store multiple templates per class to handle variation:
```
Class 'a': [template₁, template₂, template₃, ...]
Distance to class = min(DTW(input, templateᵢ))
```

---

## Deformable Templates

### Beyond DTW

More sophisticated elastic matching:

**Active Shape Models:**
- Statistical model of shape variation
- Point distribution models
- Constrained deformation

**Thin Plate Spline:**
- Smooth spatial warping
- Minimize bending energy
- Used for 2D image alignment

---

## Strengths

- **Handles timing variation** — Natural for online handwriting
- **Intuitive** — Alignment is interpretable
- **No training required** — Just store templates
- **Works with small data** — Few examples per class sufficient
- **Robust to speed variation** — Key for handwriting

---

## Weaknesses

- **Computationally expensive** — O(n²) per comparison
- **Requires good templates** — Quality affects accuracy
- **Limited to sequences** — Not directly applicable to images
- **Sensitive to noise** — Outlier points affect alignment
- **Superseded** — Neural methods achieve better accuracy

---

## Optimizations

### Speed Improvements

| Technique | Speedup | Trade-off |
|-----------|---------|-----------|
| **Lower bounding** | 10-100× | Approximate |
| **Sakoe-Chiba band** | ~n/w | Limits warping |
| **FastDTW** | O(n) | Approximate |
| **GPU parallelization** | 10-50× | Hardware required |

### Lower Bounding

Cheap-to-compute bounds to prune comparisons:
```
If LowerBound(X, Y) > best_so_far:
    Skip DTW computation
```

Common bounds: LB_Kim, LB_Keogh, LB_Improved

---

## Applications

### Signature Verification

DTW for comparing signatures:
```
Enrollment: Store reference signatures
Verification: DTW distance < threshold → Accept
```

### Writer Identification

Match writing style across documents:
```
Extract characteristic strokes
DTW-based similarity computation
Nearest neighbor classification
```

### Gesture Recognition

Recognize hand/finger gestures:
```
Trajectory → DTW → Gesture class
```

---

## Historical Context

| Year | Development |
|------|-------------|
| 1970s | DTW developed for speech recognition |
| 1980s | Applied to online handwriting |
| 1990s | Optimizations (constraints, lower bounds) |
| 2000s | Combined with HMMs |
| 2010s | Superseded by deep learning for most tasks |

---

## Code Example (Conceptual)

```python
def dtw_distance(x, y):
    n, m = len(x), len(y)
    D = [[float('inf')] * (m + 1) for _ in range(n + 1)]
    D[0][0] = 0

    for i in range(1, n + 1):
        for j in range(1, m + 1):
            cost = euclidean(x[i-1], y[j-1])
            D[i][j] = cost + min(D[i-1][j], D[i][j-1], D[i-1][j-1])

    return D[n][m]
```

---

## See Also

- [Classical Handwriting Overview](overview.md) — Context
- [Zoning Features](zoning-features.md) — Alternative approach
- [Stroke Analysis](stroke-analysis.md) — Complementary technique
- [HMM-OCR](../statistical-sequence/hmm-ocr.md) — Often combined with DTW
