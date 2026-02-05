# Voronoi-Based Segmentation

> Using Voronoi diagrams and Delaunay triangulation for document layout analysis.

| | |
|---|---|
| **Type** | Layout analysis algorithm |
| **Year** | 1998 |
| **Key Authors** | Kise, Sato, Iwata |
| **Approach** | Bottom-up, geometric |
| **Best For** | Complex, non-Manhattan layouts |

---

## Overview

Voronoi-based segmentation uses computational geometry to analyze document structure. By constructing Voronoi diagrams around connected components, the algorithm identifies natural boundaries between text regions without assuming rectangular layouts.

This approach handles complex layouts, touching components, and arbitrary orientations better than projection-based methods.

---

## Mathematical Foundation

### Voronoi Diagram

For a set of points (sites), the Voronoi diagram partitions space into cells where each cell contains points closest to one site:

```
Sites: A, B, C

       ╱╲
      ╱  ╲
     ╱  A ╲
────╱──────╲────
   ╱    │    ╲
  ╱  B  │  C  ╲
 ╱      │      ╲
```

### Delaunay Triangulation

Dual of Voronoi — connects neighboring sites:

```
    A
   ╱│╲
  ╱ │ ╲
 ╱  │  ╲
B───┼───C
    │
```

Edge exists between sites that share a Voronoi boundary.

---

## Algorithm

### Pipeline

```
Input Image (binarized)
    ↓
Connected Component Extraction
    ↓
Sample Points from CCs
    ↓
Voronoi Diagram Construction
    ↓
Area Voronoi Diagram (AVD)
    ↓
Edge Classification
    ↓
Boundary Detection
    ↓
Region Extraction
    ↓
Output: Segmented regions
```

### Step 1: Point Sampling

Sample points from connected component boundaries:

```
Character 'A':
    ▲
   ╱ ╲
  ●───●    ← sample points
 ╱     ╲
●       ●
```

### Step 2: Voronoi Construction

Build Voronoi diagram from sample points:

```
Points:  ● ● ●    ● ● ●
         (H)      (i)

Voronoi: Creates cells around each point
         Boundaries between letters
```

### Step 3: Area Voronoi Diagram

Merge Voronoi cells belonging to same CC:

```
Standard Voronoi:   Area Voronoi:
┌─┬─┬─┬─┐          ┌─────┐┌─────┐
│ │ │ │ │    →     │  H  ││  i  │
└─┴─┴─┴─┘          └─────┘└─────┘
```

### Step 4: Edge Classification

Classify Voronoi edges:

| Edge Type | Description |
|-----------|-------------|
| **Within-character** | Between points of same CC |
| **Within-line** | Between adjacent characters |
| **Between-line** | Between text lines |
| **Between-block** | Between text blocks |
| **Noise** | Artifacts |

### Step 5: Boundary Detection

Remove edges based on length thresholds:

```
Short edges → within-line (remove for line extraction)
Medium edges → between-line (remove for block extraction)
Long edges → block boundaries (keep)
```

---

## Edge Classification Features

### Edge Length

Longer edges = larger gaps:

```
Adjacent characters: short edge
Between words: medium edge
Between columns: long edge
```

### Angle

Edge orientation relative to text direction:

```
Perpendicular to text: within-line
Parallel to text: between-line
```

### Neighbor Properties

Properties of CCs on either side:

| Feature | Meaning |
|---------|---------|
| **Size ratio** | Similar = same class |
| **Distance** | Character vs word spacing |
| **Alignment** | Same baseline = same line |

---

## Area Voronoi Diagram

### Construction

```python
def area_voronoi_diagram(ccs, sample_points):
    # Build standard Voronoi
    vor = voronoi(sample_points)

    # Merge cells belonging to same CC
    avd = {}
    for point, cell in vor.cells.items():
        cc = point_to_cc[point]
        if cc not in avd:
            avd[cc] = cell
        else:
            avd[cc] = merge_cells(avd[cc], cell)

    return avd
```

### Properties

- Each CC has one region
- Regions are convex (or union of convex)
- Boundaries are straight lines

---

## Segmentation Process

### Line Extraction

```
1. Compute AVD
2. Classify edges
3. Remove within-line edges
4. Connected regions = text lines
```

### Block Extraction

```
1. From line segmentation
2. Remove between-line edges
3. Connected regions = text blocks
```

### Complex Layout Handling

```
Non-rectangular regions:
┌─────────────┐
│  Title      │
├─────┬───────┤
│     │       │
│ Col1│ Col2  │
│     │       │
└─────┴───────┘

Voronoi naturally handles L-shapes, etc.
```

---

## Strengths

- **Handles complex layouts** — Not limited to Manhattan
- **Rotation invariant** — Works on skewed documents
- **Natural boundaries** — Geometric optimality
- **Robust to noise** — Statistical edge classification
- **No global assumptions** — Local analysis

---

## Weaknesses

- **Computational cost** — O(n log n) for Voronoi
- **Many parameters** — Thresholds for classification
- **Sampling dependent** — Point selection affects results
- **Complex implementation** — Geometric algorithms required
- **Touching components** — Can merge incorrectly

---

## Implementation Considerations

### Point Sampling

```python
def sample_boundary_points(cc, num_points=10):
    """Sample points from CC boundary."""
    boundary = find_boundary(cc)
    step = len(boundary) // num_points
    return boundary[::step]
```

### Efficient Voronoi

Use computational geometry libraries:
- **scipy.spatial.Voronoi** (Python)
- **CGAL** (C++)
- **Triangle** (C)

### Edge Length Thresholds

```python
def classify_edge(edge, stats):
    length = edge.length

    if length < stats.char_spacing * 1.5:
        return 'within-line'
    elif length < stats.line_spacing * 1.5:
        return 'between-line'
    else:
        return 'between-block'
```

---

## Comparison

| Method | Layout Types | Speed | Accuracy |
|--------|--------------|-------|----------|
| **Voronoi** | Any | Slow | High |
| **Docstrum** | Any | Medium | High |
| **XY-Cut** | Manhattan | Fast | Medium |
| **RLSA** | Manhattan | Fast | Medium |

---

## Applications

| Application | Notes |
|-------------|-------|
| **Newspaper layouts** | Complex multi-column |
| **Magazine pages** | Mixed content |
| **Historical documents** | Non-standard layouts |
| **Form processing** | Field extraction |

---

## Extensions

### Superimposed Voronoi

Multiple Voronoi diagrams at different scales:

```
Scale 1: Character-level
Scale 2: Word-level
Scale 3: Block-level
```

### Weighted Voronoi

Weight sites by component size:

```
Large CCs have larger Voronoi regions
→ Better handling of mixed font sizes
```

### Constrained Voronoi

Add constraints from document knowledge:

```
Require certain boundaries
Prevent certain merges
```

---

## Historical Significance

Voronoi-based methods contributed:

1. **Geometric approach** — Alternative to pixel-based
2. **Complex layout handling** — Beyond Manhattan
3. **Theoretical foundation** — Computational geometry in DIA
4. **Influence on neural methods** — Graph-based reasoning

---

## See Also

- [Layout Analysis Overview](overview.md) — Context
- [Docstrum](docstrum.md) — Similar bottom-up approach
- [XY-Cut](xy-cut.md) — Top-down alternative
