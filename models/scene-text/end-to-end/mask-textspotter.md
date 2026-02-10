# Mask TextSpotter

> Character-level instance segmentation for robust end-to-end text spotting.

| Property | Value |
|----------|-------|
| **Developer** | Lyu et al. (v1, ECCV 2018), Liao et al. (v2/v3, CVPR 2019, ECCV 2020) |
| **Paper v1** | "Mask TextSpotter: An End-to-End Trainable Neural Network for Spotting Text with Arbitrary Shapes" (ECCV 2018) |
| **Paper v3** | "Mask TextSpotter v3: Segmentation Proposal Network for Robust Scene Text Spotting" (ECCV 2020) |
| **GitHub** | MhLiao/MaskTextSpotterV3 |
| **License** | Research use |
| **Framework** | PyTorch |

## Overview

Mask TextSpotter is a series of end-to-end text spotting methods based on character-level instance segmentation. Unlike region-based methods (FOTS) that extract features from bounding boxes, Mask TextSpotter predicts a segmentation mask for each character, enabling precise localization of arbitrary-shaped text. The approach evolved across three versions, with v3 introducing a Segmentation Proposal Network (SPN) that replaces traditional Region Proposal Networks for better handling of irregular text shapes.

The core insight is that character-level segmentation provides more fine-grained information than box-based detection, particularly for curved, rotated, or overlapping text. By predicting individual character masks, the model can naturally group characters into words and handle extreme aspect ratios without the limitations of rectangular RoI operations.

## Architecture Evolution

### Version 1 (ECCV 2018)

```
Input Image
    ↓
Backbone (ResNet-50 + FPN)
    ↓
    ├─→ RPN → RoI → Mask R-CNN Head
    │                  ├─→ Character Masks
    │                  └─→ Character Classes
    └─→ Recognition Head
        └─→ Character Sequence (LSTM + Attention)

End-to-End: Character masks + Character sequences
```

**Innovation:** First to use character-level segmentation for text spotting

### Version 2 (CVPR 2019)

```
Improvements over v1:
  - Spatial Attentional Module for mask refinement
  - Character Attention Module for better grouping
  - Text boundary prediction for word separation
  - Improved recognition decoder
```

**Innovation:** Spatial and character attention mechanisms

### Version 3 (ECCV 2020)

```
Input Image
    ↓
┌────────────────────────────────────────┐
│ Backbone (ResNet-50 + FPN)             │
└──────────┬─────────────────────────────┘
           |
           v
┌────────────────────────────────────────┐
│ SEGMENTATION PROPOSAL NETWORK (SPN)    │
│  - Anchor-free proposal generation     │
│  - Handles arbitrary shapes            │
│  - Extreme aspect ratios               │
└──────────┬─────────────────────────────┘
           |
           +──────────┬─────────────┬─────────────+
           |          |             |             |
           v          v             v             v
     ┌─────────┐ ┌──────────┐ ┌─────────┐ ┌──────────────┐
     │Text     │ │Character │ │Global   │ │Recognition   │
     │Boundary │ │Masks     │ │Semantic │ │Head (LSTM)   │
     │ Map     │ │(Instance │ │ Feature │ │              │
     └─────────┘ │Seg)      │ │         │ └──────────────┘
                 └──────────┘ └─────────┘
                      |             |             |
                      v             v             v
               Character Masks + Recognition Results
                            ↓
                    Group into Words
                            ↓
                End-to-End Predictions
```

**Innovation:** Anchor-free SPN handles arbitrary shapes better than RPN

## Segmentation Proposal Network (SPN)

The key innovation in v3 is replacing RPN with SPN:

**Traditional RPN Problems:**
- Anchor-based: predefined anchor shapes limit flexibility
- Struggles with extreme aspect ratios
- Poor for irregular/curved text

**SPN Advantages:**
```
Anchor-Free Design:
  - Predicts text center points
  - Regresses to boundary points
  - No predefined anchors
  - Handles any shape/aspect ratio

Process:
1. Predict text instance center map
2. For each center, predict segmentation mask
3. Group pixels into text proposals
4. Use proposals for recognition
```

**SPN vs RPN Comparison:**

```
RPN (Bounding Box):          SPN (Segmentation Mask):
┌──────────────┐            ╭────────────╮
│  CURVED      │            │  CURVED    │
│   TEXT       │            │   TEXT     │
└──────────────┘            ╰────────────╯
(Box includes background)   (Mask fits text precisely)
```

## Character-Level Recognition

After segmentation, recognition proceeds character-by-character:

```
Character Masks (per text instance)
    ↓
Extract Character Features (RoIAlign per mask)
    ↓
Spatial Order Recovery (left-to-right sorting)
    ↓
LSTM + Attention Decoder
    ↓
Character Sequence
    ↓
Group Characters → Word-Level Output
```

**Advantages:**
- Precise feature extraction (masks exclude background)
- Natural handling of overlapping text
- Robust to nearby text interference

## Training

**Multi-Task Loss:**

```
L_total = L_SPN + L_mask + L_boundary + L_recognition

L_SPN = L_cls + L_reg
  - Classification: text center detection
  - Regression: boundary point prediction

L_mask = Binary cross-entropy (character masks)

L_boundary = Binary cross-entropy (text boundaries)

L_recognition = CTC loss (character sequences)
```

**Training Strategy:**

1. **Stage 1: Pre-train SPN**
   - Train proposal network on synthetic data
   - 100K iterations

2. **Stage 2: Joint Training**
   - Train full model end-to-end
   - Balance losses with weights
   - 200K iterations

