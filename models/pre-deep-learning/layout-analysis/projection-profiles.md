# Projection Profiles

> Analyzing pixel distributions along horizontal and vertical axes for document segmentation.

| | |
|---|---|
| **Type** | Feature extraction / analysis technique |
| **Year** | 1982+ |
| **Approach** | Statistical, top-down |
| **Best For** | Line segmentation, column detection |

---

## Overview

Projection profile analysis is a fundamental technique in document image analysis. By summing pixel values along rows (horizontal projection) or columns (vertical projection), we create 1D profiles that reveal document structure — text lines appear as peaks, whitespace as valleys.

Despite its simplicity, projection analysis remains widely used for line segmentation and as a component in more sophisticated layout algorithms.

---

## Types of Projections

### Horizontal Projection

Sum pixels per row → reveals line structure:

```
Document:          Profile:
████████████      ▓▓▓▓▓▓▓▓
████████████      ▓▓▓▓▓▓▓▓
                  ░░░░░░░░  ← gap (line boundary)
████████████      ▓▓▓▓▓▓▓▓
████████████      ▓▓▓▓▓▓▓▓
```

### Vertical Projection

Sum pixels per column → reveals word/column boundaries:

```
Document:
█░██░██░██░███░██░██
█░██░██░██░███░██░██
█░██░██░██░███░██░██

Profile:
▄░▄▄░▄▄░▄▄░▄▄▄░▄▄░▄▄
 ↑  ↑  ↑  ↑   ↑  ↑
 word boundaries
```

---

## Algorithm

### Computing Profiles

```python
import numpy as np

def horizontal_projection(image):
    """Sum pixels per row."""
    return np.sum(image, axis=1)

def vertical_projection(image):
    """Sum pixels per column."""
    return np.sum(image, axis=0)
```

### Finding Boundaries

```python
def find_valleys(profile, threshold=0.1):
    """Find valleys (gaps) in profile."""
    max_val = np.max(profile)
    valleys = []

    in_valley = False
    valley_start = 0

    for i, val in enumerate(profile):
        if val < max_val * threshold:
            if not in_valley:
                valley_start = i
                in_valley = True
        else:
            if in_valley:
                valleys.append((valley_start, i))
                in_valley = False

    return valleys
```

---

## Applications

### Line Segmentation

```
1. Compute horizontal projection
2. Find valleys (rows with few/no pixels)
3. Each region between valleys = text line
```

```
Profile:
████████████    Line 1
██████████
                ← valley (line boundary)
██████████████  Line 2
████████████
                ← valley
████████████    Line 3
```

### Word Segmentation

```
1. For each line, compute vertical projection
2. Find valleys (columns with few pixels)
3. Each region between valleys = word
```

### Column Detection

```
1. Compute vertical projection of entire page
2. Deep, wide valleys = column gutters
3. Split page at gutters
```

### Skew Detection

```
1. Compute horizontal projection at various angles
2. Find angle with sharpest peaks/valleys
3. That angle = document skew
```

---

## Profile Analysis

### Peak Detection

Find text lines by detecting peaks:

```python
def find_peaks(profile, min_height, min_distance):
    """Find peaks in profile."""
    peaks = []
    for i in range(1, len(profile) - 1):
        if (profile[i] > profile[i-1] and
            profile[i] > profile[i+1] and
            profile[i] > min_height):
            if not peaks or i - peaks[-1] > min_distance:
                peaks.append(i)
    return peaks
```

### Valley Detection

Find boundaries by detecting valleys:

| Valley Property | Meaning |
|-----------------|---------|
| **Depth** | How low (whitespace amount) |
| **Width** | How wide (gap size) |
| **Position** | Location in profile |

### Adaptive Thresholding

Adjust thresholds based on document:

```python
def adaptive_threshold(profile):
    mean = np.mean(profile)
    std = np.std(profile)
    return mean - std  # valleys below this
```

---

## Preprocessing

### Smoothing

Reduce noise with moving average:

```python
def smooth_profile(profile, window=5):
    kernel = np.ones(window) / window
    return np.convolve(profile, kernel, mode='same')
```

### Normalization

Normalize for comparison:

```python
def normalize_profile(profile):
    return (profile - np.min(profile)) / (np.max(profile) - np.min(profile))
```

---

## Strengths

- **Simple** — Easy to compute and understand
- **Fast** — O(n) complexity
- **Effective** — Works well for clean documents
- **No training** — Pure signal processing
- **Foundation** — Building block for other methods

---

## Weaknesses

- **Noise sensitive** — Artifacts create false valleys
- **Global analysis** — Misses local variations
- **Assumes alignment** — Fails on skewed documents
- **Limited to Manhattan** — Struggles with complex layouts
- **No semantics** — Purely geometric

### Failure Cases

```
Touching lines:
████████████
██████████████  ← overlapping descenders/ascenders
████████████

→ No clear valley

Variable spacing:
████████        ████████
   ████            ████

→ Inconsistent profile
```

---

## Integration with Other Methods

### XY-Cut

Projection profiles guide cut decisions:

```
1. Compute horizontal projection
2. Find deepest valley → horizontal cut
3. Compute vertical projections of sub-regions
4. Find deepest valley → vertical cut
5. Recurse
```

### RLSA

Pre-process with RLSA, then analyze:

```
1. Apply RLSA to connect text
2. Compute projections on smoothed image
3. Clearer valleys for segmentation
```

### Baseline Detection

Within lines, find baseline:

```
1. Horizontal projection of line image
2. Peaks near bottom = baseline
```

---

## Advanced Techniques

### Multi-Resolution

Analyze at different scales:

```
Full resolution: Character details
1/2 resolution:  Word structure
1/4 resolution:  Line structure
1/8 resolution:  Block structure
```

### Derivative Analysis

First derivative reveals transitions:

```python
def profile_derivative(profile):
    return np.diff(profile)
```

Peaks in derivative = sharp transitions

### Run-Length Analysis

Instead of sum, analyze black/white runs:

```
Row: █░██░████░███░
Runs: [(B,1), (W,1), (B,2), (W,1), (B,4), ...]
```

---

## Historical Significance

Projection profiles established:

1. **1D reduction** — Simplify 2D analysis
2. **Statistical approach** — Data-driven segmentation
3. **Building block** — Foundation for layout analysis
4. **Standard preprocessing** — Still used today

---

## See Also

- [Layout Analysis Overview](overview.md) — Context
- [XY-Cut](xy-cut.md) — Uses projection profiles
- [RLSA](rlsa.md) — Complementary technique
