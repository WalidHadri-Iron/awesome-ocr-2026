# Scene Text Recognition

> Converting detected text regions into character sequences — from CTC to attention to transformers.

## Metadata

| Property | Value |
|----------|-------|
| **Task** | Scene Text Recognition |
| **Difficulty** | High (irregular text, diverse fonts, occlusion) |
| **Key Datasets** | IIIT5K, SVT, IC13, IC15, SVTP, CUTE80 |
| **State of the Art** | 97%+ on regular text, 92%+ on irregular text |

## Overview

Scene text recognition takes cropped text regions (provided by a text detector or manual annotation) and converts them into character sequences. Unlike document OCR where text is typically well-aligned and high-resolution, scene text recognition must handle diverse challenges: arbitrary fonts, perspective distortion, low resolution, partial occlusion, curved text, and complex backgrounds.

The task operates at the word or text line level. Given an image crop containing text, the model outputs a character sequence. Modern approaches use deep learning architectures that map the 2D image to a 1D sequence, handling variable-length inputs and outputs without requiring character-level segmentation.

## Challenges

Scene text recognition confronts challenges that distinguish it from traditional OCR:

```
Regular text:       [ HELLO ]
                    (horizontal, clear)

Irregular text:
  Perspective:      [ HE╱╱O ]
  Curved:          ╱‾‾‾‾‾╲
                  │ HELLO │
  Rotated:         H
                   E
                   L
                   L
                   O
  Occluded:        [ HE█LO ]
```

| Challenge | Description |
|-----------|-------------|
| **Perspective Distortion** | Text viewed at angles, non-frontal viewpoints |
| **Curved Text** | Text following curved surfaces (bottles, signs) |
| **Low Resolution** | Distant signs, zoomed-out photos |
| **Complex Backgrounds** | Text blending with textured backgrounds |
| **Diverse Fonts** | Artistic fonts, handwriting-like styles |
| **Partial Occlusion** | Objects blocking portions of text |
| **Arbitrary Orientation** | Rotated or vertically aligned text |
| **Multi-lingual Scripts** | Different writing systems and character sets |

## Approaches

Scene text recognition has evolved through distinct architectural paradigms, each addressing limitations of the previous generation.

### CTC-Based Recognition

CTC (Connectionist Temporal Classification) enables sequence prediction without character-level alignment. Representative model: CRNN.

```
Input Image (cropped text)
     |
     v
┌─────────────────┐
│ CNN Feature     │ (VGG, ResNet)
│ Extractor       │
└────────┬────────┘
         |
         v
    Feature Map
    (H/32 × W/4 × C)
         |
         v
┌─────────────────┐
│ Sequence Model  │ (BiLSTM)
│ (per column)    │
└────────┬────────┘
         |
         v
  Per-frame Predictions
         |
         v
┌─────────────────┐
│ CTC Decoding    │ (collapse repeats, remove blanks)
└────────┬────────┘
         |
         v
   Character Sequence
```

**Advantages:**
- No character segmentation required
- Variable-length input and output
- Fast inference

**Disadvantages:**
- Assumes conditional independence between characters
- Cannot model language context
- Struggles with irregular text (no rectification)

### Attention-Based Recognition

Attention mechanisms allow the decoder to focus on relevant image regions when predicting each character. Representative model: ASTER.

```
Input Image
     |
     v
┌─────────────────┐
│ Rectification   │ (Spatial Transformer Network)
│ Network         │
└────────┬────────┘
         |
         v
  Rectified Image
         |
         v
┌─────────────────┐
│ CNN Encoder     │ (ResNet)
└────────┬────────┘
         |
         v
  Feature Sequence
         |
         v
┌─────────────────┐
│ RNN + Attention │ (LSTM decoder with attention)
│ Decoder         │
└────────┬────────┘
         |
         v
   Character Sequence
   (autoregressive)
```

**Advantages:**
- Handles irregular text via learned rectification
- Attention provides interpretability
- Better accuracy than CTC on curved text

**Disadvantages:**
- Slower than CTC (autoregressive decoding)
- Rectification module adds complexity
- Two-stage training

### Transformer-Based Recognition

Pure transformer architectures replace CNNs and RNNs with self-attention. Representative models: PARSeq, ABINet.

```
Input Image
     |
     v
┌─────────────────┐
│ Vision Encoder  │ (ViT or ResNet + Transformer)
└────────┬────────┘
         |
         v
  Visual Features
         |
         v
┌─────────────────┐
│ Transformer     │ (self-attention + cross-attention)
│ Decoder         │
└────────┬────────┘
         |
         v
   Character Sequence
```

