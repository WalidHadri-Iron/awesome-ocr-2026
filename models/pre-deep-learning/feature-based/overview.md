# Feature-Based OCR

> Extract geometric and structural features from characters, then classify using statistical methods.

Feature-based OCR dominated the 1970s–2000s era, offering significant improvements over pure template matching. Instead of comparing raw pixels, these systems extract meaningful features like stroke directions, curves, and intersections, then use classifiers (k-NN, SVM, decision trees) to recognize characters.

---

## How It Works

### Recognition Pipeline

```
Input Image
    ↓
Preprocessing
    ├── Binarization
    ├── Noise removal
    ├── Deskewing
    └── Normalization
    ↓
Segmentation
    ├── Line detection
    ├── Word segmentation
    └── Character isolation
    ↓
Feature Extraction
    ├── Structural features
    ├── Statistical features
    └── Geometric features
    ↓
Classification
    ├── k-Nearest Neighbors
    ├── Support Vector Machine
    ├── Decision Trees
    └── Neural Networks (MLP)
    ↓
Post-processing
    ├── Dictionary lookup
    └── Language model correction
    ↓
Output Text
```

---

## Feature Types

### Structural Features

Describe the topology and geometry of characters:

| Feature | Description | Example |
|---------|-------------|---------|
| **Endpoints** | Where strokes terminate | 'E' has 3 endpoints |
| **Junctions** | Where strokes intersect | 'X' has 1 junction |
| **Loops/Holes** | Enclosed regions | 'o' has 1 loop, '8' has 2 |
| **Stroke direction** | Angle of line segments | Vertical, horizontal, diagonal |
| **Concavities** | Inward curves | 'C' has right concavity |

### Statistical Features

Computed from pixel distributions:

| Feature | Description |
|---------|-------------|
| **Zoning** | Divide image into grid, count pixels per cell |
| **Projection profiles** | Row/column pixel sums |
| **Moments** | Statistical moments (mean, variance, skewness) |
| **Pixel density** | Ratio of foreground to background |
| **Center of mass** | Centroid coordinates |

### Geometric Features

Shape-based measurements:

| Feature | Description |
|---------|-------------|
| **Aspect ratio** | Width / height |
| **Bounding box** | Enclosing rectangle dimensions |
| **Convex hull** | Smallest convex shape containing character |
| **Euler number** | Components minus holes |
| **Perimeter** | Boundary length |

---

## Classification Methods

### k-Nearest Neighbors (k-NN)

```
1. Extract features from unknown character
2. Find k most similar characters in training set
3. Assign most common class among neighbors
```

**Pros:** Simple, no training phase
**Cons:** Slow inference, requires all training data

### Support Vector Machine (SVM)

```
1. Map features to high-dimensional space
2. Find hyperplane that separates classes
3. Classify based on which side of hyperplane
```

**Pros:** Good generalization, handles high dimensions
**Cons:** Slow training, needs careful tuning

### Decision Trees / Random Forests

```
1. Build tree of feature-based decisions
2. Traverse tree based on feature values
3. Leaf node determines class
```

**Pros:** Fast inference, interpretable
**Cons:** Can overfit, axis-aligned boundaries

### Multi-Layer Perceptron (MLP)

```
1. Input: feature vector
2. Hidden layers: learned transformations
3. Output: class probabilities
```

**Pros:** Learns complex patterns
**Cons:** Requires more training data

---

## Historical Development

| Year | Milestone |
|------|-----------|
| 1974 | **Ray Kurzweil** creates first omni-font OCR using feature-based recognition |
| 1976 | Kurzweil reading machine for the blind |
| 1985 | HP Labs begins developing **Tesseract** |
| 1988 | **OmniPage** released — first popular desktop OCR |
| 1990s | **ABBYY FineReader** becomes commercial leader |
| 1995 | Tesseract ranks top 3 at UNLV OCR accuracy test |
| 2005 | HP open-sources Tesseract |

---

## Strengths

- **Multi-font support** — Features generalize across typefaces
- **Noise tolerance** — More robust than template matching
- **Interpretable** — Features have semantic meaning
- **Computationally efficient** — Once features computed, classification is fast
- **Language-independent** — Same features work across scripts

---

## Weaknesses

- **Segmentation-dependent** — Requires accurate character isolation
- **Hand-engineered features** — May miss important patterns
- **Limited context** — Classifies characters independently
- **Degradation sensitivity** — Poor on low-quality scans
- **Cursive text** — Struggles with connected characters

---

## Implementations

| Tool | Type | Status | Notes |
|------|------|--------|-------|
| [Tesseract v1-v3](tesseract-v1-v3.md) | Open source | Superseded | Most influential open-source OCR |
| [OCRad](ocrad.md) | Open source | Dormant | GNU project, lightweight |
| [Cuneiform](cuneiform.md) | Open source | Abandoned | Former commercial engine |
| [Readiris Classic](readiris-classic.md) | Commercial | Legacy | IRIS/Canon product |

---

## Comparison with Other Approaches

| Aspect | Template Matching | Feature-Based | Deep Learning |
|--------|-------------------|---------------|---------------|
| Font flexibility | None | Good | Excellent |
| Training data needed | None | Moderate | Large |
| Feature engineering | None | Required | Automatic |
| Accuracy | Low | Medium | High |
| Speed | Fast | Medium | Variable |
| Interpretability | High | Medium | Low |

---

## Transition to Deep Learning

Feature-based OCR remained dominant until ~2015, when deep learning demonstrated:

1. **Automatic feature learning** — CNNs learn better features than hand-crafted
2. **Segmentation-free recognition** — CTC loss eliminates explicit segmentation
3. **Sequence modeling** — LSTMs capture character context
4. **End-to-end training** — Entire pipeline optimized jointly

The key insight: letting neural networks learn features directly from pixels consistently outperformed hand-engineered features.

---

## Further Reading

- [Template Matching](../template-matching/overview.md) — Simpler predecessor
- [Statistical Sequence Models](../statistical-sequence/overview.md) — HMM-based approaches
- [CNN-LSTM-CTC](../../deep-learning/cnn-lstm-ctc/overview.md) — The deep learning revolution
- [How OCR Works](../../../docs/02-how-ocr-works.md) — Complete pipeline explanation
