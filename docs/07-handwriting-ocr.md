# Handwriting Recognition (HTR)

Handwritten Text Recognition (HTR) converts images of handwritten text into machine-readable digital text. Unlike printed text OCR, HTR faces extreme variability: every person writes differently, and even the same person's handwriting varies over time and context. This document covers HTR architectures, datasets, tools, and practical considerations.

---

## Why Handwriting Recognition is Hard

Handwriting recognition presents unique challenges that make it significantly harder than printed text recognition:

**High Variability**
- Individual writing styles differ dramatically in slant, size, spacing, and letter formation
- The same person's handwriting varies based on writing speed, fatigue, and context
- Historical documents exhibit archaic letterforms, abbreviations, and unfamiliar scripts

**Structural Challenges**
- Cursive writing connects letters, making segmentation difficult or impossible
- Characters overlap, touch, or blend together
- Baseline may curve or drift across the page
- Inconsistent spacing between words and letters

**Document Quality Issues**
- Historical documents suffer from fading, staining, and physical damage
- Paper degradation, ink bleed-through, and foxing obscure text
- Poor scan quality compounds recognition difficulty

**Linguistic Complexity**
- Abbreviations common in historical texts lack standard expansions
- Archaic spelling and vocabulary not present in modern language models
- Multilingual documents mix scripts and languages

---

## Evolution of HTR Approaches

HTR has progressed through distinct technological phases:

### Phase 1: Feature Engineering + HMMs (Pre-2015)

Early HTR systems used handcrafted features with Hidden Markov Models (HMMs):
- Sliding window extracts local features (pixel distributions, gradients)
- Gaussian Mixture Models (GMMs) model feature distributions
- HMMs capture sequential dependencies
- Language models improve word-level accuracy

Limitations: Required extensive feature engineering, struggled with variability.

### Phase 2: CRNN + CTC (2015-2020)

The breakthrough came with end-to-end neural networks combining CNNs and RNNs:

**CRNN Architecture (Convolutional Recurrent Neural Network)**

```
Input Image → CNN → Feature Sequence → RNN (BLSTM) → CTC → Output Text
```

Components:
1. **CNN layers**: Extract visual features from input image
2. **Reshape**: Convert 2D features to 1D sequence (width dimension becomes time)
3. **Bidirectional LSTM**: Model sequential dependencies in both directions
4. **CTC layer**: Handle alignment between input and variable-length output

**CTC (Connectionist Temporal Classification)**

CTC solves the alignment problem: given an image and its transcription, we don't know which image regions correspond to which characters. CTC:
- Allows many-to-one mapping (multiple frames can predict same character)
- Introduces blank token to separate repeated characters
- Sums probabilities over all valid alignments during training
- No character-level segmentation required

**MDLSTM (Multi-Dimensional LSTM)**

For paragraph or page-level recognition, MDLSTM extends LSTM to 2D:
- Processes input in four directions (top-left, top-right, bottom-left, bottom-right)
- Captures context from entire 2D neighborhood
- Higher computational cost but better for complex layouts
- Used in early Transkribus models

### Phase 3: Transformers (2020-Present)

Transformer architectures now dominate HTR:

**TrOCR (Microsoft, 2021)**

State-of-the-art transformer-based HTR:
- **Encoder**: Vision Transformer (ViT) or BEiT for image understanding
- **Decoder**: RoBERTa or UniLM for text generation
- Pre-trained on large synthetic datasets, fine-tuned on real handwriting
- Autoregressive decoding (generates one token at a time)

Architecture details:
- Image split into 16×16 patches
- Patches linearly embedded with position encodings
- Encoder processes patch sequence with self-attention
- Decoder generates text tokens autoregressively

Available models (Hugging Face):
- `microsoft/trocr-small-handwritten`: Smallest, fastest
- `microsoft/trocr-base-handwritten`: Balanced performance
- `microsoft/trocr-large-handwritten`: Highest accuracy

**Attention-Based Models**

Modern HTR increasingly uses attention mechanisms:
- Cross-attention between visual features and text decoder
- Learns to focus on relevant image regions for each character
- Enables recognition of text at paragraph or page level
- Examples: DAN (Document Attention Network), SPAN, VAN

---

## HTR Model Architectures Comparison

