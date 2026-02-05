# XY-Cut

> Recursive top-down page segmentation using alternating horizontal and vertical cuts.

| | |
|---|---|
| **Type** | Layout analysis algorithm |
| **Year** | 1986 |
| **Author** | Nagy & Seth |
| **Approach** | Top-down, recursive |
| **Best For** | Manhattan (rectangular) layouts |

---

## Overview

XY-Cut (also called Recursive XY-Cut or RXYC) is one of the most influential document layout analysis algorithms. It recursively partitions a page by finding optimal horizontal (X) and vertical (Y) cuts through whitespace, building a tree structure representing the document layout.

The algorithm is simple, fast, and effective for documents with rectangular (Manhattan) layouts like books, reports, and newspapers.

---

## Algorithm

### Core Idea

```
1. Find best horizontal cut (splits into top/bottom)
2. Find best vertical cut (splits into left/right)
3. Choose better cut (or both if both are good)
4. Recursively apply to sub-regions
5. Stop when region is atomic (single block)
```

### Pseudocode

```python
def xy_cut(region):
    # Base case: region is small enough or homogeneous
    if is_atomic(region):
        return Leaf(region)

    # Find best cuts
    h_cut = find_best_horizontal_cut(region)
    v_cut = find_best_vertical_cut(region)

    # Choose cut direction
    if h_cut.score > v_cut.score and h_cut.score > threshold:
        top, bottom = split_horizontal(region, h_cut)
        return Node('H', xy_cut(top), xy_cut(bottom))
    elif v_cut.score > threshold:
        left, right = split_vertical(region, v_cut)
        return Node('V', xy_cut(left), xy_cut(right))
    else:
        return Leaf(region)
```

---

## Finding Cuts

### Projection Profiles

Compute pixel sums along rows and columns:

```
Horizontal projection (sum per row):
███████████  → 11
███   █████  → 9
           → 0  ← gap = potential cut
███████████  → 11
███████████  → 11

Vertical projection (sum per column):
█ █ █ █ █ █ █ █ █ █ █
4 0 4 0 4 0 4 0 4 0 4
  ↑   ↑   ↑
  gaps = potential cuts
```

### Cut Quality Metrics

| Metric | Description |
|--------|-------------|
| **Gap width** | Width of whitespace |
| **Gap depth** | How "empty" the gap is |
| **Alignment** | Consistency with other gaps |
| **Balance** | Similar sizes of sub-regions |

### Optimal Cut Selection

```python
def find_best_horizontal_cut(region):
    profile = horizontal_projection(region)
    gaps = find_valleys(profile)

    best_cut = None
    best_score = 0

    for gap in gaps:
        score = gap.width * gap.depth * balance_factor(gap)
        if score > best_score:
            best_score = score
            best_cut = gap

    return best_cut
```

---

## Tree Structure

XY-Cut produces a binary tree:

```
                [Page]
               /      \
              H
             / \
       [Col1]  [Col2]
         |       |
         V       V
        / \     / \
    [Title] [Fig] [Text] [Text]
```

### Reading Order from Tree

Traverse tree in order:
- H-node: process children top-to-bottom
- V-node: process children left-to-right

---

## Example

### Input Document

```
┌────────────────────────┐
│       TITLE            │
├──────────┬─────────────┤
│ Column 1 │  Column 2   │
│ text     │  text       │
│ text     │  text       │
│ text     │  text       │
├──────────┴─────────────┤
│       FOOTER           │
└────────────────────────┘
```

### Cut Sequence

```
1. H-cut below title
2. H-cut above footer
3. V-cut between columns

Tree:
        H
       /|\
      / | \
 [Title] H [Footer]
        / \
   [Col1] [Col2]
```

---

## Strengths

- **Simple** — Easy to implement and understand
- **Fast** — O(n log n) for n pixels
- **Deterministic** — Same input → same output
- **Hierarchical** — Natural tree structure
- **Works well** — Effective for Manhattan layouts

---

## Weaknesses

- **Manhattan assumption** — Fails on non-rectangular layouts
- **Order sensitive** — H-first vs V-first affects results
- **Threshold sensitive** — Requires tuning cut thresholds
- **No semantic understanding** — Pure geometric analysis
- **Fails on complex layouts** — Overlapping elements, L-shapes

### Failure Cases

```
L-shaped text (XY-Cut fails):
┌────────────┐
│  A  │  B   │
│     ├──────┤
│     │  C   │
└─────┴──────┘

No clean H or V cut separates all regions.
```

---

## Variants

### Recursive XY-Cut (RXYC)

Standard recursive version described above.

### Constrained XY-Cut

Add constraints:
- Minimum region size
- Maximum recursion depth
- Aspect ratio limits

### Adaptive XY-Cut

Dynamically adjust thresholds based on:
- Document statistics
- Local content density
- Font size estimation

### Smeared XY-Cut

Pre-process with RLSA to connect text:

```
Before smearing:  ● ● ●  ● ●  ●
After smearing:   ██████████████
```

Better gap detection.

---

## Implementation

### Python Example

```python
import numpy as np

def xy_cut(image, min_size=50):
    """Simple XY-Cut implementation."""
    h, w = image.shape

    # Base case
    if h < min_size or w < min_size:
        return [((0, 0), (h, w))]

    # Horizontal projection
    h_proj = np.sum(image, axis=1)
    h_cut = find_best_gap(h_proj)

    # Vertical projection
    v_proj = np.sum(image, axis=0)
    v_cut = find_best_gap(v_proj)

    # Choose best cut
    if h_cut and h_cut['score'] > v_cut.get('score', 0):
        top = image[:h_cut['pos'], :]
        bottom = image[h_cut['pos']:, :]
        return xy_cut(top) + xy_cut(bottom)
    elif v_cut:
        left = image[:, :v_cut['pos']]
        right = image[:, v_cut['pos']:]
        return xy_cut(left) + xy_cut(right)
    else:
        return [((0, 0), (h, w))]
```

---

## Applications

| Application | Notes |
|-------------|-------|
| **Book digitization** | Clean rectangular layouts |
| **Technical documents** | Reports, manuals |
| **Newspapers** | Multi-column articles |
| **Forms** | Structured fields |

---

## Comparison

| Method | Layout Types | Speed | Accuracy |
|--------|--------------|-------|----------|
| **XY-Cut** | Manhattan | Fast | Good |
| **RLSA** | General | Medium | Good |
| **Docstrum** | Skewed | Medium | Better |
| **Voronoi** | Complex | Slow | Best |
| **Deep learning** | Any | Slow | Best |

---

## Historical Significance

XY-Cut established:

1. **Top-down paradigm** — Divide and conquer for layout
2. **Projection analysis** — Standard preprocessing technique
3. **Tree-based representation** — Hierarchical document structure
4. **Baseline algorithm** — Benchmark for comparison

---

## See Also

- [Layout Analysis Overview](overview.md) — Context
- [Projection Profiles](projection-profiles.md) — Core technique
- [RLSA](rlsa.md) — Alternative approach
- [Docstrum](docstrum.md) — Bottom-up alternative
