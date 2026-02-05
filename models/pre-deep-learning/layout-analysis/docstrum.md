# Docstrum

> Bottom-up layout analysis using nearest-neighbor clustering of connected components.

| | |
|---|---|
| **Type** | Layout analysis algorithm |
| **Year** | 1993 |
| **Author** | Lawrence O'Gorman |
| **Approach** | Bottom-up, clustering |
| **Best For** | Skewed documents, variable spacing |

---

## Overview

Docstrum (Document Spectrum) is a bottom-up page segmentation algorithm that analyzes the spatial relationships between connected components (characters) using nearest-neighbor distances and angles. Unlike projection-based methods, Docstrum can handle arbitrarily oriented text and variable spacing.

The algorithm constructs a "spectrum" of inter-component relationships, enabling robust line detection and text block identification.

---

## Algorithm

### Pipeline

```
Input Image (binarized)
    ↓
Connected Component Extraction
    ↓
K-Nearest Neighbor Analysis
    ↓
Angle Histogram (skew estimation)
    ↓
Distance Histogram (spacing estimation)
    ↓
Line Formation (transitive closure)
    ↓
Block Formation (line grouping)
    ↓
Output: Text blocks with reading order
```

### Step 1: Connected Components

Extract all connected components (characters):

```
Input:    H e l l o   W o r l d
CCs:      ● ● ● ● ●   ● ● ● ● ●
          (each letter = 1 CC)
```

### Step 2: K-Nearest Neighbors

For each CC, find K nearest neighbors (typically K=5):

```
       ●₂
       ↑
●₃ ← ●₀ → ●₁
       ↓
       ●₄
```

Record:
- Distance to each neighbor
- Angle to each neighbor

### Step 3: Angle Histogram

Build histogram of angles between neighboring CCs:

```
Angle histogram:
       ▄
       █
▄      █
█  ▄   █   ▄
█  █   █   █
0° 45° 90° 135° 180°
   ↑
   Peak = text orientation
```

**Dominant angle** = text line direction (skew estimate)

### Step 4: Distance Histogram

Build histogram of within-line distances:

```
Distance histogram:
      ▄
      █
      █  ▄
▄     █  █     ▄
█     █  █     █
0  w  2w 3w  4w
   ↑
   Peak = within-line spacing
```

**First peak** = character spacing
**Second peak** = word spacing

### Step 5: Line Formation

Group CCs into lines using transitive closure:

```
Rule: CCs on same line if:
- Angle within tolerance of dominant angle
- Distance within within-line threshold

Transitive closure:
If A → B (same line) and B → C (same line)
Then A → C (same line)
```

### Step 6: Block Formation

Group parallel lines into blocks:

```
Rule: Lines in same block if:
- Similar orientation
- Appropriate perpendicular distance
- Overlap in parallel direction
```

---

## Key Measurements

### Within-Line Spacing

Distance between adjacent characters on same line:

```
H - e - l - l - o
  ↑   ↑   ↑   ↑
  within-line distances
```

### Between-Line Spacing

Distance between baselines of adjacent lines:

```
Hello World
     ↕ between-line distance
Foo Bar
```

### Orientation Angle

Angle of text lines from horizontal:

```
   /text line
  /
 / ← angle θ
───────────
  horizontal
```

---

## Skew Estimation

Docstrum provides robust skew detection:

```python
def estimate_skew(components, k=5):
    angles = []
    for cc in components:
        neighbors = k_nearest_neighbors(cc, components, k)
        for neighbor in neighbors:
            angle = compute_angle(cc, neighbor)
            angles.append(angle)

    # Build histogram
    hist = histogram(angles, bins=180)

    # Find dominant angle
    skew = bin_center(argmax(hist))
    return skew
```

---

## Strengths

- **Rotation invariant** — Handles arbitrary skew
- **Local analysis** — Works with variable spacing
- **Bottom-up** — Robust to global structure variations
- **Estimates parameters** — Learns spacing/skew from document
- **No thresholds needed** — Self-calibrating

---

## Weaknesses

- **Speed** — O(n²) or O(n log n) with k-d trees
- **Complex documents** — Struggles with figures, tables
- **Mixed fonts** — Different sizes confuse clustering
- **Sparse text** — Needs sufficient components
- **Touching characters** — CCs may merge

---

## Parameter Selection

### K (Number of Neighbors)

| K | Effect |
|---|--------|
| 3-4 | Local, noise-sensitive |
| 5-7 | Balanced (typical choice) |
| 8+ | More global, slower |

### Angle Tolerance

```
tolerance = 0.1 × π  (≈ 20°)
```

### Distance Thresholds

```
within_line = peak1 × 2.5
between_line = peak2 × 1.5
```

---

## Implementation

### Pseudocode

```python
def docstrum(image):
    # Extract connected components
    ccs = find_connected_components(image)

    # K-nearest neighbors
    k = 5
    neighbors = {}
    for cc in ccs:
        neighbors[cc] = k_nearest(cc, ccs, k)

    # Build angle histogram
    angles = []
    for cc, neigh_list in neighbors.items():
        for neigh in neigh_list:
            angles.append(angle_between(cc, neigh))

    dominant_angle = histogram_peak(angles)

    # Build distance histogram
    distances = []
    for cc, neigh_list in neighbors.items():
        for neigh in neigh_list:
            if abs(angle_between(cc, neigh) - dominant_angle) < tolerance:
                distances.append(distance(cc, neigh))

    within_line_thresh = histogram_peak(distances) * 2.5

    # Form lines using transitive closure
    lines = cluster_into_lines(ccs, neighbors,
                               dominant_angle, within_line_thresh)

    # Form blocks
    blocks = cluster_lines_into_blocks(lines)

    return blocks
```

---

## Comparison

| Method | Skew Handling | Speed | Complex Layouts |
|--------|---------------|-------|-----------------|
| **Docstrum** | Excellent | Medium | Medium |
| **XY-Cut** | Poor | Fast | Poor |
| **RLSA** | Poor | Fast | Medium |
| **Voronoi** | Good | Slow | Good |

---

## Applications

| Application | Notes |
|-------------|-------|
| **Skewed documents** | Primary strength |
| **Historical documents** | Variable layouts |
| **Scanned books** | Page curl effects |
| **OCR preprocessing** | Line extraction |

---

## Historical Significance

Docstrum contributed:

1. **Bottom-up paradigm** — Alternative to top-down
2. **Statistical analysis** — Histogram-based parameter estimation
3. **Rotation invariance** — Handling arbitrary orientations
4. **Nearest-neighbor methods** — Later used in many systems

---

## See Also

- [Layout Analysis Overview](overview.md) — Context
- [Voronoi](voronoi.md) — Similar bottom-up approach
- [XY-Cut](xy-cut.md) — Top-down alternative