| Architecture | Components | Strengths | Limitations |
|-------------|------------|-----------|-------------|
| CNN-BLSTM-CTC | CNN + BiLSTM + CTC | Simple, well-understood, fast training | Limited context window |
| MDLSTM-CTC | 2D LSTM + CTC | Full 2D context, good for complex layouts | Slow, computationally expensive |
| Attention Seq2Seq | Encoder + Attention + Decoder | Learns alignment, flexible output | Slower inference, exposure bias |
| TrOCR | ViT + Transformer Decoder | State-of-the-art accuracy, pre-training | Large model size, GPU required |
| Gated-CRNN | Gated Conv + BLSTM + CTC | Fewer parameters, fast | Slightly lower accuracy |

---

## Major HTR Datasets

### IAM Handwriting Database

The most widely used English HTR benchmark:
- **Content**: Handwritten text from LOB corpus
- **Size**: 1,539 pages, 13,353 text lines, 115,320 words
- **Writers**: 657 different writers
- **Language**: English
- **Format**: Word, line, and sentence level annotations
- **Access**: Free for non-commercial research (registration required)

Standard evaluation protocol:
- Training: 6,161 lines from 283 writers
- Validation: 920 lines
- Test: 2,781 lines from 161 writers

**Best reported results (line level)**:
- CER ~3.4%, WER ~9.4% with modern transformer models

### RIMES

French handwritten letters dataset:
- **Content**: Fictitious correspondence (mail format)
- **Size**: 12,000+ pages from 1,300+ writers
- **Language**: French
- **Use**: ICDAR competitions 2009, 2011

**Best reported results**:
- CER ~2.3%, WER ~9.6% (with language model)

### CVL Database

Writer identification and HTR dataset:
- **Content**: Literary texts (German and English)
- **Size**: 1,600 pages from 310 writers
- **Languages**: German, English
- **Format**: Full pages with ruled lines

### Historical Datasets

| Dataset | Period | Language | Content |
|---------|--------|----------|---------|
| George Washington | 18th century | English | Letters of George Washington |
| Bentham | 18th-19th century | English | Jeremy Bentham's manuscripts |
| Esposalles | Medieval | Old Catalan | Marriage register |
| ICFHR 2016 READ | Various | German, English | Historical manuscripts |

### Non-Latin Script Datasets

| Dataset | Script | Language | Notes |
|---------|--------|----------|-------|
| IFN/ENIT | Arabic | Arabic | Tunisian town names |
| KHATT | Arabic | Arabic | Modern Arabic text |
| Kuzushiji | Japanese | Japanese | Pre-modern cursive |
| CASIA-HWDB | Chinese | Chinese | Isolated characters and text |

---

## Evaluation Metrics

### Character Error Rate (CER)

The standard HTR metric:

```
CER = (S + D + I) / N × 100%
```

Where:
- S = Substitutions (wrong character)
- D = Deletions (missing character)
- I = Insertions (extra character)
- N = Total characters in ground truth

Based on Levenshtein (edit) distance at character level.

### Word Error Rate (WER)

Same formula applied at word level:

```
WER = (S + D + I) / N × 100%
```

Where operations and N are counted by words, not characters.

**Relationship**: WER is typically 2-4× higher than CER since a single character error produces a word error.

### Normalized Edit Distance

Edit distance divided by ground truth length, bounded to [0, 1]:

```
NED = min(1, edit_distance / length)
```

---

## HTR Tools and Platforms

### Transkribus

The leading platform for historical document HTR:
- **Developer**: READ-COOP SCE (European cooperative)
- **Interface**: Web-based, desktop client
- **Models**: 200+ public models for various scripts/periods
- **Engine**: PyLaia (CNN-LSTM), Titan (Transformer "supermodel")
- **Pricing**: Credit-based (free tier: 100 credits/month)

Capabilities:
- Layout analysis and text line detection
- HTR model training and fine-tuning
- Keyword spotting and search
- Export to various formats (PAGE XML, ALTO, TEI)

**Titan Supermodel**: Transkribus's transformer-based model trained on massive multilingual corpus. Best out-of-the-box performance for Latin scripts.

### PyLaia

Open-source HTR engine:
- **Architecture**: CNN + BLSTM + CTC
- **Framework**: PyTorch
- **Usage**: Command-line, integrated in Transkribus
- **Training**: Requires PAGE XML ground truth

```bash
# Training example
pylaia-htr-train-ctc \
  --img_dirs train_images/ \
  --txt_table train_labels.txt \
  --output_path model/
```

