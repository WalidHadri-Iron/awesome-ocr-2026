# PARSeq

> Permutation Language Modeling for scene text recognition — a unified autoregressive and non-autoregressive framework.

| Property | Value |
|----------|-------|
| **Developer** | Bautista & Atienza (De La Salle University) |
| **Paper** | "Scene Text Recognition with Permuted Autoregressive Sequence Models" (ECCV 2022) |
| **GitHub** | baudm/parseq |
| **License** | Apache 2.0 |
| **Framework** | PyTorch |

## Overview

PARSeq (Permutation Autoregressive Sequence) is a unified framework that bridges autoregressive (AR) and non-autoregressive (NAR) text recognition through permutation language modeling. Unlike traditional methods that commit to either sequential decoding (slow but accurate) or parallel decoding (fast but less accurate), PARSeq trains on all possible character orderings, enabling it to perform both AR and NAR inference from a single model.

The key innovation is training with random permutations of the target sequence. By learning to predict characters in any order — left-to-right, right-to-left, or arbitrary permutations — the model develops robust internal representations that work equally well for sequential and parallel decoding. At inference, PARSeq can adaptively choose the decoding strategy: AR for maximum accuracy or NAR for speed. This flexibility, combined with a pure transformer architecture, achieves state-of-the-art results while maintaining simplicity.

## Architecture

```
Input Image
(H x W x 3)
    |
    v
┌──────────────────────────────────────────┐
│ VISION ENCODER                            │
│                                          │
│  ResNet-18/34 Backbone (first 3 stages) │
│  → Feature Map (H/8 x W/8 x 512)        │
│  ↓                                       │
│  Flatten spatial dimensions              │
│  → Sequence (H/8 * W/8, 512)            │
│  ↓                                       │
│  Learnable 2D Position Encoding         │
│  → Position-aware features              │
│  ↓                                       │
│  Transformer Encoder (12 layers)        │
│  → Visual Context (seq_len, d_model)    │
└──────────┬───────────────────────────────┘
           |
           v
┌──────────────────────────────────────────┐
│ PERMUTATION LANGUAGE MODEL DECODER       │
│                                          │
│  Input: Character queries + permutation │
│         [SOS, c_π(1), c_π(2), ..., EOS] │
│         (permuted order during training) │
│  ↓                                       │
│  Character Embeddings                    │
│  + Learned Position Embeddings          │
│  ↓                                       │
│  Transformer Decoder (12 layers)        │
│  ├─ Self-attention (causal masking)     │
│  ├─ Cross-attention (to visual context) │
│  └─ Feed-forward                         │
│  ↓                                       │
│  Linear Projection                       │
│  → Character Logits (max_len x vocab)   │
└──────────┬───────────────────────────────┘
           |
           v
   ┌───────────────┐
   │ TRAINING:     │
   │ Random        │
   │ Permutation   │
   │ of target     │
   │ sequence      │
   └───────┬───────┘
           |
   ┌───────────────┴───────────────┐
   |                               |
   v                               v
INFERENCE (AR):               INFERENCE (NAR):
Left-to-right                 Parallel prediction
autoregressive                all characters at once
decoding                      (faster, slightly lower accuracy)
```

## Permutation Language Modeling

The core innovation is training with all possible orderings:

**Traditional AR (left-to-right only):**
```
Target: "CAT"
Training: Predict C, then A given C, then T given CA
Only learns left-to-right dependencies
```

**Traditional NAR (parallel only):**
```
Target: "CAT"
Training: Predict C, A, T simultaneously
No sequential context, lower accuracy
```

**PARSeq (permutation-based):**
```
Target: "CAT"

Training examples (random permutations):
1. C → A → T  (left-to-right)
2. T → A → C  (right-to-left)
3. A → C → T  (middle-first)
4. C → T → A  (arbitrary order)
... (many more permutations)

Model learns to predict any character given any subset of other characters
```

