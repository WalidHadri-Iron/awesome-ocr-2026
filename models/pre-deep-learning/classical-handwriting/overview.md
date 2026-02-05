# Classical Handwriting Recognition

> Pre-neural approaches to handwritten text recognition — the most challenging OCR problem before deep learning.

Handwriting recognition (HWR) has always been harder than printed text OCR due to the enormous variability in human writing styles. Classical approaches (1960s–2010s) developed specialized techniques to handle this variability, laying the groundwork for modern neural methods.

---

## Why Handwriting is Hard

| Challenge | Description |
|-----------|-------------|
| **Style variation** | Every person writes differently |
| **Inconsistency** | Same person writes same letter differently |
| **Connected strokes** | Cursive writing lacks clear character boundaries |
| **Irregular spacing** | Variable gaps between letters and words |
| **Slant and skew** | Writing angle varies within documents |
| **Noise and artifacts** | Smudges, crossed-out text, poor contrast |

---

## Two Paradigms

### Online Handwriting Recognition

Captures pen strokes as they're written:
- Input: Sequence of (x, y, t) coordinates
- Temporal information available
- Easier segmentation (pen lifts indicate boundaries)
- Applications: Tablets, PDAs, signature capture

### Offline Handwriting Recognition

Recognizes handwriting from static images:
- Input: Scanned document image
- No temporal information
- Harder segmentation problem
- Applications: Historical documents, forms, mail

---

## Classical Approaches

```
Input (handwritten image)
    ↓
Preprocessing
    ├── Binarization
    ├── Noise removal
    ├── Slant correction
    └── Size normalization
    ↓
Segmentation (if needed)
    ├── Line segmentation
    ├── Word segmentation
    └── Character segmentation (optional)
    ↓
Feature Extraction
    ├── Zoning features
    ├── Stroke analysis
    ├── Elastic matching
    └── Statistical features
    ↓
Classification / Sequence Modeling
    ├── k-NN, SVM, Neural networks
    └── HMMs for sequence recognition
    ↓
Post-processing
    └── Language model, dictionary
    ↓
Output Text
```

---

## Feature Extraction Methods

### Structural Features

| Feature | Description |
|---------|-------------|
| **Stroke direction** | Angles of pen movements |
| **Curvature** | Degree of stroke bending |
| **Loops** | Enclosed regions (a, o, e, d, b) |
| **Ascenders/descenders** | Strokes above/below baseline |
| **Crossings** | Stroke intersections |

### Statistical Features

| Feature | Description |
|---------|-------------|
| **Zoning** | Pixel density in grid cells |
| **Projection profiles** | Row/column pixel sums |
| **Moments** | Shape statistics |
| **Fourier descriptors** | Frequency domain representation |

### Dynamic Features (Online)

| Feature | Description |
|---------|-------------|
| **Velocity** | Writing speed |
| **Pressure** | Pen pressure (if available) |
| **Pen lifts** | Stroke segmentation |
| **Direction changes** | Cusp points |

---

## Challenges

### Segmentation Problem

**Segmentation-based approaches:**
```
Word → Segment into characters → Recognize each → Combine
```
- Problem: Character boundaries unclear in cursive
- Error propagation: Bad segmentation → bad recognition

**Segmentation-free approaches:**
```
Word → Extract sliding window features → HMM/sequence model → Text
```
- Avoids explicit segmentation
- Became dominant with HMMs and later neural networks

### Writer Dependence

| Approach | Training | Accuracy | Flexibility |
|----------|----------|----------|-------------|
| **Writer-dependent** | Per-writer | Higher | Limited |
| **Writer-independent** | Many writers | Lower | General |
| **Writer-adaptive** | Base + adaptation | Medium-high | Practical |

---

## Historical Development

| Year | Milestone |
|------|-----------|
| 1960s | First handwriting recognition research |
| 1970s | Feature-based methods emerge |
| 1980s | HMMs applied to handwriting |
| 1990s | Neural networks for character recognition |
| 2000s | HMM-based systems mature |
| 2009 | LSTM networks show breakthrough results |
| 2015+ | Deep learning dominates |

---

## Key Techniques

| Technique | Page | Description |
|-----------|------|-------------|
| [Elastic Matching](elastic-matching.md) | DTW-based comparison | Handle stroke variations |
| [Zoning Features](zoning-features.md) | Grid-based features | Capture spatial distribution |
| [Stroke Analysis](stroke-analysis.md) | Structural primitives | Decompose into strokes |

---

## Benchmark Datasets

| Dataset | Type | Size | Scripts |
|---------|------|------|---------|
| **IAM** | Offline English | 1,500+ writers | Latin |
| **RIMES** | Offline French | 1,300 writers | Latin |
| **UNIPEN** | Online | 220 writers | Latin |
| **Kuzushiji** | Historical Japanese | 4,000+ characters | Japanese |

---

## Accuracy Evolution

| Era | Method | IAM Word Accuracy |
|-----|--------|-------------------|
| 2000s | HMM + features | ~75% |
| 2008 | HMM + NN hybrid | ~80% |
| 2009 | LSTM + CTC | ~85% |
| 2015 | Deep LSTM | ~90% |
| 2020s | Transformer-based | ~95%+ |

---

## Transition to Deep Learning

Classical methods were superseded because:

1. **Feature learning** — CNNs learn better features than hand-crafted
2. **Long-range context** — LSTMs capture dependencies across entire words
3. **End-to-end training** — Jointly optimize all components
4. **Data scaling** — Deep models benefit from more data

However, classical techniques contributed:
- Understanding of handwriting structure
- Preprocessing methods still used today
- Evaluation frameworks and benchmarks

---

## Further Reading

- [Handwriting OCR](../../../docs/07-handwriting-ocr.md) — Comprehensive guide
- [HMM-OCR](../statistical-sequence/hmm-ocr.md) — Sequence modeling approach
- [CNN-LSTM-CTC](../../deep-learning/cnn-lstm-ctc/overview.md) — Modern alternative
