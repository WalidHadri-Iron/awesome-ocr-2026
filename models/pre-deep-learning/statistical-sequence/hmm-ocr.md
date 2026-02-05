# HMM-OCR

> Hidden Markov Models for optical character recognition — modeling text as a probabilistic sequence.

| | |
|---|---|
| **Type** | Technique / Framework |
| **Era** | 1980s–2010s |
| **Key Application** | Handwriting recognition, line-level OCR |
| **Superseded By** | LSTM + CTC neural networks |

---

## Overview

Hidden Markov Models (HMMs) were the dominant approach for sequence-based OCR from the late 1980s through the early 2010s. Originally developed for speech recognition, HMMs model text as a sequence of hidden states (characters) that emit observable features (image regions).

The key insight is treating OCR as a sequence labeling problem rather than independent character classification, allowing the model to leverage context and handle variable-length input without explicit character segmentation.

---

## Mathematical Foundation

### HMM Definition

An HMM consists of:

| Component | Symbol | Description |
|-----------|--------|-------------|
| States | S = {s₁, ..., sₙ} | Character identities (hidden) |
| Observations | O = {o₁, ..., oₜ} | Feature vectors from image |
| Initial probs | π(i) = P(q₁ = sᵢ) | Starting state distribution |
| Transition probs | A(i,j) = P(qₜ₊₁ = sⱼ \| qₜ = sᵢ) | Character-to-character transitions |
| Emission probs | B(i, oₜ) = P(oₜ \| qₜ = sᵢ) | Features given character |

### The Three Problems

1. **Evaluation**: P(O | λ) — How likely is this observation sequence?
   - Solution: Forward algorithm

2. **Decoding**: argmax P(Q | O, λ) — What's the most likely state sequence?
   - Solution: Viterbi algorithm

3. **Learning**: argmax P(O | λ) over λ — What parameters best explain the data?
   - Solution: Baum-Welch (EM) algorithm

---

## Architecture for OCR

### Typical Pipeline

```
Input Image (text line)
    ↓
Preprocessing
    ├── Binarization
    ├── Deskewing
    └── Normalization (height)
    ↓
Sliding Window Feature Extraction
    ↓
Observation Sequence [o₁, o₂, ..., oₜ]
    ↓
HMM Decoding (Viterbi)
    ↓
Character Sequence [c₁, c₂, ..., cₘ]
    ↓
Output Text
```

### State Structure Options

**1. Character-level HMM:**
```
One HMM per character, concatenated:

[START] → [A] → [B] → [C] → ... → [END]
          ↓     ↓     ↓
          oₐ    oᵦ    oᵧ
```

**2. Sub-character states:**
```
Each character has multiple states (left, middle, right):

[A-left] → [A-mid] → [A-right] → [B-left] → ...
```

---

## Feature Extraction

### Sliding Window Approach

```
Image line:  ████████████████████████
             │ │ │ │ │ │ │ │ │ │ │ │
Windows:     w₁ w₂ w₃ w₄ w₅ w₆ w₇ ...
             ↓  ↓  ↓  ↓  ↓  ↓  ↓
Features:    o₁ o₂ o₃ o₄ o₅ o₆ o₇ ...
```

### Common Features

| Feature | Description |
|---------|-------------|
| **Pixel columns** | Raw pixel values in window |
| **Projection profiles** | Horizontal/vertical pixel sums |
| **Gradient features** | Edge directions |
| **Zoning** | Pixel counts in sub-regions |
| **Moments** | Statistical moments of pixel distribution |

---

## Emission Models

### Gaussian Mixture Model (GMM)

Multiple Gaussians per state for complex distributions:
```
B(i, o) = Σₖ wᵢₖ × N(o | μᵢₖ, Σᵢₖ)
```

Typically 8–64 mixtures per state.

### Neural Network Emission (Hybrid)

```
Neural network estimates P(state | observation)
Convert via Bayes: P(o | s) ∝ P(s | o) / P(s)
```

---

## Training

### Supervised Training

With labeled data and character alignments:

1. **Forced alignment**: Align transcription to image
2. **Accumulate statistics**: Gather feature vectors per state
3. **Estimate parameters**: ML estimation of Gaussians

### Baum-Welch (Unsupervised)

Expectation-Maximization for HMM:

1. **E-step**: Compute state occupation probabilities (forward-backward)
2. **M-step**: Re-estimate parameters from soft counts
3. **Iterate**: Until convergence

---

## Decoding with Language Models

### Integration

```
Recognition = argmax P(W) × P(O | W)
              over W

P(W) = Language model (word/character n-gram)
P(O | W) = Acoustic/visual model (HMM)
```

---

## Strengths

- **Principled probabilistic framework**
- **Handles variable-length input** — No explicit segmentation needed
- **Integrates language models** — Natural Bayesian combination
- **Efficient inference** — Viterbi is O(T × S²)
- **Well-understood theory** — Decades of research

---

## Weaknesses

- **Hand-crafted features** — Requires domain expertise
- **Markov assumption** — Limited context (first-order)
- **Gaussian limitations** — May not model complex emissions
- **Superseded by neural methods** — Lower accuracy than LSTM+CTC

---

## Historical Performance

| System | Dataset | Error Rate | Year |
|--------|---------|------------|------|
| HMM baseline | IAM | ~20% WER | 2000s |
| HMM + NN hybrid | IAM | ~15% WER | 2008 |
| LSTM + CTC | IAM | ~5% WER | 2015 |

---

## See Also

- [Statistical Sequence Overview](overview.md) — Framework context
- [FSM Decoding](fsm-decoding.md) — Related technique
- [OCRopus](ocropus.md) — Implementation example
- [CNN-LSTM-CTC](../../deep-learning/cnn-lstm-ctc/overview.md) — Neural successor
