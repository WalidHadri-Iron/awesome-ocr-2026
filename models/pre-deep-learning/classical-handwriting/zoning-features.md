# Zoning Features

> Grid-based feature extraction that divides characters into zones and computes local statistics.

| | |
|---|---|
| **Type** | Feature extraction technique |
| **Era** | 1970s–present |
| **Complexity** | Low |
| **Still Used** | Yes, in preprocessing and hybrid systems |

---

## Overview

Zoning is one of the simplest and most widely used feature extraction methods for handwriting and character recognition. The character image is divided into a grid of zones (cells), and features are computed from each zone. This creates a fixed-length feature vector regardless of character size.

Despite its simplicity, zoning remains effective and is still used in modern systems as a baseline or complementary feature.

---

## How It Works

### Basic Algorithm

```
1. Normalize character image to fixed size (e.g., 32×32)
2. Divide into N×M grid of zones
3. For each zone, compute features:
   - Pixel density (% black pixels)
   - Directional features
   - Gradient features
4. Concatenate into feature vector
```

### Visual Example

```
┌───┬───┬───┬───┐
│ 1 │ 2 │ 3 │ 4 │    4×4 zoning grid
├───┼───┼───┼───┤
│ 5 │ 6 │ 7 │ 8 │    Character 'A' overlaid
├───┼───┼───┼───┤
│ 9 │10 │11 │12 │    Each zone: compute density
├───┼───┼───┼───┤
│13 │14 │15 │16 │    Result: 16-dim vector
└───┴───┴───┴───┘
```

---

## Zone Features

### Pixel Density

Most common feature — proportion of foreground pixels:

```
density(zone) = black_pixels / total_pixels
```

**Example for 'A' in 4×4 grid:**
```
[0.1, 0.3, 0.3, 0.1,   # top row (apex of A)
 0.2, 0.5, 0.5, 0.2,   # upper middle (sides)
 0.3, 0.8, 0.8, 0.3,   # lower middle (crossbar)
 0.4, 0.1, 0.1, 0.4]   # bottom (legs)
```

### Directional Features

Count pixels by gradient direction in each zone:

| Direction | Description |
|-----------|-------------|
| Horizontal | — strokes |
| Vertical | \| strokes |
| Diagonal / | / strokes |
| Diagonal \\ | \\ strokes |

**Feature vector per zone:** [horiz, vert, diag1, diag2]

### Transition Features

Count foreground-background transitions:

```
Horizontal transitions: 0→1 and 1→0 in rows
Vertical transitions: 0→1 and 1→0 in columns
```

### Moment Features

Statistical moments within each zone:

| Moment | Description |
|--------|-------------|
| Centroid | Center of mass (x, y) |
| Variance | Spread of pixels |
| Skewness | Asymmetry |

---

## Grid Configurations

| Grid | Features | Use Case |
|------|----------|----------|
| **4×4** | 16 | Simple characters |
| **5×5** | 25 | Balanced |
| **8×8** | 64 | Detailed |
| **Variable** | Depends | Different zones sizes |

### Overlapping Zones

Improve robustness with overlapping grids:

```
┌─────────┐
│  ┌───┐  │
│  │   │  │  50% overlap
│  └───┘  │
└─────────┘
```

### Hierarchical Zoning

Multiple scales:

```
Level 1: 2×2 grid (4 features)
Level 2: 4×4 grid (16 features)
Level 3: 8×8 grid (64 features)
Total: 84 features
```

---

## Implementation

### Preprocessing

Before zoning:

1. **Binarization** — Convert to black/white
2. **Size normalization** — Scale to fixed dimensions
3. **Centering** — Align centroid to center
4. **Slant correction** — Normalize writing angle

### Python Example

```python
import numpy as np

def extract_zoning_features(image, grid_size=(4, 4)):
    """Extract pixel density features from zones."""
    h, w = image.shape
    zone_h = h // grid_size[0]
    zone_w = w // grid_size[1]

    features = []
    for i in range(grid_size[0]):
        for j in range(grid_size[1]):
            zone = image[i*zone_h:(i+1)*zone_h,
                        j*zone_w:(j+1)*zone_w]
            density = np.mean(zone > 0)
            features.append(density)

    return np.array(features)
```

---

## Strengths

- **Simple to implement** — Straightforward computation
- **Fast** — O(pixels) complexity
- **Fixed-length output** — Works with standard classifiers
- **Translation invariant** — After normalization
- **Interpretable** — Features have clear meaning
- **Robust baseline** — Often competitive

---

## Weaknesses

- **Loss of detail** — Coarse representation
- **Sensitive to segmentation** — Requires accurate character isolation
- **Grid artifacts** — Features depend on grid alignment
- **Limited discrimination** — Similar characters may have similar features
- **No stroke information** — Loses connectivity

---

## Improving Zoning

### Multi-resolution

Combine features at different scales:
```
features = concat(
    zoning_4x4(image),
    zoning_8x8(image),
    zoning_16x16(image)
)
```

### Directional Zoning

Separate features by stroke direction:
```
For each zone:
    features = [density, horiz, vert, diag45, diag135]
```

### Weighted Zones

Give more importance to discriminative regions:
```
Central zones: weight = 1.5
Edge zones: weight = 0.8
```

---

## Classification

Zoning features work with various classifiers:

| Classifier | Performance | Notes |
|------------|-------------|-------|
| **k-NN** | Good | Simple, no training |
| **SVM** | Better | With RBF kernel |
| **MLP** | Better | Small network |
| **Random Forest** | Good | Handles feature interactions |

---

## Historical Results

Zoning-based systems achieved:

| Dataset | Grid | Accuracy | Year |
|---------|------|----------|------|
| MNIST | 7×7 + features | ~97% | 1990s |
| USPS | 4×4 density | ~90% | 1990s |
| Handwriting | Combined | ~80% | 2000s |

*Modern deep learning exceeds 99% on these datasets.*

---

## Modern Usage

Zoning remains relevant:

1. **Baseline comparison** — Simple benchmark
2. **Feature augmentation** — Combine with learned features
3. **Embedded systems** — When compute is limited
4. **Preprocessing** — Coarse character classification before detailed analysis

---

## See Also

- [Classical Handwriting Overview](overview.md) — Context
- [Elastic Matching](elastic-matching.md) — Alternative approach
- [Stroke Analysis](stroke-analysis.md) — Structural features
- [Feature-Based OCR](../feature-based/overview.md) — Related techniques
