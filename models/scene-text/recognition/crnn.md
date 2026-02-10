# CRNN

> CNN + BiLSTM + CTC: the foundational architecture for sequence-based scene text recognition.

| Property | Value |
|----------|-------|
| **Developer** | Shi et al. (Media Intelligence Lab, Shanghai Jiao Tong University) |
| **Paper** | "An End-to-End Trainable Neural Network for Image-based Sequence Recognition" (TPAMI 2017) |
| **Initial Release** | arXiv 2015 |
| **GitHub** | bgshih/crnn (Torch), meijieru/crnn.pytorch (PyTorch) |
| **License** | MIT |
| **Framework** | PyTorch, TensorFlow, ONNX |

## Overview

CRNN (Convolutional Recurrent Neural Network) is the foundational architecture for scene text recognition that established the CNN + RNN + CTC pipeline still widely used today. Published in 2015 (arxiv) and extended in 2017 (TPAMI), CRNN was revolutionary for being the first end-to-end trainable model that could handle variable-length text sequences without character-level segmentation.

The architecture combines three key components: CNNs extract visual features from text images, bidirectional LSTMs model sequential dependencies across the feature sequence, and CTC (Connectionist Temporal Classification) enables training without requiring character-level alignment annotations. This elegant design makes CRNN simple, effective, and fast — qualities that have made it a standard baseline in scene text recognition research and a popular choice for production systems.

## Architecture

```
Input Image
(H x 32 x W)
    |
    v
┌─────────────────────────────────────────┐
│ CNN Feature Extractor (7 layers)        │
│                                         │
│  Conv 3x3, 64  → MaxPool 2x2           │
│  Conv 3x3, 128 → MaxPool 2x2           │
│  Conv 3x3, 256                          │
│  Conv 3x3, 256 → MaxPool 2x1 (stride)  │
│  Conv 3x3, 512 → BN                     │
│  Conv 3x3, 512 → BN                     │
│  Conv 3x3, 512 → MaxPool 2x1 (stride)  │
└──────────────┬──────────────────────────┘
               |
               v
        Feature Map
        (1 x W/4 x 512)
               |
               v (reshape to sequence)
        Feature Sequence
        (W/4 x 512)
               |
               v
┌─────────────────────────────────────────┐
│ Bidirectional LSTM (2 layers)           │
│                                         │
│  BiLSTM: 256 hidden units per direction │
│  BiLSTM: 256 hidden units per direction │
│  → Output: (W/4 x 512)                  │
└──────────────┬──────────────────────────┘
               |
               v
┌─────────────────────────────────────────┐
│ Linear Projection                        │
│  512 → num_classes                       │
└──────────────┬──────────────────────────┘
               |
               v
      Per-frame Predictions
      (W/4 x num_classes)
               |
               v
┌─────────────────────────────────────────┐
│ CTC Decoding                             │
│  - Best path decoding                    │
│  - Beam search decoding                  │
│  - Collapse repeats                      │
│  - Remove blank tokens                   │
└──────────────┬──────────────────────────┘
               |
               v
       Character Sequence
       "HELLO"
```

## Key Components

### 1. Convolutional Layers

The CNN extracts a sequence of feature vectors from the input image. Unlike classification CNNs that produce a single global feature vector, CRNN's CNN preserves spatial structure along the width dimension:

```
Input:   32 x 128 (height x width)
         ↓
Conv1:   32 x 128 x 64
         ↓ (2x2 pool)
Conv2:   16 x 64 x 128
         ↓ (2x2 pool)
Conv3:   8 x 32 x 256
         ↓ (2x1 pool - vertical only)
Conv4:   4 x 32 x 256
         ↓ (2x1 pool - vertical only)
Output:  1 x 32 x 512

Result: 32 feature vectors, each representing a vertical slice
```

The 2x1 pooling in later layers compresses height while preserving width, crucial for maintaining horizontal sequence information.

### 2. Recurrent Layers

Bidirectional LSTM processes the feature sequence in both directions:

```
Forward LSTM:  →  →  →  →  →  →  →
               H  E  L  L  O  .  .

Backward LSTM: ←  ←  ←  ←  ←  ←  ←
               .  .  O  L  L  E  H

Concatenate outputs → context-aware features
```

Each position's output incorporates information from the entire sequence, enabling the model to disambiguate characters based on context.

### 3. CTC Loss and Decoding

CTC enables training without character-level segmentation by introducing a "blank" token:

**Training:**
```
Ground truth: "CAT"
Network outputs per frame: [-, C, -, A, A, -, T, T, T, -]
CTC loss: Sum over all valid alignments that collapse to "CAT"
```

**Inference (Best Path Decoding):**
```
Raw output:    [C, C, -, A, A, T, T, -, T]
Collapse:      [C, -, A, T, -, T]
Remove blanks: [C, A, T, T]
Final output:  "CATT"
```

**Beam Search Decoding:**
For better accuracy, beam search explores multiple alignment paths simultaneously, often improving results by 1-2%.

## Training

**Datasets:**
- **Synthetic Data:** MJSynth (9M images) or SynthText for pre-training
- **Real Data:** ICDAR 2013, ICDAR 2015, SVT, IIIT5K for fine-tuning

**Data Augmentation:**
- Random cropping and padding
- Aspect ratio variation
- Elastic distortion (simulates irregular text)

**Training Details:**
- **Input size:** 32 x 100 (height x width, variable width via padding)
- **Optimizer:** ADADELTA (original paper) or Adam
- **Batch size:** 32-128
- **Learning rate:** 1.0 (ADADELTA) or 1e-3 (Adam)
- **Epochs:** 100K-200K iterations