**Advantages:**
- Strong performance with pre-training
- Parallel decoding options
- Implicit language modeling

**Disadvantages:**
- Larger model size
- Requires more training data
- Computationally expensive

### Hybrid Approaches

Combine vision models with explicit language models. Representative model: ABINet.

```
Input → Vision Model → Visual Predictions
                            ↓
                      Language Model (refinement)
                            ↓
                    Iterative Fusion
                            ↓
                    Final Predictions
```

Separate vision and language models allow independent training and iterative refinement, correcting visual errors through linguistic context.

## Key Datasets

| Dataset | Year | Images | Vocabulary | Annotation | Characteristics |
|---------|------|--------|------------|------------|-----------------|
| **IIIT5K** | 2012 | 5,000 | 3,000 words | Word-level | Cropped regular text from Google Street View |
| **SVT** | 2010 | 647 | 50 words | Word-level | Street View Text, perspective distortion |
| **IC13** | 2013 | 1,015 | - | Word-level | Focused scene text, mostly horizontal |
| **IC15** | 2015 | 2,077 | - | Word-level | Incidental scene text, irregular orientation |
| **SVTP** | 2016 | 645 | 50 words | Word-level | Perspective text from SVT |
| **CUTE80** | 2014 | 288 | - | Word-level | Curved text benchmark |

All datasets provide cropped word images for recognition evaluation.

## Evaluation Metrics

**Word Accuracy:**

```
Accuracy = (Correct Predictions / Total Images) × 100%
```

Predictions are considered correct only if the entire word matches exactly.

**Case Sensitivity:**
- **Case-sensitive:** "Hello" ≠ "hello"
- **Case-insensitive:** "Hello" = "hello" (more common)

**Lexicon Modes:**

Some benchmarks provide lexicons (vocabulary constraints):

- **None:** No vocabulary constraint (most challenging)
- **Full:** Choose from all words in test set
- **50 (SVT/SVTP):** Choose from 50-word lexicon per image

Modern methods report "None" (unconstrained) accuracy as primary metric.

## State of the Art

### Regular Text Benchmarks

| Method | Year | IIIT5K | SVT | IC13 |
|--------|------|--------|-----|------|
| CRNN | 2015 | 78.2% | 80.8% | 86.7% |
| ASTER | 2018 | 93.4% | 89.5% | 91.8% |
| ABINet | 2021 | 97.4% | 93.5% | 97.2% |
| PARSeq | 2022 | 97.0% | 93.6% | 97.5% |

### Irregular Text Benchmarks

| Method | Year | IC15 | SVTP | CUTE80 |
|--------|------|------|------|--------|
| CRNN | 2015 | 66.8% | 64.9% | 54.9% |
| ASTER | 2018 | 76.1% | 78.5% | 79.5% |
| ABINet | 2021 | 86.0% | 89.3% | 89.2% |
| PARSeq | 2022 | 86.5% | 88.9% | 92.2% |

Performance on irregular text (IC15, SVTP, CUTE80) demonstrates each model's ability to handle distortion, perspective, and curvature.

## Evolution Timeline

**2015-2016: CTC Era**
- CRNN (2015): CNN + BiLSTM + CTC
- Simple and effective baseline
- Limited handling of irregular text

**2017-2018: Attention Era**
- ASTER (2018): STN rectification + attention decoder
- Focused Attention Network (2017)
- Dramatic improvement on curved/distorted text

**2019-2020: Transformer Era**
- SAR (2019): Show, Attend and Read
- SCATTER (2020): Selective context attention
- Multi-head attention mechanisms

**2021-2022: Modern Era**
- ABINet (2021): Vision + language model fusion
- PARSeq (2022): Permutation language modeling
- State-of-the-art accuracy with unified architectures

## Recognition Models

| Model | Type | Key Feature | Best For |
|-------|------|-------------|----------|
| [**CRNN**](crnn.md) | CTC | Simple baseline | Fast inference, regular text |
| [**ASTER**](aster.md) | Attention | STN rectification | Irregular/curved text |
| [**ABINet**](abinet.md) | Hybrid | Language model | Highest accuracy, spelling correction |
| [**PARSeq**](parseq.md) | Transformer | Permutation LM | Unified AR/NAR, strong accuracy |

## See Also

- [**Scene Text Detection**](../detection/overview.md) — Locating text regions
- [**End-to-End Scene Text**](../end-to-end/overview.md) — Joint detection and recognition
- [**TrOCR**](../../deep-learning/transformer-based/trocr.md) — Transformer-based OCR for documents
- [**PaddleOCR**](../../deep-learning/cnn-attention/paddleocr.md) — Production OCR with scene text support
