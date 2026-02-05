# Calamari

> Research-grade OCR engine with cross-fold training and voter-based ensemble decoding.

| | |
|---|---|
| **Developer** | Christoph Wick et al. (University of Wuerzburg) |
| **GitHub** | [Calamari-OCR/calamari](https://github.com/Calamari-OCR/calamari) |
| **License** | Apache 2.0 |
| **Language** | Python (TensorFlow) |
| **First Release** | 2018 |
| **Key Paper** | "Calamari - A High-Performance Tensorflow-based Deep Learning Package for OCR" (2018) |

---

## Overview

Calamari is an OCR line recognition engine designed for high-accuracy use cases, particularly historical document recognition and research. Its distinguishing feature is built-in support for cross-fold training and confidence voting, where multiple independently trained models vote on each prediction to reduce error rates.

The name "Calamari" refers to the squid genus — a nod to its tentacle-like multi-model approach.

---

## Architecture

### Recognition Pipeline

```
Text Line Image
      ↓
┌─────────────────────┐
│  Preprocessing      │
│  • Height normalize │
│  • Data augmentation│
└─────────────────────┘
      ↓
┌─────────────────────┐
│  CNN Feature        │
│  Extractor          │
│  (configurable)     │
└─────────────────────┘
      ↓
┌─────────────────────┐
│  Bidirectional LSTM │
│  (2 layers)         │
└─────────────────────┘
      ↓
┌─────────────────────┐
│  CTC Decoder        │
└─────────────────────┘
      ↓
Character Probabilities
```

### Ensemble Voting

Calamari's key innovation:

```
Model 1: "The quick brown fox"    conf: 0.92
Model 2: "The quicx brown fox"    conf: 0.88
Model 3: "The quick brown fox"    conf: 0.94
Model 4: "The quick brwon fox"    conf: 0.86
Model 5: "The quick brown fox"    conf: 0.91

Confidence Voter → "The quick brown fox"  conf: 0.97

Per-position voting reduces individual model errors
```

### Cross-Fold Training

```
Training Data (5 folds):
┌──────┬──────┬──────┬──────┬──────┐
│ F1   │ F2   │ F3   │ F4   │ F5   │
└──────┴──────┴──────┴──────┴──────┘

Model 1: Train on F2-F5, validate on F1
Model 2: Train on F1,F3-F5, validate on F2
Model 3: Train on F1-F2,F4-F5, validate on F3
Model 4: Train on F1-F3,F5, validate on F4
Model 5: Train on F1-F4, validate on F5

Result: 5 diverse models → ensemble prediction
```

---

## Installation

```bash
# Install from PyPI
pip install calamari-ocr

# With GPU support (TensorFlow GPU)
pip install calamari-ocr tensorflow-gpu
```

---

## Quick Start

### Prediction

```bash
# Single model prediction
calamari-predict \
    --checkpoint model.ckpt \
    --files *.png

# Ensemble prediction (voter)
calamari-predict \
    --checkpoint model_fold_*.ckpt \
    --files *.png
```

### Python API

```python
from calamari_ocr.ocr.predict.predictor import Predictor
from calamari_ocr.ocr import SavedCalamariModel

# Load model(s)
predictor = Predictor.from_checkpoint(
    SavedCalamariModel('model_fold_0'),
    SavedCalamariModel('model_fold_1'),
    SavedCalamariModel('model_fold_2'),
)

# Predict
for sample in predictor.predict_raw(['image1.png', 'image2.png']):
    print(sample.outputs.best_prediction.sentence)
    print(sample.outputs.best_prediction.avg_char_probability)
```

---

## Training

### Basic Training

```bash
calamari-train \
    --train.images "train/*.png" \
    --train.gt_extension .gt.txt \
    --trainer.epochs 100 \
    --trainer.output_dir output/
```

### Cross-Fold Training

```bash
calamari-cross-fold-train \
    --train.images "train/*.png" \
    --train.gt_extension .gt.txt \
    --trainer.epochs 100 \
    --n_folds 5 \
    --trainer.output_dir output/
```

### Training Data Format

```
train/
├── line_001.png          # Text line image
├── line_001.gt.txt       # "Ground truth text"
├── line_002.png
├── line_002.gt.txt
└── ...
```

### Network Configuration

```bash
# Custom network architecture
calamari-train \
    --network.conv [40,60] \
    --network.lstm [200] \
    --network.dropout 0.5 \
    --train.images "train/*.png"
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--network.conv` | [40, 60] | CNN filter sizes |
| `--network.lstm` | [200] | LSTM hidden units |
| `--network.dropout` | 0.5 | Dropout rate |
| `--trainer.learning_rate` | 1e-3 | Initial learning rate |

---

## Confidence Voting

### How It Works

The confidence voter aligns multiple CTC outputs:

```
Step 1: Decode each model's output
Step 2: Align sequences (CTC alignment)
Step 3: At each position, compare character probabilities
Step 4: Select highest-confidence character
Step 5: Compute overall confidence
```

### Voting Strategies

| Strategy | Description |
|----------|-------------|
| **Confidence** | Weight by per-character confidence (default) |
| **Sequence** | Weight by full-sequence probability |
| **Majority** | Simple majority vote |

### Error Reduction

| Models | Typical CER | Relative Improvement |
|--------|-------------|---------------------|
| 1 model | 3.0% | Baseline |
| 3 models | 2.2% | 27% |
| 5 models | 1.8% | 40% |
| 7 models | 1.6% | 47% |

*Diminishing returns after ~5 models*

---

## Data Augmentation

Built-in augmentation for training:

| Augmentation | Description |
|-------------|-------------|
| **Line degradation** | Simulate print quality |
| **Geometric** | Rotation, scaling |
| **Morphological** | Erosion, dilation |
| **Noise** | Gaussian, salt-and-pepper |

```bash
calamari-train \
    --train.images "train/*.png" \
    --augmentation.n_augmentations 5
```

---

## Performance

### Benchmarks

| Dataset | Single Model | 5-Fold Ensemble |
|---------|-------------|-----------------|
| ICDAR 2019 HTR | CER 4.8% | CER 3.2% |
| IAM Handwriting | CER 5.2% | CER 3.6% |
| GT4HistOCR | CER 2.1% | CER 1.4% |
| RIMES French | CER 3.9% | CER 2.7% |

*Character Error Rate (lower is better)*

---

## Strengths

1. **Ensemble voting** — Built-in multi-model confidence voting
2. **Cross-fold training** — Automated diverse model training
3. **Research quality** — Well-documented academic origin
4. **Historical documents** — Tested on degraded materials
5. **Confidence scores** — Reliable per-character confidence
6. **Reproducibility** — Deterministic training configuration
7. **Data augmentation** — Built-in line degradation

---

## Weaknesses

1. **Line-level only** — No text detection or layout analysis
2. **TensorFlow** — Less popular than PyTorch in current OCR research
3. **Speed** — Ensemble is slow (N× single model)
4. **No scene text** — Designed for document lines only
5. **Community** — Smaller user base than Tesseract or EasyOCR
6. **Preprocessing** — Requires pre-segmented text lines

---

## Best For

- **High-accuracy OCR** — When accuracy is paramount
- **Historical documents** — Degraded, noisy materials
- **Research** — Reproducible experiments
- **Handwriting recognition** — With appropriate training
- **Quality assurance** — Confidence scores for verification
- **Competition entries** — Ensemble boosts benchmark scores

---

## See Also

- [CNN-LSTM-CTC Overview](overview.md) — Architecture details
- [Kraken](kraken.md) — Similar research focus, different strengths
- [Tesseract v4-v5](tesseract-v4-v5.md) — General-purpose alternative
- [OCRopus](../../pre-deep-learning/statistical-sequence/ocropus.md) — Earlier research OCR
