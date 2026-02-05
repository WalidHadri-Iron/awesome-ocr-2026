# FSM Decoding

> Finite State Machine and Transducer methods for constrained OCR decoding.

| | |
|---|---|
| **Type** | Technique / Framework |
| **Era** | 1990s–present |
| **Key Application** | Language model integration, lexicon constraints |
| **Status** | Still used in modern systems |

---

## Overview

Finite State Machines (FSMs) and Finite State Transducers (FSTs) provide a powerful framework for OCR decoding. They allow complex constraints — lexicons, grammars, and language models — to be composed into a unified decoding graph, enabling efficient search for the most likely output.

Unlike raw HMM decoding, FSM methods can enforce that output belongs to a dictionary, follows specific patterns (dates, IDs), or respects grammatical constraints.

---

## Mathematical Foundation

### Finite State Acceptor (FSA)

Defines a language (set of valid strings):

```
FSA = (Q, Σ, δ, q₀, F)

Q  = Set of states
Σ  = Alphabet (input symbols)
δ  = Transition function: Q × Σ → Q
q₀ = Initial state
F  = Final (accepting) states
```

### Weighted FST (WFST)

Add weights (probabilities/costs) to transitions:

```
WFST = (Q, Σ, Γ, δ, q₀, F, w)

Σ = Input alphabet
Γ = Output alphabet
w : transitions → ℝ  (weights, typically -log probabilities)
```

---

## Application to OCR

### The WFST OCR Framework

```
Final_Graph = C ∘ L ∘ G

C = Character model (from HMM or neural network)
L = Lexicon (characters → words)
G = Grammar/Language model (word sequences)
```

### Component Transducers

| Component | Function |
|-----------|----------|
| **Character Model (C)** | Outputs character probabilities from image |
| **Lexicon (L)** | Maps character sequences to words |
| **Grammar (G)** | Models word sequences |

---

## Lexicon-Constrained Decoding

### Problem

Without constraints, OCR might output nonsense:
```
Image → HMM → "teh" (should be "the")
```

### Solution: Lexicon FST

```
Only allow dictionary words:

[START] ──t──→ [1] ──h──→ [2] ──e──→ [ACCEPT:"the"]
          └──c──→ [3] ──a──→ [4] ──t──→ [ACCEPT:"cat"]
```

### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **Closed vocabulary** | High accuracy on known words | Fails on OOV |
| **Open vocabulary** | Handles any word | More errors |
| **Hybrid** | Balance | Complex implementation |

---

## Key Operations

| Operation | Description | Use |
|-----------|-------------|-----|
| **Composition (∘)** | Combine transducers | Chain models together |
| **Determinization** | One path per input | Speed up lookup |
| **Minimization** | Reduce states | Compact representation |

---

## Strengths

- **Unified framework** — Combine multiple knowledge sources
- **Efficient decoding** — Optimized graph algorithms
- **Flexible constraints** — Express complex patterns
- **Composable** — Build complex systems from simple parts

---

## Weaknesses

- **Graph explosion** — Composition can create huge graphs
- **Memory intensive** — Large vocabularies = large FSTs
- **Closed vocabulary bias** — Lexicon constraints limit flexibility

---

## Modern Relevance

FSM methods remain important in:

1. **Neural network decoding** — CTC beam search with lexicon constraints
2. **Speech recognition** — Kaldi uses WFST framework extensively
3. **Post-processing** — Correct neural network outputs

---

## Tools and Libraries

| Tool | Language | Notes |
|------|----------|-------|
| **OpenFst** | C++ | Industry standard |
| **Pynini** | Python | OpenFst Python bindings |
| **Kaldi** | C++ | Speech recognition toolkit |
| **k2** | Python/C++ | GPU-accelerated FSTs |

---

## See Also

- [HMM-OCR](hmm-ocr.md) — Complementary technique
- [Statistical Sequence Overview](overview.md) — Framework context
- [OCRopus](ocropus.md) — System using FSM decoding
