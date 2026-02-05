# Deep Learning Handwriting Recognition

> Neural network approaches to handwritten text recognition — from CNN-LSTM baselines to transformer models that rival human reading.

| | |
|---|---|
| **Task** | Handwritten Text Recognition (HTR) |
| **Difficulty** | Harder than printed OCR |
| **Key Datasets** | IAM, RIMES, CVL, Bentham, George Washington |
| **State of the Art** | CER < 3% on IAM (line-level) |

---

## Overview

Handwritten text recognition (HTR) applies deep learning to decode handwritten text from images. This is fundamentally harder than printed text recognition because of the enormous variability in human writing: different styles, connected characters, inconsistent spacing, and ambiguous letterforms.

Deep learning has dramatically improved HTR accuracy, from character error rates (CER) of ~15% with classical methods to under 3% with modern transformer-based approaches.

---

## Challenges

### Why Handwriting is Hard

```
Printed "hello":   h e l l o     ← Consistent, separated
Handwritten:       ɦello         ← Connected, variable

Writer 1: [neat, upright, separated letters]
Writer 2: [cursive, slanted, connected letters]
Writer 3: [messy, inconsistent sizing]
```

| Challenge | Description |
|-----------|-------------|
| **Style variation** | Each writer is different |
| **Connected script** | Characters merge in cursive |
| **Ambiguity** | "a" vs "o", "u" vs "v", "rn" vs "m" |
| **Spacing** | Irregular inter-word gaps |
| **Degradation** | Faded ink, bleed-through, stains |
| **Segmentation** | Where does one character end? |
| **Vocabulary** | Handwriting includes spelling errors |
| **Limited data** | Hard to collect labeled handwriting |

---

## Approaches

### 1. CNN-LSTM-CTC

The dominant approach until ~2021:

```
Handwritten Line Image
      ↓
┌─────────────────┐
│ CNN Features     │
│ (VGG/ResNet)    │
└─────────────────┘
      ↓
┌─────────────────┐
│ BiLSTM Sequence  │
│ (context)        │
└─────────────────┘
      ↓
┌─────────────────┐
│ CTC Decoder      │
└─────────────────┘
      ↓
Text Output
```

| Advantage | Limitation |
|-----------|-----------|
| Simple, proven | CTC independence assumption |
| No alignment needed | Struggles with connected text |
| Fast training | Limited context window |

### 2. CNN-Attention (Seq2Seq)

```
Handwritten Line Image
      ↓
┌─────────────────┐
│ CNN Encoder      │
└─────────────────┘
      ↓
┌─────────────────┐
│ Attention Decoder│
│ (GRU/LSTM)       │
│ Learn where to   │
│ look per char    │
└─────────────────┘
      ↓
Text Output
```

| Advantage | Limitation |
|-----------|-----------|
| Flexible alignment | Slower (autoregressive) |
| Handles connected script | Exposure bias |
| Implicit language model | Attention drift on long lines |

### 3. Transformer-Based

Current state of the art:

```
Handwritten Line Image
      ↓
┌─────────────────┐
│ ViT Encoder      │
│ (pre-trained)    │
└─────────────────┘
      ↓
┌─────────────────┐
│ Transformer      │
│ Decoder          │
│ (pre-trained LM) │
└─────────────────┘
      ↓
Text Output
```

| Advantage | Limitation |
|-----------|-----------|
| Best accuracy | Large models |
| Pre-training helps | GPU required |
| Global context | Slow inference |

---

## Key Datasets

| Dataset | Language | Writers | Lines | Source |
|---------|----------|---------|-------|--------|
| **IAM** | English | 657 | 13,353 | Modern handwriting |
| **RIMES** | French | ~1,300 | 12,723 | Mail corpus |
| **CVL** | English/German | 311 | 83,000 | Modern handwriting |
| **Bentham** | English | 1 | 11,474 | Historical (1700s) |
| **George Washington** | English | 1 | 656 | Historical (1700s) |
| **ICDAR 2019 HTR** | Multilingual | Various | Various | Competition |
| **HisFrag20** | Medieval | Various | Various | Historical fragments |

---

## Metrics

| Metric | Description | Formula |
|--------|-------------|---------|
| **CER** | Character Error Rate | edit_distance(pred, true) / len(true) |
| **WER** | Word Error Rate | word_errors / total_words |
| **Accuracy** | Word-level accuracy | correct_words / total_words |

```
Ground truth: "The quick brown fox"
Prediction:   "Th3 quicx brown fox"

CER = 2/19 = 10.5%  (2 character substitutions)
WER = 2/4 = 50.0%   (2 words wrong)
Word Accuracy = 50%  (2 words correct)
```

---

## State of the Art (IAM Dataset)

### Line-Level Recognition

| Model | Year | CER | WER |
|-------|------|-----|-----|
| MDLSTM + CTC | 2016 | 4.4% | 13.6% |
| Puigcerver CNN-LSTM | 2017 | 3.8% | 12.2% |
| Attention encoder-decoder | 2019 | 3.5% | 11.8% |
| **TrOCR-Large** | 2022 | **2.9%** | **10.1%** |
| **HTR-Flor** | 2023 | ~3.5% | ~11.5% |
| **SimPLeTR** (estimated) | 2024 | ~3.0% | ~10.5% |

### Writer-Independent vs Writer-Dependent

| Scenario | Typical CER | Notes |
|----------|-------------|-------|
| Writer-independent | 3-5% | General model |
| Writer-adapted | 1-2% | Fine-tuned per writer |
| Writer-dependent | <1% | Trained on single writer |

---

## Data Augmentation for HTR

| Technique | Description | Effect |
|-----------|-------------|--------|
| **Elastic distortion** | Simulates writing variation | Key augmentation |
| **Affine transforms** | Rotation, shear, scale | General robustness |
| **Morphological** | Erosion/dilation | Pen thickness variation |
| **Grid distortion** | Local warping | Stroke variation |
| **Color jitter** | Ink/paper variation | Background robustness |
| **Synthetic generation** | Generate from fonts | Expand vocabulary |

---

## Models

| Model | Notes |
|-------|-------|
| [HTR-Flor](htr-flor.md) | Gated CNN with CTC |
| [SimPLeTR](simpletr.md) | Simple Pre-trained Language-enhanced Transformer |

---

## See Also

- [Classical Handwriting](../../pre-deep-learning/classical-handwriting/overview.md) — Pre-deep learning methods
- [CNN-LSTM-CTC](../cnn-lstm-ctc/overview.md) — Common HTR backbone
- [TrOCR](../transformer-based/trocr.md) — Transformer HTR model
- [Transformer-Based](../transformer-based/overview.md) — Modern architectures