**Loss Function:**
```
CTC Loss: -log P(label | image)

Where P(label | image) sums over all valid alignments
that collapse to the target label sequence
```

## Performance

### Regular Text Benchmarks

| Dataset | Accuracy |
|---------|----------|
| **IIIT5K** (3,000 words) | 78.2% |
| **SVT** (647 words) | 80.8% |
| **IC13** (1,015 words) | 86.7% |

### Irregular Text Benchmarks

| Dataset | Accuracy |
|---------|----------|
| **IC15** (2,077 words) | 66.8% |
| **SVTP** (645 words) | 64.9% |
| **CUTE80** (288 words) | 54.9% |

**Observations:**
- Strong performance on regular, horizontal text
- Significant accuracy drop on irregular text (perspective, curved)
- No rectification mechanism to handle distortion
- Fast inference: ~100 FPS on GPU for batch size 32

## Code Example

### Basic Usage (PyTorch)

```python
import torch
from crnn import CRNN

# Initialize model
alphabet = '0123456789abcdefghijklmnopqrstuvwxyz'
model = CRNN(imgH=32, nc=1, nclass=len(alphabet)+1, nh=256)
model.load_state_dict(torch.load('crnn.pth'))
model.eval()

# Prepare image
from PIL import Image
import torchvision.transforms as transforms

image = Image.open('text.jpg').convert('L')  # grayscale
transformer = transforms.Compose([
    transforms.Resize((32, 100)),
    transforms.ToTensor(),
    transforms.Normalize((0.5,), (0.5,))
])
image = transformer(image).unsqueeze(0)

# Inference
with torch.no_grad():
    preds = model(image)  # (seq_len, batch_size, num_classes)

# CTC Decode
from torch.nn.functional import log_softmax

preds = log_softmax(preds, dim=2)
preds = preds.squeeze(1)  # (seq_len, num_classes)

# Best path decoding
pred_indices = torch.argmax(preds, dim=1)  # (seq_len,)
char_list = []
for i in range(len(pred_indices)):
    if pred_indices[i] != 0 and (i == 0 or pred_indices[i] != pred_indices[i-1]):
        char_list.append(alphabet[pred_indices[i]-1])
result = ''.join(char_list)
print(f"Recognized: {result}")
```

### Using with EasyOCR

EasyOCR's recognition module is based on CRNN:

```python
import easyocr

reader = easyocr.Reader(['en'], gpu=True)
result = reader.readtext('image.jpg', detail=0)
print(result)  # List of recognized text strings
```

## Strengths

- **Simple architecture:** Easy to understand, implement, and debug
- **No segmentation required:** CTC eliminates need for character-level annotations
- **Variable-length sequences:** Handles text of any length without padding tricks
- **Fast inference:** Lightweight CNN and LSTM enable real-time performance
- **End-to-end trainable:** Single loss function, no multi-stage training
- **Strong baseline:** Competitive accuracy on regular text benchmarks
- **Wide adoption:** Foundation for many modern recognizers (STAR-Net, Rosetta, etc.)
- **Flexible vocabulary:** Easily adapts to different character sets

## Weaknesses

- **No rectification:** Cannot handle perspective distortion or curved text
- **CTC limitations:** Conditional independence assumption ignores language context
- **Irregular text accuracy:** Performance degrades significantly on curved/rotated text
- **Fixed image height:** 32-pixel height may lose detail for high-resolution text
- **No attention mechanism:** Cannot focus on specific image regions per character
- **Vocabulary size:** Adding new characters requires retraining the final layer
- **BiLSTM bottleneck:** Sequential processing prevents full parallelization
- **No language modeling:** Purely vision-based, no linguistic priors

## Best For

- **Production baselines:** Fast, reliable performance for regular scene text
- **Regular text recognition:** Horizontal, well-aligned text in natural scenes
- **Real-time applications:** Speed-critical systems requiring low latency
- **Research comparisons:** Standard baseline for evaluating new methods
- **Limited training data:** Simpler architecture trains faster than attention models
- **Educational purposes:** Clear architecture ideal for learning sequence recognition
- **Receipt/form OCR:** Structured documents with mostly horizontal text
- **Embedded systems:** Lightweight model suitable for mobile/edge deployment

## Variants and Extensions

**Popular Improvements:**

- **RARE (2016):** CRNN + Spatial Transformer Network for rectification
- **STAR-Net (2016):** CRNN + STN, similar to RARE
- **Rosetta (Facebook, 2018):** CRNN-style architecture for document OCR
- **GRCNN (2017):** Gated recurrent CNN replacing LSTM for speed
- **R²AM (2019):** CRNN + recursive refinement mechanism

## Historical Impact

CRNN was groundbreaking for several reasons:

1. **First end-to-end sequence recognizer:** Eliminated multi-stage pipelines
2. **CTC adoption:** Popularized CTC for text recognition
3. **Architecture simplicity:** Proved complex is not always better
4. **Lasting influence:** CNN+RNN+CTC pattern still used in 2024-2025

Despite being nearly a decade old, CRNN remains relevant as a fast, simple baseline and continues to be deployed in production systems where speed and reliability matter more than state-of-the-art accuracy.

## See Also

- [Scene Text Recognition Overview](overview.md) — Recognition approaches and datasets
- [ASTER](aster.md) — Adds STN rectification for irregular text
- [ABINet](abinet.md) — Modern transformer with language model
- [PARSeq](parseq.md) — Permutation language model for recognition
- [EasyOCR](../../deep-learning/cnn-lstm-ctc/easyocr.md) — Uses CRNN-based recognition