**Benefits:**
- Model sees all possible prediction orders
- Learns robust character representations
- Can decode in any order at inference
- Same model supports AR and NAR inference

## Training Algorithm

**Permutation Sampling:**

During each training step:

1. Sample a random permutation π of character indices [1, 2, ..., L]
2. Reorder target sequence: y' = [y_π(1), y_π(2), ..., y_π(L)]
3. Train model to predict y' autoregressively in permuted order
4. Apply causal masking according to permutation

**Example:**
```
Original target: "HELLO"
Indices: [1, 2, 3, 4, 5]

Random permutation π: [3, 1, 5, 2, 4]
Reordered target: "LEOHL"

Training steps:
- Predict 'L' (position 3) from image only
- Predict 'E' (position 1) from image + 'L' at position 3
- Predict 'O' (position 5) from image + 'L' at 3 + 'E' at 1
- Predict 'H' (position 2) from image + 'L', 'E', 'O'
- Predict 'L' (position 4) from image + all previous characters
```

**Causal Masking:**
The decoder uses a permutation-specific attention mask that allows attending only to previously decoded positions in the current permutation:

```
For permutation [3, 1, 5, 2, 4]:

Attention mask (1 = attend, 0 = masked):
     3  1  5  2  4
3  [ 1  0  0  0  0 ]  (predict pos 3: see nothing)
1  [ 1  1  0  0  0 ]  (predict pos 1: see pos 3)
5  [ 1  1  1  0  0 ]  (predict pos 5: see 3, 1)
2  [ 1  1  1  1  0 ]  (predict pos 2: see 3, 1, 5)
4  [ 1  1  1  1  1 ]  (predict pos 4: see all previous)
```

## Inference Modes

**Autoregressive (AR) Decoding:**
```python
# Left-to-right, highest accuracy
result = model.generate(image, mode='autoregressive')
# Equivalent to standard transformer decoder
```

**Non-Autoregressive (NAR) Decoding:**
```python
# All positions in parallel, faster
result = model.generate(image, mode='non-autoregressive')
# Single forward pass, ~10x faster
```

**Iterative Refinement:**
```python
# Hybrid: NAR initialization + AR refinement
result = model.generate(image, mode='iterative', num_iters=3)
# Balance speed and accuracy
```

**Cloze (Fill-in-the-blank):**
```python
# Model can fill missing characters
partial = "H_LL_"
result = model.generate(image, mode='cloze', template=partial)
# Predicts missing positions only
```

## Performance

### Scene Text Benchmarks

| Dataset | PARSeq | ABINet | ASTER | CRNN |
|---------|--------|--------|-------|------|
| **IIIT5K** | 97.0% | 97.4% | 93.4% | 78.2% |
| **SVT** | 93.6% | 93.5% | 89.5% | 80.8% |
| **IC13** | 97.5% | 97.2% | 91.8% | 86.7% |
| **IC15** | 86.5% | 86.0% | 76.1% | 66.8% |
| **SVTP** | 88.9% | 89.3% | 78.5% | 64.9% |
| **CUTE80** | 92.2% | 89.2% | 79.5% | 54.9% |

**Key Observations:**
- Competitive or superior to ABINet across benchmarks
- Particularly strong on curved text (CUTE80: 92.2%)
- Simpler architecture than ABINet (single model vs. three)
- Slight trade-off on some datasets, but overall excellent

### Speed Comparison

| Model | Inference Mode | FPS (GPU) |
|-------|----------------|-----------|
| PARSeq | NAR | 180 |
| PARSeq | AR | 45 |
| ABINet | AR (3 iters) | 30 |
| ASTER | AR (attention) | 35 |
| CRNN | CTC | 100+ |

**NAR mode provides 4x speedup over AR with only 1-2% accuracy drop**

### Ablation: Permutation Training

| Training Method | IC15 Accuracy |
|-----------------|---------------|
| Left-to-right only | 83.2% |
| Right-to-left only | 82.8% |
| Random permutations | 86.5% |

