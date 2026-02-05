# Statistical Sequence Models

> Probabilistic modeling for text recognition — treating OCR as a sequence-to-sequence problem.

Statistical sequence models represented a major conceptual shift in OCR: instead of recognizing isolated characters, model the entire sequence of characters and their relationships. Hidden Markov Models (HMMs) and Finite State Machine (FSM) decoding dominated this era (1980s–2010s), laying the groundwork for later neural sequence models.

---

## Core Insight

> Text is not a bag of independent characters — it's a sequence with statistical regularities.

Previous approaches treated each character independently:
```
Image → Segment → Classify → Output
         ↑ each character processed alone
```

Sequence models consider context:
```
Image → Features → P(sequence | features) → Most likely sequence
                    ↑ considers character relationships
```

---

## How It Works

### The Sequence Modeling Framework

```
Input Image
    ↓
Feature Extraction
    (sliding window over image)
    ↓
Observation Sequence
    [o₁, o₂, o₃, ..., oₙ]
    ↓
Sequence Model (HMM, FSM)
    ↓
Most Likely Character Sequence
    argmax P(c₁, c₂, ..., cₘ | o₁, o₂, ..., oₙ)
    ↓
Output Text
```

### Key Components

1. **Feature extraction**: Convert image regions to feature vectors (observations)
2. **Sequence model**: Define probability distributions over sequences
3. **Decoding**: Find the most likely character sequence given observations
4. **Language model**: Incorporate prior knowledge about valid text

---

## Hidden Markov Models (HMMs)

The dominant sequence model for OCR from 1980s–2000s.

### HMM Structure

```
States (characters):    s₁ ──→ s₂ ──→ s₃ ──→ s₄
                        │      │      │      │
                        ↓      ↓      ↓      ↓
Observations:           o₁     o₂     o₃     o₄
(image features)
```

### HMM Components

| Component | Description | Example |
|-----------|-------------|---------|
| **States** | Hidden character identities | Letters 'a', 'b', 'c', ... |
| **Observations** | Visible features from image | Pixel distributions |
| **Transition probs** | P(next_char \| current_char) | P('h' \| 't') is high |
| **Emission probs** | P(features \| character) | P(tall_stroke \| 'l') |
| **Initial probs** | P(starting character) | P(capital) at line start |

### Training

- **Supervised**: Labeled data with character alignments
- **Baum-Welch algorithm**: Unsupervised parameter estimation
- **Viterbi training**: Forced alignment then parameter estimation

### Decoding

**Viterbi algorithm**: Find most likely state sequence
```
For each position t:
    For each state s:
        best_path[t][s] = max over previous states (
            best_path[t-1][s'] × transition[s'][s] × emission[s][o_t]
        )
```

---

## Finite State Machine Decoding

FSMs provide an alternative formulation, often combined with HMMs.

### Applications in OCR

| Use Case | FSM Role |
|----------|----------|
| **Lexicon constraints** | Only allow dictionary words |
| **Syntax constraints** | Enforce valid patterns (dates, IDs) |
| **N-gram language model** | Represent character/word probabilities |
| **Composition** | Combine multiple constraints |

---

## Language Model Integration

Statistical OCR systems benefit greatly from language models:

### Character N-grams

```
P(c_i | c_{i-1}, c_{i-2}, ..., c_{i-n+1})

Example (trigram):
P('e' | 't', 'h') = high    (common: "the")
P('x' | 't', 'h') = low     (rare: "thx")
```

### Lexicon Constraints

- Restrict output to dictionary words
- Dramatically reduces error rate for known vocabulary
- Problematic for out-of-vocabulary words (names, technical terms)

---

## Historical Development

| Year | Milestone |
|------|-----------|
| 1966 | Baum introduces HMM for sequence modeling |
| 1980s | HMMs applied to speech recognition |
| 1989 | Bunke & Roth apply HMMs to handwriting |
| 1990s | HMM-based OCR becomes standard |
| 1993 | HTK toolkit released (speech/OCR) |
| 2000s | WFST-based decoding matures |
| 2006 | OCRopus released with HMM components |
| 2015 | Neural sequence models (LSTM+CTC) supersede HMMs |

---

## Strengths

- **Principled framework** — Sound probabilistic foundation
- **Language integration** — Natural combination with language models
- **Segmentation-free** — Handles variable-length sequences
- **Efficient decoding** — Viterbi algorithm is O(T × S²)
- **Mature tooling** — Well-understood algorithms and libraries
- **Interpretable** — Transition/emission probabilities are meaningful

---

## Weaknesses

- **Feature engineering** — Requires hand-crafted features
- **Limited context** — Markov assumption limits memory
- **Gaussian assumptions** — Emission models often too simple
- **Training complexity** — Alignment can be challenging
- **Superseded** — Neural sequence models achieve better accuracy

---

## Comparison with Neural Approaches

| Aspect | HMM/FSM | LSTM + CTC |
|--------|---------|------------|
| Features | Hand-crafted | Learned (CNN) |
| Context | Limited (Markov) | Long-range (LSTM) |
| Training | EM algorithm | Backpropagation |
| Accuracy | Good | Better |
| Interpretability | High | Low |
| Computational cost | Lower | Higher |

---

## Implementations

| Tool | Description | Status |
|------|-------------|--------|
| [OCRopus](ocropus.md) | Google's OCR system with HMM components | Legacy |
| [HMM-OCR](hmm-ocr.md) | General HMM approach to OCR | Technique |
| [FSM Decoding](fsm-decoding.md) | Finite state transducer methods | Technique |

---

## Further Reading

- [Feature-Based OCR](../feature-based/overview.md) — Character-level predecessor
- [CNN-LSTM-CTC](../../deep-learning/cnn-lstm-ctc/overview.md) — Neural successor
- [How OCR Works](../../../docs/02-how-ocr-works.md) — Complete pipeline
