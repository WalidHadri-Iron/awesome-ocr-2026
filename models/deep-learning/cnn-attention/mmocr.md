# MMOCR

> OpenMMLab's comprehensive OCR toolbox for text detection, recognition, and key information extraction.

| | |
|---|---|
| **Developer** | OpenMMLab (Chinese University of Hong Kong) |
| **GitHub** | [open-mmlab/mmocr](https://github.com/open-mmlab/mmocr) |
| **License** | Apache 2.0 |
| **Framework** | PyTorch (via MMEngine) |
| **First Release** | 2021 |
| **Current Version** | 1.x |

---

## Overview

MMOCR is part of the OpenMMLab ecosystem, a collection of research-focused computer vision toolboxes. It provides a modular, configurable framework for text detection, text recognition, and key information extraction. MMOCR is designed primarily for researchers who need to reproduce, compare, and extend OCR methods with clean abstractions and standardized training/evaluation.

MMOCR implements dozens of published methods under a unified framework, making it straightforward to benchmark different approaches on the same data.

---

## Architecture

### Modular Design

```
MMOCR
├── Text Detection
│   ├── DBNet / DBNet++
│   ├── PANet
│   ├── PSENet
│   ├── TextSnake
│   ├── DRRG
│   ├── FCENet
│   └── EAST
│
├── Text Recognition
│   ├── CRNN (CTC)
│   ├── SAR (Attention)
│   ├── NRTR (Transformer)
│   ├── RobustScanner
│   ├── ASTER
│   ├── ABINet
│   ├── MASTER
│   ├── SATRN
│   ├── SVTR
│   └── PARSeq
│
├── Text Spotting (End-to-End)
│   └── ABCNet v2
│
└── Key Information Extraction
    └── SDMGR
```

### Config-Driven Architecture

MMOCR uses config files to define complete experiments:

```python
# Example config (simplified)
model = dict(
    type='DBNet',
    backbone=dict(type='ResNet', depth=50),
    neck=dict(type='FPN'),
    det_head=dict(type='DBHead'),
)

train_dataloader = dict(
    batch_size=16,
    dataset=dict(type='IcdarDataset', ...),
)

optimizer = dict(type='SGD', lr=0.007)
```

---

## Supported Methods

### Text Detection

| Method | Year | Type | Key Feature |
|--------|------|------|-------------|
| **DBNet** | 2020 | Segmentation | Differentiable binarization |
| **DBNet++** | 2022 | Segmentation | Adaptive scale fusion |
| **PANet** | 2019 | Segmentation | Pixel aggregation |
| **PSENet** | 2019 | Segmentation | Progressive scale expansion |
| **TextSnake** | 2018 | Segmentation | Arbitrary-shaped text |
| **FCENet** | 2021 | Contour | Fourier contour embedding |
| **DRRG** | 2020 | Graph | Deep relational reasoning |

### Text Recognition

| Method | Year | Type | Key Feature |
|--------|------|------|-------------|
| **CRNN** | 2015 | CTC | CNN + LSTM baseline |
| **SAR** | 2019 | Attention | 2D attention |
| **NRTR** | 2019 | Transformer | Pure transformer decoder |
| **ASTER** | 2018 | Attention + STN | Rectification |
| **ABINet** | 2021 | Attention | Autonomous bidirectional |
| **MASTER** | 2021 | Multi-head Attn | Multi-aspect GCN |
| **SATRN** | 2020 | Transformer | Self-attention |
| **SVTR** | 2022 | Transformer | Scene visual transformer |
| **PARSeq** | 2022 | Transformer | Permuted autoregressive |

---

## Installation

```bash
# Install MMEngine and MMCV
pip install -U openmim
mim install mmengine
mim install mmcv

# Install MMOCR
mim install mmocr

# Or from source
git clone https://github.com/open-mmlab/mmocr.git
cd mmocr
pip install -e .
```

---

## Quick Start

### Inference

```python
from mmocr.apis import MMOCRInferencer

# Initialize (downloads models automatically)
ocr = MMOCRInferencer(
    det='DBNet',
    rec='SAR',
)

# Run inference
result = ocr('image.png', show=False, save_vis=True)

# Access results
for pred in result['predictions']:
    print(pred['rec_texts'])
    print(pred['rec_scores'])
    print(pred['det_polygons'])
```

### Detection Only

```python
from mmocr.apis import TextDetInferencer

det = TextDetInferencer(model='DBNet')
result = det('image.png')
```

### Recognition Only

```python
from mmocr.apis import TextRecInferencer

rec = TextRecInferencer(model='SAR')
result = rec('cropped_word.png')
```

### Command Line

```bash
# Detection + Recognition
python tools/infer.py image.png \
    --det DBNet \
    --rec SAR \
    --show

# Training
python tools/train.py configs/textrecog/crnn/crnn_mini-vgg_5e_mj.py

# Testing
python tools/test.py configs/textrecog/crnn/crnn_mini-vgg_5e_mj.py \
    checkpoint.pth
```

---

## Training

### Using Config Files

```bash
# Train detection model
python tools/train.py configs/textdet/dbnet/dbnet_resnet50_1200e_icdar2015.py

# Train recognition model
python tools/train.py configs/textrecog/sar/sar_resnet31_5e_st_sub_mj_sub_sa_real.py

# Distributed training
bash tools/dist_train.sh configs/textrecog/sar/... 4  # 4 GPUs
```

### Custom Dataset

```python
# Custom dataset config
dataset = dict(
    type='OCRDataset',
    data_root='data/my_dataset',
    ann_file='annotations.json',
    pipeline=[...],
)
```

### Data Format

MMOCR uses a JSON-based annotation format:

```json
{
  "metainfo": {"dataset_type": "TextRecogDataset"},
  "data_list": [
    {
      "img_path": "word_001.png",
      "instances": [{"text": "hello"}]
    }
  ]
}
```

---

## Benchmark Results

### Text Detection (ICDAR 2015)

| Method | Precision | Recall | F-measure |
|--------|-----------|--------|-----------|
| DBNet (R-50) | 91.8% | 83.2% | 87.3% |
| DBNet++ (R-50) | 92.3% | 84.1% | 88.0% |
| PANet | 84.4% | 77.8% | 81.0% |
| PSENet | 86.9% | 84.5% | 85.7% |
| FCENet | 90.1% | 82.6% | 86.2% |

### Text Recognition (Standard Benchmarks)

| Method | IIIT5K | SVT | IC13 | IC15 | SVTP | CUTE |
|--------|--------|-----|------|------|------|------|
| CRNN | 80.5% | 81.5% | 89.4% | 63.9% | 66.8% | 68.4% |
| SAR | 95.0% | 89.6% | 93.7% | 79.0% | 82.2% | 88.9% |
| ABINet | 96.2% | 93.5% | 97.4% | 86.0% | 89.3% | 89.2% |
| SVTR-L | 96.3% | 91.7% | 97.2% | 86.6% | 88.4% | 95.1% |

*Word accuracy*

---

## Key Features

### Model Zoo

MMOCR maintains 50+ pre-trained model configs:

```bash
# List all available configs
ls configs/textdet/
ls configs/textrecog/
ls configs/textspotting/
ls configs/kie/
```

### Visualization

```python
from mmocr.apis import MMOCRInferencer

ocr = MMOCRInferencer(det='DBNet', rec='SAR')
result = ocr('image.png', show=True, save_vis=True, out_dir='vis/')
```

### Dataset Preparation Tools

```bash
# Convert ICDAR format to MMOCR format
python tools/dataset_converters/textrecog/icdar_converter.py \
    --input data/icdar2015 \
    --output data/icdar2015_mmocr
```

---

## Strengths

1. **Research-oriented** — Implements 30+ published OCR methods
2. **Modular** — Swap any component via config
3. **Benchmarking** — Standardized evaluation across methods
4. **Model zoo** — 50+ pre-trained models
5. **OpenMMLab ecosystem** — Interoperates with MMDet, MMSeg, etc.
6. **Distributed training** — Multi-GPU out of the box
7. **Reproducibility** — Config-driven experiments

---

## Weaknesses

1. **Learning curve** — MMEngine/MMCV dependency chain
2. **Production deployment** — Research-focused, not optimized for production
3. **Setup complexity** — Multiple packages to install
4. **Language support** — Primarily English/Chinese benchmarks
5. **Documentation** — Can be sparse for specific methods
6. **Inference speed** — Not optimized for real-time

---

## Best For

- **OCR research** — Reproduce and compare methods
- **Benchmarking** — Standardized evaluation
- **Method development** — Build on existing implementations
- **Academic papers** — Consistent experimental framework
- **Scene text** — Strong detection model coverage
- **OpenMMLab users** — Familiar framework

---

## See Also

- [CNN-Attention Overview](overview.md) — Architecture details
- [PaddleOCR](paddleocr.md) — Production-focused alternative
- [docTR](doctr.md) — Simpler document OCR
- [OpenOCR](openocr.md) — Benchmark reproduction focus