**Data:**
- SynthText (800K synthetic images)
- ICDAR 2015, Total-Text, CTW1500 for fine-tuning

## Performance

### ICDAR 2015 End-to-End

| Model | Precision | Recall | F1 |
|-------|-----------|--------|----|
| Mask TextSpotter v1 | 91.6% | 80.7% | 85.8% |
| Mask TextSpotter v2 | 92.9% | 87.5% | 90.1% |
| Mask TextSpotter v3 | 92.1% | 88.0% | 90.0% |
| FOTS | 91.0% | 85.2% | 88.0% |

### Total-Text End-to-End (Curved)

| Model | Precision | Recall | F1 |
|-------|-----------|--------|----|
| Mask TextSpotter v1 | 74.5% | 67.0% | 70.6% |
| Mask TextSpotter v2 | 82.8% | 75.9% | 79.2% |
| Mask TextSpotter v3 | 83.5% | 78.2% | 80.8% |

### Rotated ICDAR 2013 (Rotation Robustness)

Mask TextSpotter v3 outperforms state-of-the-art by **21.9%** on rotated text.

### Key Strengths:
- Best on irregular/curved text (Total-Text)
- Excellent rotation robustness
- Handles extreme aspect ratios
- Precise localization via segmentation

## Code Example

### Using Mask TextSpotter v3

```python
import torch
from mask_textspotter import MaskTextSpotterV3

# Load model
model = MaskTextSpotterV3(
    backbone='resnet50',
    num_classes=37  # 0-9, a-z, special tokens
)
model.load_state_dict(torch.load('mask_textspotter_v3.pth'))
model.eval()

# Prepare image
from PIL import Image
import torchvision.transforms as transforms

image = Image.open('curved_text.jpg').convert('RGB')
transform = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize(mean=[0.485, 0.456, 0.406],
                        std=[0.229, 0.224, 0.225])
])
image_tensor = transform(image).unsqueeze(0)

# Inference
with torch.no_grad():
    predictions = model(image_tensor)

# Parse results
masks = predictions['masks']           # Character masks
texts = predictions['texts']           # Recognized text
boundaries = predictions['boundaries']  # Text boundaries

for mask, text in zip(masks, texts):
    print(f"Text: {text}, Mask shape: {mask.shape}")
```

### Visualizing Character Masks

```python
import matplotlib.pyplot as plt
import numpy as np

# Visualize character segmentation
fig, axes = plt.subplots(1, 3, figsize=(15, 5))

# Original image
axes[0].imshow(image)
axes[0].set_title('Original')

# Character masks
mask_overlay = np.zeros_like(image)
for i, mask in enumerate(masks):
    mask_overlay[mask > 0.5] = plt.cm.tab10(i % 10)[:3]
axes[1].imshow(mask_overlay)
axes[1].set_title('Character Masks')

# Boundary map
axes[2].imshow(boundaries[0], cmap='hot')
axes[2].set_title('Text Boundaries')

plt.show()
```

## Strengths

- **Handles arbitrary shapes:** Segmentation naturally adapts to curved, rotated, irregular text
- **Precise localization:** Character-level masks provide fine-grained boundaries
- **Robust to overlap:** Masks cleanly separate overlapping text instances
- **Extreme aspect ratios:** SPN handles very long or very short text
- **Rotation invariant:** Excellent performance on rotated text
- **State-of-the-art on curved text:** Best results on Total-Text, CTW1500
- **End-to-end trainable:** Joint optimization improves both tasks

## Weaknesses

- **Slow inference:** Character-level segmentation is computationally expensive (~3-5 FPS)
- **Complex architecture:** Multi-stage design with many components
- **Memory intensive:** Storing character masks requires significant VRAM
- **Dense text challenges:** May struggle with very densely packed text
- **Character annotation requirement:** Training requires character-level labels (or synthesis)
- **Post-processing complexity:** Grouping characters into words needs careful tuning
- **Slower than box-based methods:** 2-3x slower than FOTS

## Best For

- **Curved text applications:** Product labels, signs on cylindrical objects
- **Irregular text shapes:** Artistic text, distorted logos
- **High-accuracy requirements:** When precise localization is critical
- **Rotated text:** Arbitrary orientation handling
- **Overlapping text scenarios:** Scene text with multiple overlapping instances
- **Research applications:** State-of-the-art method for benchmarking
- **Quality over speed:** When accuracy matters more than real-time performance

## Evolution Summary

| Version | Year | Key Innovation | F1 (ICDAR 2015) |
|---------|------|----------------|-----------------|
| v1 | 2018 | Character-level segmentation | 85.8% |
| v2 | 2019 | Spatial + character attention | 90.1% |
| v3 | 2020 | Segmentation Proposal Network (SPN) | 90.0% |

Each version progressively improved robustness to irregular shapes and rotation.

## See Also

- [End-to-End Scene Text Overview](overview.md) — Text spotting approaches
- [FOTS](fots.md) — RoI-based end-to-end text spotter
- [TextDragon](textdragon.md) — RoISlide for curved text
- [CRAFT](../detection/craft.md) — Character-level detection
- [Mask R-CNN](https://arxiv.org/abs/1703.06870) — Instance segmentation foundation

## Sources

- [Mask TextSpotter v3 Paper (ECCV 2020)](https://www.ecva.net/papers/eccv_2020/papers_ECCV/papers/123560681.pdf)
- [Mask TextSpotter v3 GitHub](https://github.com/MhLiao/MaskTextSpotterV3)
- [SpringerLink - Mask TextSpotter v3](https://link.springer.com/chapter/10.1007/978-3-030-58621-8_41)