GitHub: https://github.com/jpuigcerver/PyLaia

### Kraken

Versatile OCR/HTR engine for humanities:
- **Developer**: Benjamin Kiessling
- **Focus**: Historical and non-Latin scripts
- **Training**: Fully trainable segmentation and recognition
- **Integration**: eScriptorium platform

Key features:
- Trainable on custom scripts and layouts
- ALTO and PAGE XML output
- Right-to-left and bidirectional text support
- Active community with shared models

GitHub: https://github.com/mittagessen/kraken

### eScriptorium

Open-source transcription platform using Kraken:
- **Interface**: Web-based collaborative workspace
- **Features**: Manual transcription, automatic HTR, model training
- **Output**: ALTO, PAGE XML
- **Deployment**: Self-hosted (Docker)

GitHub: https://gitlab.com/scripta/escriptorium

### TrOCR (Hugging Face)

Microsoft's transformer HTR models:

```python
from transformers import TrOCRProcessor, VisionEncoderDecoderModel
from PIL import Image

# Load model
processor = TrOCRProcessor.from_pretrained(
    'microsoft/trocr-base-handwritten'
)
model = VisionEncoderDecoderModel.from_pretrained(
    'microsoft/trocr-base-handwritten'
)

# Recognize text
image = Image.open('handwritten_line.png').convert('RGB')
pixel_values = processor(images=image, return_tensors='pt').pixel_values
generated_ids = model.generate(pixel_values)
text = processor.batch_decode(generated_ids, skip_special_tokens=True)[0]
print(text)
```

### Commercial Solutions

| Service | Provider | Handwriting Support |
|---------|----------|---------------------|
| Azure AI Document Intelligence | Microsoft | Form fields, general handwriting |
| Google Cloud Vision | Google | Handwriting detection (limited) |
| Amazon Textract | AWS | Handwriting in forms |
| ABBYY FineReader | ABBYY | Limited handwriting, printed focus |

Note: Commercial OCR services are generally optimized for printed text. Handwriting capabilities vary and often require fine-tuning for good results.

---

## HTR for Historical Documents

Historical document HTR presents unique challenges and considerations:

### Script Variations

Historical scripts differ significantly from modern handwriting:

| Period | Script Type | Challenges |
|--------|-------------|------------|
| Medieval | Gothic, Caroline | Unfamiliar letterforms, heavy abbreviation |
| Early Modern | Secretary hand, Italic | Varying formality, mixed scripts |
| 18th-19th Century | Copperplate, Spencerian | Elaborate flourishes, fine strokes |
| 20th Century | Palmer method, cursive | Individual variation, speed writing |

### Abbreviations and Contractions

Historical texts heavily use abbreviations:
- Suspension (omitting end): "etc" for "etcetera"
- Contraction (omitting middle): "Dn̄s" for "Dominus"
- Special signs: tironian et (⁊), thorn (þ)
- Superscript letters: "wch" for "which"

Handling approaches:
1. **Diplomatic transcription**: Preserve abbreviations exactly
2. **Expanded transcription**: Expand all abbreviations
3. **Hybrid**: Mark abbreviations, provide expansions

### Training Data Requirements

Historical HTR models need substantial training data:
- **Minimum viable**: 50-100 pages for basic model
- **Good performance**: 200-500 pages
- **Excellent results**: 1,000+ pages

Data augmentation helps when data is limited:
- Elastic distortion (simulates writing variation)
- Brightness/contrast adjustment (simulates aging)
- Rotation/shear (simulates scanning artifacts)
- Synthetic data generation (style transfer)

### Workflow for Historical Projects

1. **Document Assessment**: Evaluate script type, condition, consistency
2. **Sample Selection**: Choose representative pages for ground truth
3. **Ground Truth Creation**: Manual transcription (typically 5-10x real-time)
4. **Model Selection**: Choose base model close to target script
5. **Fine-tuning**: Train on project-specific ground truth
6. **Iteration**: Review errors, add corrections to training set
7. **Production**: Apply to remaining documents with human review

---

## Modern Approaches: VLMs and LLMs for HTR

Vision-Language Models are increasingly applied to handwriting recognition:

### Direct Recognition with VLMs

Models like GPT-4V, Claude, and Gemini can read handwriting:

```
Prompt: "Please transcribe the handwritten text in this image exactly 
as written, preserving spelling and punctuation."
```

