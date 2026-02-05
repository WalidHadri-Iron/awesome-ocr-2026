# HTR-Flor

> Handwritten Text Recognition model using gated convolutional layers and CTC loss, designed for full-page HTR.

| | |
|---|---|
| **Developer** | Arthur Flor de Sousa (University of Brasilia) |
| **GitHub** | [arthurflor23/handwritten-text-recognition](https://github.com/arthurflor23/handwritten-text-recognition) |
| **License** | MIT |
| **Framework** | TensorFlow/Keras |
| **Key Paper** | "HTR-Flor: A Deep Learning System for Offline Handwritten Text Recognition" (2020) |

---

## Overview

HTR-Flor is a handwritten text recognition system that implements a gated CNN architecture with CTC loss for line-level and paragraph-level text recognition. The project provides a complete HTR pipeline including data preprocessing, model training, and evaluation, making it accessible for researchers and practitioners working on handwriting recognition.

The model is notable for its relatively simple architecture that achieves competitive results on standard benchmarks, and for providing a well-structured codebase that serves as a learning resource for HTR.

---

## Architecture

```
Input: Text Line Image (normalized height)
      ↓
┌──────────────────────────────┐
│  Convolutional Blocks         │
│  ┌────────────────────────┐  │
│  │ Conv2D + BatchNorm     │  │
│  │ + PReLU                │  │
│  │ + MaxPool              │  │
│  │ × 5 blocks             │  │
│  └────────────────────────┘  │
└──────────────────────────────┘
      ↓
┌──────────────────────────────┐
│  Gated Convolutional Layers   │
│  ┌────────────────────────┐  │
│  │ Conv A (features)      │  │
│  │ Conv B (gate, sigmoid) │  │
│  │                        │  │
│  │ Output = A ⊙ σ(B)     │  │
│  │ × 2 layers             │  │
│  └────────────────────────┘  │
└──────────────────────────────┘
      ↓
┌──────────────────────────────┐
│  Bidirectional LSTM           │
│  (2 layers, 256 units)       │
└──────────────────────────────┘
      ↓
┌──────────────────────────────┐
│  Dense + CTC Loss             │
└──────────────────────────────┘
      ↓
Text Output
```

### Gated Convolutions

The key architectural feature:

```
Input Feature Map
      ↓
  ┌───────────┬───────────┐
  │ Conv A    │ Conv B    │
  │ (linear)  │ (sigmoid) │
  │           │    σ(·)   │
  └───────────┴───────────┘
       ↓            ↓
  Feature Map × Gate Map
       ↓
  Output = A ⊙ σ(B)
```

Benefits:
- Gates control information flow
- Suppress noisy features
- Emphasize relevant strokes
- Better gradient flow than standard convolutions

---

## Installation

```bash
git clone https://github.com/arthurflor23/handwritten-text-recognition.git
cd handwritten-text-recognition
pip install -r requirements.txt
```

---

## Quick Start

### Training

```python
from src.network.model import HTRModel

# Create model
model = HTRModel(
    architecture='flor',
    input_size=(1024, 128, 1),
    vocab_size=80,
)

# Train
model.compile(learning_rate=0.001)
model.fit(
    x=train_images,
    y=train_labels,
    epochs=1000,
    batch_size=16,
)
```

### Prediction

```python
# Load trained model
model = HTRModel(architecture='flor', input_size=(1024, 128, 1))
model.load_checkpoint('checkpoint/flor_iam.hdf5')

# Predict
predictions = model.predict(images)
for pred in predictions:
    print(pred)
```

### Using Pre-trained Models

```bash
# Download pre-trained weights for IAM
# Available at the project repository

# Evaluate on IAM test set
python src/main.py --source=iam --transform --test
```

---

## Supported Datasets

| Dataset | Type | Preprocessing |
|---------|------|---------------|
| **IAM** | English handwriting | Built-in loader |
| **RIMES** | French handwriting | Built-in loader |
| **Bentham** | Historical English | Built-in loader |
| **George Washington** | Historical English | Built-in loader |
| **Saint Gall** | Medieval Latin | Built-in loader |

### Data Preprocessing

```python
# Built-in data augmentation
from src.data.generator import DataGenerator

generator = DataGenerator(
    source='iam',
    batch_size=16,
    partition='train',
    transforms=True,  # Enable augmentation
)
```

Augmentations include:
- Elastic distortion
- Dilation/erosion
- Random brightness
- Grid distortion

---

## Performance

### IAM Dataset

| Model | CER | WER |
|-------|-----|-----|
| Puigcerver (2017) | 3.8% | 12.2% |
| **HTR-Flor** | 3.5% | 11.5% |
| TrOCR-Base | 3.4% | 11.8% |

*Line-level, writer-independent evaluation*

### Cross-Dataset

| Dataset | CER | WER |
|---------|-----|-----|
| IAM | 3.5% | 11.5% |
| RIMES | 2.8% | 9.2% |
| Bentham | 4.8% | 16.3% |
| Washington | 3.2% | 10.8% |

---

## Training Configuration

| Parameter | Value |
|-----------|-------|
| **Input size** | 1024 × 128 (width × height) |
| **Batch size** | 16 |
| **Optimizer** | RMSprop |
| **Learning rate** | 0.001 |
| **Epochs** | 1000 (with early stopping) |
| **Augmentation** | Elastic distortion, dilation/erosion |

---

## Strengths

1. **Simple architecture** — Easy to understand and modify
2. **Gated convolutions** — Effective feature selection
3. **Multi-dataset** — Pre-built loaders for 5 datasets
4. **Complete pipeline** — Data loading → training → evaluation
5. **Well-documented** — Good code structure, tutorials
6. **MIT license** — Permissive licensing
7. **Educational** — Good learning resource for HTR

---

## Weaknesses

1. **TensorFlow** — Less popular for current OCR research
2. **Line-level only** — No page-level segmentation
3. **Accuracy** — Below state-of-the-art transformer models
4. **No pre-training** — Trained from scratch on each dataset
5. **English-centric** — Primarily tested on Latin scripts
6. **Speed** — Not optimized for production inference

---

## Best For

- **Learning HTR** — Educational resource with clear code
- **Benchmark baseline** — Solid reference implementation
- **Historical documents** — Tested on multiple historical datasets
- **Research** — Easy to modify architecture
- **Latin scripts** — English, French, German handwriting
- **Small datasets** — Works with limited training data

---

## See Also

- [Handwriting Overview](overview.md) — HTR landscape
- [SimPLeTR](simpletr.md) — Transformer-based alternative
- [TrOCR](../transformer-based/trocr.md) — Pre-trained transformer HTR
- [Classical Handwriting](../../pre-deep-learning/classical-handwriting/overview.md) — Pre-DL methods