Permutation training adds 3-4% accuracy over single-direction training.

## Code Example

### Using PARSeq

```python
import torch
from parseq import PARSeq

# Initialize model
model = PARSeq.load_from_checkpoint('parseq.ckpt')
model.eval()

# Prepare image
from PIL import Image
from parseq.transforms import build_transforms

transform = build_transforms(height=32, width=128)
image = Image.open('text.jpg').convert('RGB')
image_tensor = transform(image).unsqueeze(0)

# Inference (autoregressive)
with torch.no_grad():
    text = model(image_tensor, mode='ar')
    print(f"Recognized (AR): {text[0]}")

# Inference (non-autoregressive, faster)
with torch.no_grad():
    text_nar = model(image_tensor, mode='nar')
    print(f"Recognized (NAR): {text_nar[0]}")
```

### Training with Custom Data

```python
from parseq import PARSeq
from pytorch_lightning import Trainer

# Initialize model
model = PARSeq(
    num_classes=37,  # 0-9 + a-z + special tokens
    max_length=25,
    d_model=384,
    nhead=8,
    num_encoder_layers=12,
    num_decoder_layers=12
)

# Train with permutation augmentation
trainer = Trainer(gpus=1, max_epochs=100)
trainer.fit(model, train_dataloader, val_dataloader)
```

## Strengths

- **Unified framework:** Single model for AR and NAR inference
- **State-of-the-art accuracy:** Competitive with ABINet, simpler architecture
- **Flexible inference:** Choose speed vs. accuracy trade-off at runtime
- **Permutation training:** More robust than unidirectional training
- **Pure transformer:** No CNN-RNN hybrid, clean architecture
- **Strong on curved text:** Excellent CUTE80 performance (92.2%)
- **Open source:** Well-documented PyTorch implementation
- **Fast NAR mode:** 180 FPS enables real-time applications

## Weaknesses

- **Training complexity:** Permutation sampling requires careful implementation
- **Memory intensive:** Transformer decoder requires significant VRAM
- **Longer training time:** Permutations increase training iterations
- **No explicit rectification:** Unlike ASTER, no STN for curved text
- **Fixed vocabulary:** Cannot easily add new characters without retraining
- **Larger model size:** 12-layer transformer is heavier than CRNN
- **NAR accuracy drop:** 1-2% lower than AR mode

## Best For

- **Production systems:** Flexible AR/NAR inference suits various requirements
- **Real-time applications:** NAR mode provides speed without major accuracy loss
- **Curved/irregular text:** Strong performance on challenging benchmarks
- **Research baseline:** Modern transformer architecture for comparison
- **High-accuracy tasks:** AR mode achieves state-of-the-art results
- **Multi-lingual OCR:** Pure transformer generalizes well across languages
- **Edge cases:** Permutation training improves robustness
- **Hybrid scenarios:** Can use NAR for easy images, AR for hard ones

## Innovation and Impact

**Key Contributions:**

1. **Permutation Language Modeling:** First application to scene text recognition
2. **Unified AR/NAR:** Single model supports multiple inference modes
3. **Pure Transformer:** Demonstrates transformers alone suffice (no CNN-RNN)
4. **Strong Empirical Results:** Achieves state-of-the-art on multiple benchmarks

**Influence:**

PARSeq demonstrated that:
- Scene text recognition doesn't require complex multi-model architectures
- Permutation training significantly improves robustness
- Transformers can handle both vision and language aspects
- AR/NAR trade-off can be made at inference time, not design time

## See Also

- [Scene Text Recognition Overview](overview.md) — Recognition methods and benchmarks
- [CRNN](crnn.md) — CTC-based baseline
- [ASTER](aster.md) — STN + attention for irregular text
- [ABINet](abinet.md) — Vision + language model fusion
- [TrOCR](../../deep-learning/transformer-based/trocr.md) — Transformer OCR for documents