Advantages:
- Zero-shot capability (no training required)
- Handles context and semantic understanding
- Can interpret abbreviated or damaged text

Limitations:
- May "correct" spelling errors or expand abbreviations unwanted
- Inconsistent with diplomatic transcription requirements
- Cost per page higher than specialized HTR
- Not suitable for bulk processing

### Post-OCR Correction with LLMs

LLMs can improve HTR output:

```python
prompt = f"""
The following is HTR output from a historical document.
Please correct obvious recognition errors while preserving 
the original spelling and punctuation:

HTR Output: {raw_htr_output}
"""
```

2024-2025 research shows:
- Closed LLMs (GPT-4, Gemini) consistently reduce CER/WER
- Open models (Llama, Mistral) work but require more compute
- Best results combine specialized HTR with LLM post-processing

### Hybrid Approaches

Emerging best practice combines multiple approaches:

```
Document → Layout Analysis → Line Segmentation → HTR Model → 
LLM Correction → Human Review → Final Output
```

---

## Practical Considerations

### Choosing an HTR Approach

**Use Transkribus if:**
- Working with historical European documents
- Need collaborative features and project management
- Prefer web-based interface
- Budget allows credit-based pricing

**Use TrOCR/PyLaia if:**
- Need open-source, self-hosted solution
- Have GPU resources for training/inference
- Processing modern handwriting
- Integrating into automated pipeline

**Use VLMs if:**
- Small volume (dozens to hundreds of pages)
- Need interpretation beyond transcription
- Working with unusual scripts without training data
- Cost per page acceptable

### Performance Expectations

Realistic accuracy expectations by document type:

| Document Type | Expected CER | Expected WER |
|--------------|--------------|--------------|
| Modern neat handwriting | 2-5% | 8-15% |
| Modern cursive | 5-10% | 15-25% |
| 19th century documents | 5-15% | 15-35% |
| 18th century documents | 10-20% | 25-45% |
| Medieval manuscripts | 15-30%+ | 35-60%+ |

Note: Results highly depend on:
- Document quality and consistency
- Amount and quality of training data
- Script complexity
- Presence of abbreviations

### Common Failure Modes

**Character confusions:**
- Similar shapes: u/n, c/e, rn/m, cl/d
- Case confusion: uppercase/lowercase in certain scripts
- Numerals vs letters: 0/O, 1/l/I

**Segmentation errors:**
- Words merged or split incorrectly
- Ascenders/descenders from adjacent lines mixed
- Marginal notes included in main text

**Layout issues:**
- Reading order incorrect in multi-column layouts
- Headers/footers mixed with body text
- Captions associated with wrong elements

---

## State of the Art (2024-2025)

### Best Models by Category

**General Handwriting (English)**
- TrOCR-large-handwritten: ~3.4% CER on IAM
- Fine-tuned transformers with data augmentation

**Historical Documents (Latin Script)**
- Transkribus Titan: Best zero-shot for various periods
- CATMuS models (Kraken): Medieval Latin manuscripts
- Fine-tuned TrOCR for specific collections

**Non-Latin Scripts**
- Script-specific models required
- HATFormer: Historical Arabic (8.6% CER)
- Dedicated models for Hebrew, Chinese, Japanese, etc.

### Key Research Directions

1. **Few-shot and zero-shot learning**: Reduce training data requirements
2. **Writer adaptation**: Personalize models with few samples
3. **Multimodal understanding**: Combine visual and linguistic context
4. **Document-level recognition**: End-to-end page transcription
5. **Synthetic data generation**: Style transfer and augmentation

### 2025 Survey Insights

From the 2025 HTR Survey (Garrido-Munoz et al.):
- Field has evolved from word-level to document-level recognition
- Transformer architectures dominate current research
- Pre-training on synthetic data critical for performance
- Gap between benchmark results and real-world deployment remains significant

---

## Code Example: Complete HTR Pipeline

