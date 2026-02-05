# PSENet

> Separating close text instances through progressive scale expansion — growing kernels from small to large.

## Metadata

| Field | Value |
|-------|-------|
| Developer | Wang et al. (Nanjing University of Science and Technology) |
| Paper | "Shape Robust Text Detection with Progressive Scale Expansion Network" (CVPR 2019) |
| GitHub | whai362/PSENet (PyTorch) |
| License | Apache 2.0 |
| Framework | PyTorch |

## Overview

PSENet addresses a key problem in segmentation-based text detection: when two text instances are very close together, their segmentation masks tend to merge. PSENet solves this by predicting multiple segmentation maps at different scales (from small "kernels" to full-size text regions). It starts from the smallest kernel (which separates close instances because shrunk masks don't overlap) and progressively expands to recover full text boundaries. This elegant approach handles both close text and arbitrary-shaped text.

## Architecture

```
Input Image
    |
    v
ResNet Backbone
    |
    v
FPN (multi-scale features)
    |
    v
Concatenate multi-scale features
    |
    v
Conv layers
    |
    v
n scale maps: S1, S2, ..., Sn
              |
              | S1 = smallest kernel
              | Sn = full text region
              |
              v
Progressive Scale Expansion Algorithm
    |
    v
Final text instance polygons
```

## Progressive Scale Expansion Algorithm

```
Step 1: Start from smallest kernel S1
        |
        v
    Connected Components
        |
        v
    Each CC is a text instance seed


Step 2: Expand each seed using S2 map
        |
        v
    Grow boundary pixels that belong to S2


Step 3: Continue expanding through S3, S4, ..., Sn


Step 4: Final expanded regions = detected text instances
```

**Key rule**: A boundary pixel can only be absorbed by the nearest kernel (BFS expansion), preventing merging.

## Why It Works for Close Text

```
Two close words: "HELLO" "WORLD"

Full-size masks overlap:  [HHHHHEEEELLLL][[WWWOOORRRLLLDD]

Smallest kernels don't:   [HEL] .... [WOR]

Progressive expansion:    [HELLO] [WORLD]  <- separated!
```

## Training

Multi-scale dice loss across all n kernel maps. SynthText pre-training followed by fine-tuning. Typical n=6 scales.

## Performance

**ICDAR 2015** (ResNet-50):
- Precision: 86.9%
- Recall: 84.5%
- F1: 85.7%

**CTW-1500**:
- Precision: 80.6%
- Recall: 78.2%
- F1: 79.4%

**Total-Text**:
- Precision: 84.0%
- Recall: 78.0%
- F1: 80.9%

**ICDAR 2017 MLT**:
- F1: 72.4%

## Comparison with Similar Methods

| Method | Close Text | Curved Text | Speed |
|--------|-----------|-------------|-------|
| PixelLink | Poor | Poor | Fast |
| PSENet | Good | Good | Medium |
| DBNet | Medium | Good | Fast |
| PAN | Good | Good | Fast |

## Code Example

Using mmocr:

```python
from mmocr.apis import TextDetInferencer
inferencer = TextDetInferencer(model='psenet_resnet50_fpnf_600e_icdar2015')
result = inferencer('image.jpg', save_vis=True)
```

## Strengths

- Elegant solution for close text instances
- Handles arbitrary-shaped text
- Progressive expansion is intuitive
- FPN gives multi-scale detection
- Good balance of accuracy and flexibility

## Weaknesses

- Slower than regression methods (multiple maps + expansion)
- Expansion algorithm adds latency
- ResNet backbone is heavy
- Accuracy below DBNet on standard benchmarks
- Complex post-processing

## Best For

- Dense text scenes (menus, signs with closely packed text)
- Curved text
- Research on instance separation
- Scenarios where text instances are very close

## PAN (Pixel Aggregation Network)

PAN is a follow-up by the same team that speeds up PSENet with a lightweight backbone and learnable post-processing.

## See Also

- [overview.md](overview.md)
- [DBNet](dbnet.md)
- [CRAFT](craft.md)
- [TextBoxes](textboxes.md)
