# TrOCR

> Microsoft's pre-trained Transformer-based OCR model using a ViT encoder and GPT-2 decoder.

| | |
|---|---|
| **Developer** | Microsoft Research |
| **Paper** | "TrOCR: Transformer-based Optical Character Recognition with Pre-trained Models" (2022) |
| **HuggingFace** | [microsoft/trocr-*](https://huggingface.co/microsoft/trocr-base-printed) |
| **License** | MIT |
| **Framework** | PyTorch (Hugging Face Transformers) |
| **Published** | AAAI 2023 |

---

## Overview

TrOCR is the first end-to-end text recognition model built entirely on pre-trained transformers — a pre-trained image transformer (BEiT/DeiT) as the encoder and a pre-trained language model (GPT-2/RoBERTa-based) as the decoder. By leveraging large-scale pre-training for both visual understanding and language modeling, TrOCR achieved state-of-the-art results on printed and handwritten text recognition without any CNN or RNN components.

The key insight is that pre-trained vision and language models already encode useful knowledge for OCR: visual models understand character shapes, and language models understand character sequences.

---

## Architecture

```
Input: Text line image (384 × 384)
      ↓
┌──────────────────────────────┐
│  Image Encoder (ViT/BEiT)    │
│  ┌────────────────────────┐  │
│  │ Patch Embedding        │  │
│  │ 16×16 patches → tokens │  │
│  ├────────────────────────┤  │
│  │ Transformer Encoder    │  │
│  │ • Self-attention       │  │
│  │ • Feed-forward         │  │
│  │ × 12/24 layers         │  │
│  └────────────────────────┘  │
└──────────────────────────────┘
      ↓
Visual Feature Tokens (577 tokens)
      ↓
┌──────────────────────────────┐
│  Text Decoder (GPT-2 init)    │
│  ┌────────────────────────┐  │
│  │ Token Embedding        │  │
│  │ (character vocab)      │  │
│  ├────────────────────────┤  │
│  │ Decoder Layers         │  │
│  │ • Masked self-attn     │  │
│  │ • Cross-attention      │  │
│  │   (to encoder output)  │  │
│  │ • Feed-forward         │  │
│  │ × 6/12 layers          │  │
│  └────────────────────────┘  │
└──────────────────────────────┘
      ↓
Character Sequence (autoregressive)
```

### Model Sizes

| Variant | Encoder | Decoder | Params | Use Case |
|---------|---------|---------|--------|----------|
| **TrOCR-Small** | DeiT-Small | 6-layer | 62M | Fast inference |
| **TrOCR-Base** | BEiT-Base | 6-layer | 334M | Balanced |
| **TrOCR-Large** | BEiT-Large | 12-layer | 558M | Best accuracy |

---

## Pre-training Strategy

### Three-Stage Training

```
Stage 1: Component Pre-training
├── Encoder: BEiT pre-trained on ImageNet-21K
│   (learns visual representations)
└── Decoder: Initialized from RoBERTa/GPT-2
    (learns language modeling)

Stage 2: OCR Pre-training
├── Data: Large synthetic text images
│   • 684M printed text images
│   • Wikipedia text rendered
└── Task: Image → text (end-to-end)

Stage 3: Fine-tuning
├── Data: Task-specific labeled data
│   • IAM Handwriting
│   • SROIE receipts
│   • ICDAR scene text
└── Task: Domain-specific OCR
```

### Pre-training Data

| Stage | Dataset | Size |
|-------|---------|------|
| Encoder | ImageNet-21K | 14M images |
| Decoder | English Wikipedia + BookCorpus | 16GB text |
| OCR Pre-train | Synthetic printed/handwritten | 684M images |
| Fine-tune | Task-specific | Variable |

---

## Installation

```bash
# Via Hugging Face Transformers
pip install transformers

# With PyTorch
pip install torch transformers Pillow
```

---

## Quick Start

### Printed Text Recognition

```python
from transformers import TrOCRProcessor, VisionEncoderDecoderModel
from PIL import Image

# Load pre-trained model (printed text)
processor = TrOCRProcessor.from_pretrained('microsoft/trocr-base-printed')
model = VisionEncoderDecoderModel.from_pretrained('microsoft/trocr-base-printed')

# Load image
image = Image.open('text_line.png').convert('RGB')

# Process
pixel_values = processor(images=image, return_tensors='pt').pixel_values
generated_ids = model.generate(pixel_values)

# Decode
text = processor.batch_decode(generated_ids, skip_special_tokens=True)[0]
print(text)
```

### Handwritten Text Recognition

```python
# Load handwriting model
processor = TrOCRProcessor.from_pretrained('microsoft/trocr-base-handwritten')
model = VisionEncoderDecoderModel.from_pretrained('microsoft/trocr-base-handwritten')

image = Image.open('handwritten_line.png').convert('RGB')
pixel_values = processor(images=image, return_tensors='pt').pixel_values
generated_ids = model.generate(pixel_values)

text = processor.batch_decode(generated_ids, skip_special_tokens=True)[0]
```

### Batch Processing

```python
images = [Image.open(f) for f in image_paths]

pixel_values = processor(images=images, return_tensors='pt').pixel_values
generated_ids = model.generate(pixel_values)
texts = processor.batch_decode(generated_ids, skip_special_tokens=True)
```

---

## Available Models

### Hugging Face Hub

| Model | Task | Params | Notes |
|-------|------|--------|-------|
| `trocr-small-printed` | Printed | 62M | Fast, good |
| `trocr-base-printed` | Printed | 334M | Balanced |
| `trocr-large-printed` | Printed | 558M | Best accuracy |
| `trocr-small-handwritten` | Handwritten | 62M | Fast |
| `trocr-base-handwritten` | Handwritten | 334M | Good |
| `trocr-large-handwritten` | Handwritten | 558M | Best |
| `trocr-small-stage1` | Pre-trained | 62M | For fine-tuning |
| `trocr-base-stage1` | Pre-trained | 334M | For fine-tuning |

---

## Fine-tuning

### Custom Dataset

```python
from transformers import (
    TrOCRProcessor,
    VisionEncoderDecoderModel,
    Seq2SeqTrainer,
    Seq2SeqTrainingArguments,
)
from torch.utils.data import Dataset

class OCRDataset(Dataset):
    def __init__(self, image_paths, labels, processor):
        self.image_paths = image_paths
        self.labels = labels
        self.processor = processor

    def __len__(self):
        return len(self.image_paths)

    def __getitem__(self, idx):
        image = Image.open(self.image_paths[idx]).convert('RGB')
        pixel_values = self.processor(
            images=image, return_tensors='pt'
        ).pixel_values.squeeze()

        labels = self.processor.tokenizer(
            self.labels[idx], return_tensors='pt'
        ).input_ids.squeeze()

        return {'pixel_values': pixel_values, 'labels': labels}

# Fine-tune
model = VisionEncoderDecoderModel.from_pretrained('microsoft/trocr-base-stage1')
processor = TrOCRProcessor.from_pretrained('microsoft/trocr-base-stage1')

training_args = Seq2SeqTrainingArguments(
    output_dir='./results',
    per_device_train_batch_size=8,
    num_train_epochs=10,
    learning_rate=5e-5,
    predict_with_generate=True,
)

trainer = Seq2SeqTrainer(
    model=model,
    args=training_args,
    train_dataset=train_dataset,
    eval_dataset=eval_dataset,
)

trainer.train()
```

---

## Performance

### Printed Text Recognition

| Model | SROIE | IAM (printed) |
|-------|-------|---------------|
| CRNN | 88.2% | 82.3% |
| TrOCR-Small | 94.1% | 93.5% |
| TrOCR-Base | 96.2% | 95.8% |
| TrOCR-Large | **96.8%** | **96.4%** |

### Handwritten Text Recognition (IAM)

| Model | CER | WER |
|-------|-----|-----|
| CRNN | 8.2% | 22.1% |
| TrOCR-Small | 4.2% | 14.1% |
| TrOCR-Base | 3.4% | 11.8% |
| TrOCR-Large | **2.9%** | **10.1%** |

### Scene Text Recognition

| Model | IIIT5K | SVT | IC13 | IC15 |
|-------|--------|-----|------|------|
| TrOCR-Base | 95.2% | 93.4% | 96.7% | 84.1% |
| TrOCR-Large | 96.1% | 94.8% | 97.3% | 86.0% |

---

## Strengths

1. **Pre-trained** — Leverages large-scale vision and language pre-training
2. **State-of-the-art** — Top results on printed and handwritten benchmarks
3. **Hugging Face** — Easy to use via Transformers library
4. **Fine-tunable** — Stage-1 models available for custom tasks
5. **No CNN/RNN** — Pure transformer architecture
6. **Handwriting** — Excellent handwritten text performance

---

## Weaknesses

1. **Model size** — 334M+ parameters for base model
2. **Speed** — Autoregressive decoding is slow
3. **Line-level** — Requires pre-segmented text lines
4. **No detection** — Recognition only, no text detection
5. **GPU required** — Too large for CPU inference
6. **English-centric** — Pre-trained primarily on English

---

## Best For

- **Handwritten text** — Top accuracy on handwriting benchmarks
- **Fine-tuning** — Starting point for domain-specific OCR
- **Research** — State-of-the-art baseline
- **Document digitization** — High accuracy on printed text
- **Hugging Face users** — Seamless integration
- **Transfer learning** — Pre-trained models for new domains

---

## See Also

- [Transformer-Based Overview](overview.md) — Architecture concepts
- [SVTR](svtr.md) — Faster single-stage alternative
- [MGP-STR](mgp-str.md) — Multi-granularity alternative
- [HTR-Flor](../handwriting/htr-flor.md) — Handwriting-specific model
