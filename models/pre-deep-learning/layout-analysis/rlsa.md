# RLSA

> Run-Length Smoothing Algorithm — connecting nearby pixels to form text blocks.

| | |
|---|---|
| **Type** | Layout analysis algorithm |
| **Year** | 1987 |
| **Authors** | Wong, Casey, and Wahl |
| **Approach** | Bottom-up, morphological |
| **Best For** | Text/non-text separation |

---

## Overview

Run-Length Smoothing Algorithm (RLSA) is a morphological technique that connects nearby black pixels by filling short white runs. By applying RLSA horizontally and vertically with different thresholds, text characters merge into word blocks, then line blocks, enabling document segmentation.

RLSA is simple, fast, and effective for separating text from graphics in document images.

---

## Algorithm

### Core Operation

Fill white runs shorter than threshold C:

```
Input:   █░░█░░░░█░█░░░█
                      ↑ run length = 3
                    ↑ run length = 4
                  ↑ run length = 1

If C = 3:
Output:  █████░░░███████
         ↑↑↑     ↑↑↑↑↑↑↑
         filled  filled
```

### Pseudocode

```python
def rlsa_horizontal(image, threshold):
    """Apply RLSA horizontally."""
    result = image.copy()

    for row in range(image.height):
        run_start = None
        for col in range(image.width):
            if image[row, col] == BLACK:
                if run_start is not None:
                    run_length = col - run_start - 1
                    if run_length <= threshold:
                        # Fill the gap
                        result[row, run_start+1:col] = BLACK
                run_start = col

    return result
```

---

## Document Segmentation Pipeline

### Standard RLSA Segmentation

```
Input Image (binarized)
    ↓
Horizontal RLSA (C_h ≈ 30)
    → Characters merge into words
    ↓
Vertical RLSA (C_v ≈ 30)
    → Words merge into lines
    ↓
AND operation (H_RLSA ∧ V_RLSA)
    → Text blocks identified
    ↓
Connected Component Analysis
    ↓
Block Classification
    ↓
Output: Segmented regions
```

### Threshold Selection

| Threshold | Effect |
|-----------|--------|
| **C_h (horizontal)** | Merges characters → words |
| **C_v (vertical)** | Merges lines → paragraphs |

**Rule of thumb:**
- C_h ≈ average character width × 3
- C_v ≈ average line height × 0.5

---

## Visual Example

### Step 1: Original Binary Image

```
█ ░ █ █ ░ █   ░   █ █ ░ █ █
█ ░ █ █ ░ █   ░   █ █ ░ █ █

█ ░ █ █ ░ █   ░   █ █ ░ █ █
█ ░ █ █ ░ █   ░   █ █ ░ █ █
```

### Step 2: Horizontal RLSA

```
████████████   ░   ██████████
████████████   ░   ██████████

████████████   ░   ██████████
████████████   ░   ██████████
```

### Step 3: Vertical RLSA

```
█ ░ █ █ ░ █   ░   █ █ ░ █ █
█ ░ █ █ ░ █   ░   █ █ ░ █ █
█ ░ █ █ ░ █   ░   █ █ ░ █ █
█ ░ █ █ ░ █   ░   █ █ ░ █ █
```

### Step 4: AND Operation

```
████████████   ░   ██████████
████████████   ░   ██████████
████████████   ░   ██████████
████████████   ░   ██████████
```

### Step 5: Connected Components

```
┌────────────┐   ┌──────────┐
│  Block 1   │   │  Block 2 │
│            │   │          │
└────────────┘   └──────────┘
```

---

## Text/Non-Text Separation

RLSA effectively separates text from graphics:

### Text Regions

- Characters close together → merge with small C
- Regular spacing
- Line structure preserved

### Graphic Regions

- Large solid areas → not affected by RLSA
- Irregular structure
- Different density

### Classification

After RLSA, classify blocks by:
- Aspect ratio
- Density
- Size
- Regularity

---

## Parameter Tuning

### Adaptive Thresholds

Estimate from document statistics:

```python
def estimate_thresholds(image):
    # Find connected components
    components = find_components(image)

    # Estimate character size
    widths = [c.width for c in components if is_character_sized(c)]
    avg_width = median(widths)

    # Set thresholds
    C_h = avg_width * 3  # horizontal
    C_v = avg_width * 0.5  # vertical

    return C_h, C_v
```

### Multi-Resolution

Apply RLSA at different thresholds:

```
C_h = 10: word-level
C_h = 30: line-level
C_h = 100: paragraph-level
```

---

## Strengths

- **Simple** — Easy to implement
- **Fast** — O(n) where n = pixels
- **Effective** — Good text/graphic separation
- **No training** — Rule-based
- **Parallelizable** — Rows/columns independent

---

## Weaknesses

- **Threshold sensitive** — Requires tuning
- **Font-size dependent** — Different documents need different C
- **Fails on touching text** — Text touching graphics
- **Doesn't preserve structure** — Loses character boundaries
- **Noise sensitive** — Artifacts cause false merging

### Failure Cases

```
Large character spacing:
█ ░ ░ ░ ░ █ ░ ░ ░ ░ █
       ↑
  If gap > C, no merge

Touching graphics:
████████
██text██
████████
   ↑
Text merged with graphic
```

---

## Variants

### Constrained RLSA

Add constraints:
- Maximum fill length
- Density requirements
- Direction consistency

### Iterative RLSA

Apply multiple passes with increasing thresholds:

```
Pass 1: C = 5  → character groups
Pass 2: C = 15 → words
Pass 3: C = 40 → lines
```

### Weighted RLSA

Weight fills by local density:

```
if local_density > threshold:
    C_effective = C * density_factor
```

---

## Implementation

### Efficient Implementation

```python
import numpy as np

def rlsa(image, threshold, horizontal=True):
    """Apply RLSA to binary image."""
    result = image.copy()

    if horizontal:
        for i in range(image.shape[0]):
            result[i, :] = rlsa_1d(image[i, :], threshold)
    else:
        for j in range(image.shape[1]):
            result[:, j] = rlsa_1d(image[:, j], threshold)

    return result

def rlsa_1d(line, threshold):
    """Apply RLSA to 1D array."""
    result = line.copy()
    last_black = -threshold - 1

    for i, pixel in enumerate(line):
        if pixel == 1:  # BLACK
            if i - last_black - 1 <= threshold:
                result[last_black+1:i] = 1
            last_black = i

    return result
```

---

## Applications

| Application | Notes |
|-------------|-------|
| **Document segmentation** | Primary use case |
| **Text detection** | Find text regions |
| **OCR preprocessing** | Before recognition |
| **Table detection** | Identify table cells |

---

## Historical Context

RLSA was foundational for:

1. **Document image analysis** — Standard preprocessing
2. **Run-length operations** — Influenced later methods
3. **Text extraction** — Basis for many systems
4. **OCR pipelines** — Common component

---

## See Also

- [Layout Analysis Overview](overview.md) — Context
- [XY-Cut](xy-cut.md) — Alternative approach
- [Projection Profiles](projection-profiles.md) — Related technique