```python
"""
Complete HTR pipeline using TrOCR with pre/post processing
"""
from transformers import TrOCRProcessor, VisionEncoderDecoderModel
from PIL import Image
import cv2
import numpy as np

class HTRPipeline:
    def __init__(self, model_name='microsoft/trocr-base-handwritten'):
        self.processor = TrOCRProcessor.from_pretrained(model_name)
        self.model = VisionEncoderDecoderModel.from_pretrained(model_name)
    
    def preprocess_image(self, image_path):
        """Preprocess image for HTR"""
        img = cv2.imread(image_path, cv2.IMREAD_GRAYSCALE)
        
        # Binarization (Otsu's method)
        _, binary = cv2.threshold(
            img, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU
        )
        
        # Deskew (simple approach)
        coords = np.column_stack(np.where(binary < 128))
        if len(coords) > 100:
            angle = cv2.minAreaRect(coords)[-1]
            if angle < -45:
                angle = 90 + angle
            if abs(angle) > 0.5:
                (h, w) = binary.shape
                center = (w // 2, h // 2)
                M = cv2.getRotationMatrix2D(center, angle, 1.0)
                binary = cv2.warpAffine(binary, M, (w, h),
                    flags=cv2.INTER_CUBIC,
                    borderMode=cv2.BORDER_REPLICATE)
        
        # Convert to RGB PIL Image
        rgb = cv2.cvtColor(binary, cv2.COLOR_GRAY2RGB)
        return Image.fromarray(rgb)
    
    def recognize_line(self, image):
        """Recognize single line of handwritten text"""
        pixel_values = self.processor(
            images=image, return_tensors='pt'
        ).pixel_values
        
        generated_ids = self.model.generate(pixel_values)
        text = self.processor.batch_decode(
            generated_ids, skip_special_tokens=True
        )[0]
        
        return text
    
    def process_document(self, image_path, line_images):
        """
        Process full document given line segmentation
        
        Args:
            image_path: Path to document image
            line_images: List of cropped line images (PIL Images)
        
        Returns:
            List of recognized text lines
        """
        results = []
        for line_img in line_images:
            text = self.recognize_line(line_img)
            results.append(text)
        return results

# Usage
pipeline = HTRPipeline()

# Single line recognition
line_image = pipeline.preprocess_image('handwritten_line.png')
text = pipeline.recognize_line(line_image)
print(f"Recognized: {text}")
```

---

## Decision Guide: Choosing HTR Tools

```
START: What type of documents?
│
├─► Modern handwriting (20th-21st century)
│   │
│   ├─► Volume < 100 pages → Use VLM (GPT-4V, Claude)
│   │
│   └─► Volume > 100 pages
│       │
│       ├─► Forms/structured → Azure AI Document Intelligence
│       │
│       └─► Free-form text → TrOCR + custom pipeline
│
├─► Historical documents (pre-1900)
│   │
│   ├─► European languages
│   │   │
│   │   ├─► Have transcribed samples → Transkribus (train model)
│   │   │
│   │   └─► No samples yet → Transkribus Titan (zero-shot) → evaluate
│   │
│   └─► Non-European scripts
│       │
│       ├─► Arabic → HATFormer or script-specific model
│       │
│       └─► Other → Check Kraken/Transkribus community models
│
└─► Mixed or unusual content
    │
    └─► Start with VLM for assessment → determine specialized approach
```

---

## References

### Papers

- **TrOCR** (Li et al., 2021): "TrOCR: Transformer-based Optical Character Recognition with Pre-trained Models"
- **HTR Survey 2025** (Garrido-Munoz et al., 2025): "Handwritten Text Recognition: A Survey" - arXiv:2502.08417
- **CTC** (Graves et al., 2006): "Connectionist Temporal Classification"
- **MDLSTM** (Graves & Schmidhuber, 2008): "Offline Handwriting Recognition with Multidimensional Recurrent Neural Networks"

### Datasets

- **IAM**: https://fki.tic.heia-fr.ch/databases/iam-handwriting-database
- **RIMES**: https://www.a2ialab.com/doku.php?id=rimes_database:start
- **CVL**: https://cvl.tuwien.ac.at/research/cvl-databases/an-off-line-database-for-writer-retrieval-writer-identification-and-word-spotting/

### Tools

- **Transkribus**: https://www.transkribus.org/
- **Kraken**: https://github.com/mittagessen/kraken
- **eScriptorium**: https://gitlab.com/scripta/escriptorium
- **PyLaia**: https://github.com/jpuigcerver/PyLaia
- **TrOCR (Hugging Face)**: https://huggingface.co/docs/transformers/model_doc/trocr

### Community Resources

- **HTR-United**: Shared ground truth for HTR training - https://htr-united.github.io/
- **Transkribus Models**: https://www.transkribus.org/models
- **Papers with Code (HTR)**: https://paperswithcode.com/task/handwriting-recognition