# Layout, Structure, and Key Information Extraction

> Understanding document layout analysis (DLA), table structure recognition (TSR), and key information extraction (KIE) — the critical pipeline stages that transform raw OCR text into structured, usable data.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Why Layout Analysis Matters for OCR](#2-why-layout-analysis-matters-for-ocr)
3. [Document Layout Analysis (DLA)](#3-document-layout-analysis-dla)
4. [Layout Analysis Models](#4-layout-analysis-models)
5. [Layout Analysis Datasets](#5-layout-analysis-datasets)
6. [Reading Order Detection](#6-reading-order-detection)
7. [Table Structure Recognition (TSR)](#7-table-structure-recognition-tsr)
8. [Key Information Extraction (KIE)](#8-key-information-extraction-kie)
9. [Entity Linking and Relation Extraction](#9-entity-linking-and-relation-extraction)
10. [Graph Neural Networks for Document Understanding](#10-graph-neural-networks-for-document-understanding)
11. [Output Formats and Standards](#11-output-formats-and-standards)
12. [Tools and Implementations](#12-tools-and-implementations)
13. [VLMs and Implicit Layout Understanding](#13-vlms-and-implicit-layout-understanding)
14. [Benchmarks and Evaluation Metrics](#14-benchmarks-and-evaluation-metrics)
15. [Decision Guide](#15-decision-guide)

---

## 1. Overview

OCR answers: **"What text is in this image?"**

But real applications ask: **"What does this text *mean* and how is it *organized*?"**

The gap between raw text extraction and usable structured data is bridged by three interconnected capabilities:

| Component | Question It Answers | Example Output |
|-----------|---------------------|----------------|
| **Layout Analysis** | Where are the regions? | "This page has 2 columns, a header, a table, and a footer" |
| **Structure Recognition** | How are regions related? | "This heading belongs to that paragraph; these cells form a table" |
| **Key Information Extraction** | What are the important fields? | `{"vendor": "Acme Corp", "total": "$1,234.56", "date": "2024-03-15"}` |

These stages form a pipeline that progressively adds structure to unstructured document images.

### The Transformation Pipeline

```
Document Image
     │
     ▼
┌─────────────────────────────────────────────────────────┐
│  Layout Analysis (DLA)                                  │
│  • Detect regions: text blocks, tables, figures, headers│
│  • Classify region types                                │
│  • Determine reading order                              │
└─────────────────────────────────────────────────────────┘
     │
     ▼
┌─────────────────────────────────────────────────────────┐
│  Structure Recognition                                  │
│  • Table structure: rows, columns, spanning cells       │
│  • Document hierarchy: sections, subsections            │
│  • Logical relationships: caption → figure              │
└─────────────────────────────────────────────────────────┘
     │
     ▼
┌─────────────────────────────────────────────────────────┐
│  Text Recognition (OCR)                                 │
│  • Extract text from each detected region               │
│  • Apply region-specific processing                     │
└─────────────────────────────────────────────────────────┘
     │
     ▼
┌─────────────────────────────────────────────────────────┐
│  Key Information Extraction (KIE)                       │
│  • Identify semantic entities (names, dates, amounts)   │
│  • Extract key-value pairs                              │
│  • Link related information                             │
└─────────────────────────────────────────────────────────┘
     │
     ▼
Structured Data (JSON, Database Records, etc.)
```

---

## 2. Why Layout Analysis Matters for OCR

### The Problem with Raw OCR

Without layout analysis, OCR produces a stream of text that loses critical spatial relationships:

**Original invoice layout:**
```
┌─────────────────────────────────────────────┐
│  ACME CORP           Invoice #: INV-2024-001│
│  123 Main Street     Date: March 15, 2024   │
├─────────────────────────────────────────────┤
│  Item          Qty    Price    Total        │
│  Widget A       10    $99.99   $999.90      │
│  Widget B        5    $49.99   $249.95      │
├─────────────────────────────────────────────┤
│                       Subtotal: $1,249.85   │
│                       Tax (8%): $99.99      │
│                       TOTAL:    $1,349.84   │
└─────────────────────────────────────────────┘
```

**Raw OCR output (no layout analysis):**
```
ACME CORP Invoice #: INV-2024-001 123 Main Street Date: March 15, 
2024 Item Qty Price Total Widget A 10 $99.99 $999.90 Widget B 5 
$49.99 $249.95 Subtotal: $1,249.85 Tax (8%): $99.99 TOTAL: $1,349.84
```

**With layout and structure analysis:**
```json
{
  "vendor": {
    "name": "ACME CORP",
    "address": "123 Main Street"
  },
  "invoice_number": "INV-2024-001",
  "date": "2024-03-15",
  "line_items": [
    {"item": "Widget A", "qty": 10, "price": 99.99, "total": 999.90},
    {"item": "Widget B", "qty": 5, "price": 49.99, "total": 249.95}
  ],
  "subtotal": 1249.85,
  "tax": 99.99,
  "total": 1349.84
}
```

### Why Most OCR Failures Are Layout Failures

When OCR systems produce incorrect output, the root cause is often layout analysis rather than character recognition:

| Failure Type | Symptom | Root Cause |
|--------------|---------|------------|
| Column merge | "Name John Smith Age 42" instead of separate fields | Failed to detect column boundaries |
| Reading order | Jumped between columns mid-sentence | Incorrect reading order prediction |
| Table misalignment | Cell values shifted to wrong columns | Failed table structure recognition |
| Header/body confusion | Title treated as body text | Failed region classification |
| Caption misattribution | Figure caption attached to wrong figure | Failed relationship detection |

### The Business Case

Layout analysis transforms OCR from "here's all the text" (requiring human interpretation) to "here's the invoice number, route it to accounts payable" (enabling automation).

---

## 3. Document Layout Analysis (DLA)

Document Layout Analysis is the task of detecting and classifying the physical structure of a document page. It identifies regions like text blocks, tables, figures, headers, and footers, providing the foundation for all subsequent processing.

### DLA Sub-tasks

1. **Page Object Detection**: Locating bounding boxes for different layout elements
2. **Region Classification**: Assigning semantic labels (title, paragraph, table, figure, etc.)
3. **Reading Order Prediction**: Determining the sequence in which elements should be read
4. **Hierarchical Structure Analysis**: Understanding parent-child relationships (section → subsection → paragraph)

### DLA Approaches

**Classical Methods (pre-deep learning):**
- Rule-based algorithms using whitespace analysis
- Connected component analysis
- Projection profiles (horizontal/vertical histograms)
- X-Y cut algorithms for recursive page segmentation

**Deep Learning Methods:**

| Approach | Description | Examples |
|----------|-------------|----------|
| **Object Detection** | Treat layout elements as objects to detect | Faster R-CNN, YOLO, DETR |
| **Semantic Segmentation** | Pixel-wise classification of document images | U-Net, FCN |
| **Transformer-based** | End-to-end detection with attention | DINO, DLAFormer |
| **Multimodal** | Combine visual + text + layout features | LayoutLM, DiT |

### Layout Element Types

Standard layout element categories (as defined in DocLayNet):

| Class | Description |
|-------|-------------|
| **Title** | Document title or major heading |
| **Section-header** | Section or subsection heading |
| **Text** | Body paragraphs |
| **List-item** | Bulleted or numbered list entries |
| **Table** | Tabular data |
| **Picture** | Images, photographs, diagrams |
| **Caption** | Text describing figures or tables |
| **Formula** | Mathematical equations |
| **Page-header** | Running header |
| **Page-footer** | Running footer, page numbers |
| **Footnote** | Notes at bottom of page |

---

## 4. Layout Analysis Models

### The LayoutLM Family (Microsoft)

The LayoutLM series pioneered multimodal document understanding by combining text, layout (2D positions), and visual features.

**LayoutLM (2020)**
- First to pre-train on text + layout jointly
- Uses BERT architecture with 2D position embeddings
- Pre-trained on 11 million document pages from IIT-CDIP
- Text and layout are fed to the transformer; image features from Faster R-CNN are concatenated

**LayoutLMv2 (2020)**
- Integrates visual features into the transformer architecture (not just concatenation)
- Adds text-image alignment and text-image matching pre-training tasks
- Introduces spatial-aware self-attention mechanism
- Achieved state-of-the-art on FUNSD (0.8420 F1), CORD (0.9601), and SROIE (0.9781)

**LayoutLMv3 (2022)**
- Unified architecture using Vision Transformer (ViT) backbone for both text and image
- Unified text and image masking objectives during pre-training
- 95.1% mAP on PubLayNet with Cascade R-CNN head
- Strong baseline for DocLayNet and other document AI tasks

### DiT (Document Image Transformer)

DiT applies self-supervised pre-training specifically for document images, treating document understanding as a vision task.

- Based on Vision Transformer (ViT) architecture
- Pre-trained using BEiT-style masked image modeling on large document corpora
- DiT-Large with Cascade R-CNN: 94.9% mAP on PubLayNet
- Significantly outperforms models pre-trained on general images (ImageNet)
- Demonstrates value of domain-specific pre-training for documents

### YOLO-based Models

Single-stage object detection models optimized for speed.

**YOLOv5/v8 for Documents**
- Fast inference suitable for high-throughput pipelines
- YOLOv8 shown to outperform DiT and LayoutLMv3 on Bengali documents with 8.95% better IoU than DiT

**DocLayout-YOLO (2024)**
- Enhanced for document-specific challenges
- Uses diverse synthetic data and global-to-local adaptive perception
- Strong performance on DocLayNet benchmark

**PP-DocLayout (PaddlePaddle)**
- Uses knowledge distillation from GOT-OCR2.0's visual encoder
- Designed for high-quality structured data construction
- Foundational for table recognition, formula recognition, and information extraction

### DETR-based Models

End-to-end detection with transformers, eliminating hand-crafted components like NMS.

**DINO (DETR with Improved deNoising anchOr boxes)**
- Contrastive denoising training for improved box prediction
- ~95.5% mAP on PubLayNet, ~79.5% mAP on DocLayNet
- Strong baseline and component in ensemble methods

**DLAFormer (2024)**
- End-to-end unified model for multiple DLA sub-tasks
- Treats text region detection, logical role classification, and reading order prediction as relation prediction problems
- Novel type-wise queries to handle diverse page objects
- State-of-the-art on DocLayNet and Comp-HRDoc benchmarks

### BROS (BERT Relying On Spatiality)

- Pre-trained language model designed specifically for spatially distributed text
- Uses sinusoidal 2D position encoding for continuous coordinate representation
- Area-masking pre-training strategy for documents
- Combined with SPADE decoder for graph-based entity extraction
- Robust to text block ordering variations (unlike LayoutLM)

### Model Comparison

| Model | Type | Parameters | PubLayNet mAP | DocLayNet mAP | Key Strength |
|-------|------|------------|---------------|---------------|--------------|
| LayoutLMv3-Large | Multimodal | 357M | 95.1% | - | Unified text+image |
| DiT-Large | Vision | 304M | 94.9% | - | Document-specific pre-training |
| DINO | Detection | ~40M | 95.5% | 79.5% | Strong baseline |
| DLAFormer | End-to-end | - | - | SOTA | Multi-task unified |
| YOLOv8 | Detection | ~25M | ~88% | - | Speed |

---

## 5. Layout Analysis Datasets

### PubLayNet (IBM, 2019)

- **Size**: 360,000+ document images
- **Source**: PubMed Central Open Access articles
- **Classes**: 5 (Text, Title, List, Table, Figure)
- **Format**: COCO-style annotations
- **Use**: Large-scale pre-training, research benchmarks
- **Limitation**: Only scientific articles; limited layout diversity

### DocLayNet (IBM, 2022)

- **Size**: 80,863 manually annotated pages
- **Sources**: 6 diverse categories (Finance, Science, Patents, Tenders, Law, Manuals)
- **Classes**: 11 detailed classes
- **Key Features**:
  - Human-annotated by trained experts (gold standard)
  - Large layout variability
  - Double/triple annotations for subset (measures inter-annotator agreement)
  - Models fall ~10% behind inter-annotator agreement
- **Format**: COCO-style annotations

### DocBank (2020)

- **Size**: 500K document pages
- **Source**: arXiv papers
- **Classes**: 13 fine-grained categories
- **Generation**: Automatic annotation using LaTeX source
- **Limitation**: Scientific domain only

### Comparison

| Dataset | Size | Classes | Source | Annotation |
|---------|------|---------|--------|------------|
| PubLayNet | 360K | 5 | PubMed | Automatic |
| DocLayNet | 81K | 11 | Diverse | Human |
| DocBank | 500K | 13 | arXiv | Automatic |
| M6Doc | 9K | 74 | Diverse | Human |
| D⁴LA | - | - | Diverse | Human |

---

## 6. Reading Order Detection

Reading order prediction determines the sequence in which text regions should be read to preserve semantic meaning.

### Why Reading Order Matters

Multi-column documents, sidebars, callout boxes, and complex layouts create ambiguity about which region comes next. Incorrect reading order produces:

```
Correct order:                   Incorrect order:
"The quick brown fox             "The jumps quick over brown 
jumps over the lazy dog."        fox the lazy dog."
```

### Approaches

**Rule-based Methods:**
- Top-to-bottom, left-to-right sorting
- XY-cut recursive decomposition
- Works for simple single-column documents

**Learning-based Methods:**
- Pairwise ordering prediction (for each pair of elements, predict which comes first)
- Sequence modeling with positional features
- Graph-based approaches predicting adjacency relationships

**Integrated Approaches (DLAFormer):**
- Treats reading order as a relation prediction problem
- Unified with other DLA tasks in single model
- End-to-end learning captures complex reading patterns

### Hierarchical Document Structure Analysis (HDSA)

Beyond flat reading order, HDSA captures hierarchical relationships:

**Detect-Order-Construct Framework:**
1. **Detect**: Page object detection (text regions, tables, figures)
2. **Order**: Reading order prediction of identified objects
3. **Construct**: Build hierarchical structure (Table of Contents, section nesting)

Benchmarked on:
- PubLayNet and DocLayNet (page object detection)
- HRDoc (hierarchical structure reconstruction)
- Comp-HRDoc (comprehensive benchmark for all sub-tasks)

---

## 7. Table Structure Recognition (TSR)

Table Structure Recognition extracts the row/column structure, cell boundaries, and spanning relationships from tables in document images.

### TSR Sub-tasks

1. **Table Detection**: Find tables in the document
2. **Cell Detection**: Identify individual cells
3. **Row/Column Recognition**: Group cells into rows and columns
4. **Spanning Cell Detection**: Identify cells that span multiple rows or columns
5. **Cell Content Association**: Link detected structure with OCR'd text

### TSR Approaches

**Detection-based:**
- Detect rows, columns, and cells as objects
- Cascade R-CNN, Deformable DETR
- Challenge: mapping detected boxes to table structure

**Line-based:**
- Detect separation lines (row separators, column separators)
- TSRFormer: Dynamic queries for progressive line regression
- Better handles distorted or curved tables

**Sequence-based:**
- Generate HTML/LaTeX representation autoregressively
- TableMaster, TFLOP
- Directly outputs machine-readable format

**Graph-based:**
- Represent cells as nodes, relationships as edges
- Predict adjacency matrix
- Works well for complex borderless tables

### TSR Datasets

| Dataset | Size | Source | Features |
|---------|------|--------|----------|
| **PubTabNet** | 568K | Scientific papers | HTML annotations, large scale |
| **FinTabNet** | 70K+ | Financial reports | Complex real-world tables |
| **SciTSR** | 15K | Scientific literature | Cell adjacency labels |
| **PubTables-1M** | 1M | PMCOA corpus | Large-scale, high quality |
| **WTW** | - | Wild tables | Distorted, curved tables |

### TSR Models

**TableFormer (IBM)**
- Integrated in Docling for production use
- Handles complex spanning cells

**TSRFormer (2023)**
- Dynamic Query DETR (DQ-DETR) for separation line prediction
- Progressive line regression for distorted tables
- State-of-the-art on SciTSR, PubTabNet, WTW, FinTabNet

**TFLOP (2024)**
- Layout pointer mechanism for direct text region pointing
- Eliminates text region matching post-processing
- Span-aware contrastive supervision
- State-of-the-art on PubTabNet, FinTabNet, SynthTabNet

### Evaluation Metrics

**TEDS (Tree Edit Distance Similarity):**
- Compares predicted HTML structure with ground truth
- Captures both structure and content errors
- Standard metric for table recognition

**TEDS-Struct:**
- Structure-only variant ignoring OCR errors
- Fairer comparison when different OCR engines used

**GriTS (Grid Table Similarity):**
- Cell-level metric
- Measures row/column assignment accuracy

---

## 8. Key Information Extraction (KIE)

Key Information Extraction identifies and extracts specific fields from documents (e.g., vendor name, invoice number, total amount from invoices).

### KIE Problem Formulation

**Sequence Labeling:**
- Tag each token with BIO labels (Begin, Inside, Outside)
- Example: "Invoice **B-INVOICE_NUM** 12345 **I-INVOICE_NUM** dated **O** March **B-DATE** 15 **I-DATE**"
- Used by LayoutLM, BROS, StrucTexT

**Generative:**
- Generate structured output directly
- Example: Input → `{"invoice_number": "12345", "date": "March 15"}`
- Used by GenKIE, Donut, LLM-based approaches

**Graph-based:**
- Construct graph of text segments
- Predict node labels and edge relationships
- Used by SPADE decoder, GNN approaches

### KIE Datasets

**FUNSD (Form Understanding in Noisy Scanned Documents)**
- 199 annotated scanned forms
- 3 entity types: Header, Question, Answer
- Tasks: Entity labeling, entity linking
- Standard benchmark for form understanding

**SROIE (Scanned Receipts OCR and Information Extraction)**
- 626 training + 347 test receipt images
- 4 entities: Company, Date, Address, Total
- ICDAR 2019 challenge dataset

**CORD (Consolidated Receipt Dataset)**
- Receipt images from shops and restaurants
- 30 entities in 4 groups: Menu, Void menu, Subtotal, Total
- Tests grouped entity extraction

### KIE Models

**LayoutLM Series:**
- Pre-trained multimodal models
- Fine-tuned with classification head for sequence labeling
- LayoutLMv3: 0.9047 F1 on FUNSD

**BROS with SPADE:**
- SPADE decoder for graph-based output
- Predicts both entity labels and relationships
- Robust to text ordering variations

**GenKIE (2023):**
- Generative approach using text decoder
- More flexible output format
- Handles unseen entity types better

**LLM-based (2024-2025):**
- Zero-shot extraction with prompting
- GPT-4o, Qwen2-VL, InternVL 2.5 tested on KIE benchmarks
- Promising for few-shot scenarios

### KIE Evaluation

**Entity F1:**
- Standard precision/recall/F1 for entity extraction
- Doesn't capture grouping relationships

**KIEval (2025):**
- Accounts for entity grouping (multiple items in receipt)
- Entity-level and group-level evaluation
- Reveals LLM limitations in structured grouping

---

## 9. Entity Linking and Relation Extraction

Beyond extracting individual entities, understanding relationships between entities enables deeper document understanding.

### Relation Extraction in Documents

**Form Understanding:**
- Link questions to their answers
- Example: "Name:" → "John Smith"

**Table Understanding:**
- Link headers to data cells
- Example: "Total" column header → "$1,234.56" cell

**Document-level Relations:**
- Cross-sentence relationships
- Example: "The contract dated **March 15** referenced in **Section 3.2**"

### Approaches

**Classification-based:**
- For each entity pair, classify relationship type
- BiLSTM, BERT with classification head

**Graph-based:**
- Construct entity graph
- Predict edge types
- GNN message passing

**Generative:**
- Generate relationship triples directly
- REBEL, REXEL (2024)

### REXEL (2024)

End-to-end model for document-level relation extraction and entity linking:
- Performs mention detection, entity typing, disambiguation, coreference resolution, and relation classification in single forward pass
- 11x faster than pipeline approaches
- Fully links facts to reference knowledge graph

### Document-level Challenges

- Long-range dependencies across sentences
- Coreference resolution (multiple mentions of same entity)
- Implicit relationships requiring reasoning

---

## 10. Graph Neural Networks for Document Understanding

Graph Neural Networks (GNNs) naturally represent documents as graphs, where text regions are nodes and spatial/semantic relationships are edges.

### Document as Graph

**Node representation:**
- Each word or text block = one node
- Node features: text embedding, position, size, visual features

**Edge construction:**
- Spatial proximity (k-nearest neighbors)
- Visibility graph (direct line of sight)
- Fully connected with learned attention

### GNN Approaches

**Graph Convolutional Networks (GCN):**
- Aggregate information from neighboring nodes
- Learn spatial patterns like CNNs but on irregular graph structure
- Used for invoice reading, table detection

**Graph Attention Networks (GAT):**
- Attention-weighted aggregation
- Learn which neighbors are most important
- Better for variable-density documents

**Message Passing Neural Networks (MPNN):**
- General framework for GNN message passing
- Node features updated based on neighbor messages

### Doc2Graph Framework (2022)

Task-agnostic document understanding with GNNs:
- Single framework for multiple tasks
- Evaluated on FUNSD (form understanding), invoice layout analysis, table detection
- Demonstrates GNN versatility for document tasks

### GNN Advantages for Documents

| Advantage | Explanation |
|-----------|-------------|
| **Spatial reasoning** | Naturally encodes 2D relationships |
| **Irregular structure** | Handles variable layouts |
| **Small model size** | GNN for SROIE: 53.6K parameters vs. hundreds of millions for transformers |
| **Template invariance** | Learns patterns across different layouts |

### Comparison with Transformers

| Aspect | GNN | Transformer |
|--------|-----|-------------|
| Parameters | Small (tens of thousands) | Large (hundreds of millions) |
| Pre-training | Often trained from scratch | Benefits from pre-training |
| Spatial encoding | Native via edges | Requires position embeddings |
| Long-range | Requires multiple layers | Native attention |
| Interpretability | Edge weights = relationships | Attention patterns |

---

## 11. Output Formats and Standards

Standardized formats preserve layout information alongside recognized text, enabling interoperability between OCR systems.

### hOCR

**Overview:**
- HTML-based format with OCR-specific class attributes
- Developed for Tesseract, now widely supported
- Embeds bounding boxes, confidence scores, reading order

**Example:**
```html
<div class="ocr_page" title="bbox 0 0 2480 3508">
  <div class="ocr_carea" title="bbox 100 100 2000 500">
    <p class="ocr_par" title="bbox 100 100 2000 150">
      <span class="ocr_line" title="bbox 100 100 800 130">
        <span class="ocrx_word" title="bbox 100 100 200 130; x_wconf 95">Invoice</span>
        <span class="ocrx_word" title="bbox 220 100 350 130; x_wconf 92">Number:</span>
      </span>
    </p>
  </div>
</div>
```

**Key Properties:**
- `bbox`: Bounding box coordinates (left, top, right, bottom)
- `x_wconf`: Word confidence (0-100)
- `baseline`: Text baseline for proper alignment

### ALTO XML (Analyzed Layout and Text Object)

**Overview:**
- XML schema developed for library digitization
- Maintained by Library of Congress
- Describes text placement, style, and layout structure

**Example:**
```xml
<alto>
  <Layout>
    <Page WIDTH="2480" HEIGHT="3508">
      <PrintSpace>
        <TextBlock ID="TB1">
          <TextLine>
            <String CONTENT="Invoice" HPOS="100" VPOS="100" WIDTH="100" HEIGHT="30"/>
            <String CONTENT="Number:" HPOS="220" VPOS="100" WIDTH="130" HEIGHT="30"/>
          </TextLine>
        </TextBlock>
      </PrintSpace>
    </Page>
  </Layout>
</alto>
```

**Features:**
- Detailed typographic information (font, style)
- Hierarchical structure (page → block → line → string)
- Processing metadata
- Versions: ALTO 1.0 (2004) through ALTO 4.3 (current)

### PAGE XML (Page Analysis and Ground-truth Elements)

**Overview:**
- Developed for document analysis ground truth
- Supports complex layouts and reading order
- Used by Transkribus and other HTR systems

**Features:**
- Polygon regions (not just rectangles)
- Explicit reading order
- Text line baseline coordinates
- Multiple transcription alternatives

### Format Comparison

| Feature | hOCR | ALTO | PAGE XML |
|---------|------|------|----------|
| Base format | HTML | XML | XML |
| Bounding boxes | Yes | Yes | Yes (+ polygons) |
| Confidence | Yes | Yes | Yes |
| Reading order | Implicit | Partial | Explicit |
| Text alternatives | No | No | Yes |
| Primary use | Web/Tesseract | Libraries | HTR/Ground truth |

### Conversion Tools

**ocr-fileformat (UB-Mannheim):**
```bash
# Convert ALTO to hOCR
ocr-transform alto hocr input.xml output.hocr

# Convert hOCR to ALTO 3.0
ocr-transform hocr alto3.0 input.hocr output.xml

# Validate against schema
ocr-validate alto-3-1 document.xml
```

Supports: hOCR, ALTO (1.0-4.3), PAGE XML, ABBYY FineReader XML

---

## 12. Tools and Implementations

### Docling (IBM)

**Overview:**
- Open-source document conversion framework
- MIT license, donated to Linux Foundation AI & Data
- Integrated layout analysis (DocLayNet) and table recognition (TableFormer)

**Capabilities:**
- PDF, DOCX, PPTX, XLSX, HTML, images
- Advanced PDF understanding: layout, reading order, tables, formulas
- Export: Markdown, HTML, DocTags, JSON
- Local execution for sensitive data

**Usage:**
```python
from docling.document_converter import DocumentConverter

converter = DocumentConverter()
result = converter.convert("document.pdf")
print(result.document.export_to_markdown())
```

**Granite-Docling (2025):**
- 258M parameter VLM for end-to-end document understanding
- Handles math, code, tables in single model
- Competitive with much larger systems
- Uses DocTags structured vocabulary for output

### Layout Parser

**Overview:**
- Python library for document layout analysis
- Unified interface for multiple detection models
- Built-in OCR integration

**Features:**
```python
import layoutparser as lp

# Load model
model = lp.Detectron2LayoutModel("lp://PubLayNet/faster_rcnn_R_50_FPN_3x")

# Detect layout
layout = model.detect(image)

# OCR each region
ocr_agent = lp.TesseractAgent()
for region in layout:
    text = ocr_agent.detect(region.crop(image))
```

**Supported Models:**
- Detectron2-based (Faster R-CNN, Mask R-CNN)
- PaddleDetection
- Pre-trained on PubLayNet, DocBank, etc.

### Surya

**Overview:**
- OCR, layout analysis, reading order, table recognition
- 90+ languages supported
- Local execution

**Benchmarks:**
- Layout analysis: 88% mean accuracy on PubLayNet
- Reading order: Benchmarked on separate reading order dataset
- ~0.4 seconds per image on A10 GPU

### PaddleOCR PP-Structure

**Overview:**
- Part of PaddlePaddle ecosystem
- Layout analysis + table recognition + KIE
- Optimized for Chinese and English

**Components:**
- PP-DocLayout: Layout detection
- TableMaster: Table structure recognition
- SER/RE: Key information extraction

### Commercial Solutions

| Solution | Provider | Key Features |
|----------|----------|--------------|
| **Document AI** | Google Cloud | Layout Parser, form parsing, entity extraction |
| **Form Recognizer** | Azure | Pre-built models for invoices, receipts |
| **Textract** | AWS | Tables, forms, queries |
| **ABBYY FineReader** | ABBYY | Advanced layout analysis, high accuracy |

---

## 13. VLMs and Implicit Layout Understanding

Vision-Language Models (VLMs) handle layout understanding implicitly through their visual encoders, without explicit layout analysis stages.

### How VLMs Understand Layout

**Traditional Pipeline:**
```
Image → Layout Analysis → OCR → KIE → Structured Output
```

**VLM Approach:**
```
Image + Prompt → VLM → Structured Output (layout understood implicitly)
```

VLMs encode spatial relationships through:
1. **Positional embeddings** in vision encoder patches
2. **Attention patterns** that capture spatial proximity
3. **Pre-training** on documents with spatial understanding tasks

### VLMs for Document Understanding

**General-purpose VLMs:**
- GPT-4o, Claude, Gemini
- Zero-shot extraction via prompting
- Handle diverse document types
- May struggle with precise spatial reasoning

**Document-specialized VLMs:**

| Model | Specialization |
|-------|----------------|
| **Qwen2.5-VL** | High-resolution document understanding |
| **DeepSeek-OCR** | Token-efficient document processing |
| **InternVL3** | Fine-grained document parsing |
| **GOT-OCR2.0** | General OCR theory with visual encoder |

### Prompt-based Layout Extraction

```
Prompt: "Extract all tables from this document and convert to JSON. 
Preserve the row/column structure."

Response:
{
  "tables": [
    {
      "caption": "Quarterly Revenue",
      "headers": ["Region", "Q1", "Q2", "Q3", "Q4"],
      "rows": [
        ["North", "1.2M", "1.4M", "1.5M", "1.8M"],
        ["South", "0.8M", "0.9M", "1.0M", "1.2M"]
      ]
    }
  ]
}
```

### VLM Limitations for Layout

| Limitation | Description |
|------------|-------------|
| **No explicit coordinates** | VLMs typically don't output bounding boxes |
| **Spatial hallucination** | May invent relationships between regions |
| **Complex tables** | Struggle with spanning cells, nested headers |
| **Long documents** | Context limits require chunking |
| **Determinism** | Same document may produce different structures |

### Hybrid Approaches

Combine traditional layout analysis with VLM understanding:

```
1. Layout Analysis (YOLO/DETR): Detect regions, tables, figures
2. OCR (Tesseract/EasyOCR): Extract text with coordinates
3. VLM (GPT-4/Claude): Semantic interpretation of extracted content
```

This provides:
- Explicit bounding boxes from layout analysis
- Reliable text coordinates from traditional OCR
- Semantic understanding from VLM

---

## 14. Benchmarks and Evaluation Metrics

### Layout Analysis Metrics

**mAP (Mean Average Precision):**
- Standard object detection metric
- COCO-style evaluation at IoU thresholds
- mAP@[.50:.95] for comprehensive evaluation

**IoU (Intersection over Union):**
- Measures overlap between predicted and ground truth boxes
- IoU = Area(Intersection) / Area(Union)

### Table Structure Metrics

**TEDS (Tree Edit Distance Similarity):**
```
TEDS = 1 - (EditDistance(pred_tree, gt_tree) / max(|pred_tree|, |gt_tree|))
```
- Compares HTML table trees
- Captures structural and content errors
- Range: 0 (completely wrong) to 1 (perfect)

**TEDS-Struct:**
- Structure-only variant ignoring OCR errors
- Fairer comparison when different OCR engines used

**GriTS (Grid Table Similarity):**
- Cell-level evaluation
- Measures correct assignment of text to cells

### KIE Metrics

**Entity F1:**
- Standard precision/recall for entity extraction
- Micro-averaged across entity types

**Exact Match:**
- Strict matching of extracted values
- Sensitive to formatting differences

**Relaxed Match:**
- Allows minor variations (whitespace, case)
- More practical for real applications

### Benchmark Results Summary

**Layout Analysis (mAP):**

| Model | PubLayNet | DocLayNet |
|-------|-----------|-----------|
| LayoutLMv3 + Cascade R-CNN | 95.1% | - |
| DiT-Large + Cascade R-CNN | 94.9% | - |
| DINO | 95.5% | 79.5% |
| DLAFormer | SOTA | SOTA |

**Table Structure (TEDS):**

| Model | PubTabNet | FinTabNet |
|-------|-----------|-----------|
| TableMaster | 96.2% | - |
| TSRFormer | SOTA | SOTA |
| TFLOP | SOTA | SOTA |

**Key Information Extraction (F1):**

| Model | FUNSD | SROIE | CORD |
|-------|-------|-------|------|
| LayoutLMv3 | 0.904 | 0.978 | 0.960 |
| BROS | 0.820 | 0.950 | 0.954 |

---

## 15. Decision Guide

### Choosing Layout Analysis Approach

```
┌─────────────────────────────────────────────────────────────┐
│ What's your primary constraint?                             │
├───────────────────────┬─────────────────────────────────────┤
│ Speed (real-time)     │ → YOLO-based (YOLOv8, DocLayout-YOLO)│
│ Accuracy (batch)      │ → DINO, DLAFormer, LayoutLMv3       │
│ Resource-limited      │ → Lightweight models, Surya         │
│ Multi-task            │ → DLAFormer (unified), Docling      │
│ Enterprise/production │ → Docling, Document AI (GCP)        │
└───────────────────────┴─────────────────────────────────────┘
```

### Choosing KIE Approach

```
┌─────────────────────────────────────────────────────────────┐
│ What type of documents?                                     │
├───────────────────────┬─────────────────────────────────────┤
│ Fixed templates       │ → Rule-based + traditional OCR      │
│ Semi-structured forms │ → LayoutLMv3, BROS + SPADE          │
│ Variable layouts      │ → VLM-based (GPT-4, Claude)         │
│ High volume invoices  │ → Fine-tuned LayoutLM + GNN         │
│ Few training examples │ → LLM few-shot, GenKIE              │
└───────────────────────┴─────────────────────────────────────┘
```

### Tool Selection Matrix

| Scenario | Recommended Tool |
|----------|------------------|
| PDF to structured Markdown | Docling |
| Form field extraction (cloud) | Azure Form Recognizer, Google Document AI |
| Table extraction (local) | Docling + TableFormer, Surya |
| Custom layout model training | Layout Parser + Detectron2 |
| Research/experimentation | Layout Parser, Surya |
| Production pipeline (open source) | Docling |
| Low-resource deployment | Surya, lightweight YOLO |

### Integration Patterns

**RAG (Retrieval-Augmented Generation) Pipeline:**
```
Document → Docling → Chunks with metadata → Vector DB → LLM Query
```

**Invoice Processing Pipeline:**
```
Scan → Layout Analysis → Table Detection → KIE → Validation → ERP
```

**Historical Document Digitization:**
```
Image → Preprocessing → Layout → HTR/OCR → hOCR/ALTO → Archive
```

---

## Summary

Layout analysis, structure recognition, and key information extraction transform raw OCR output into usable structured data. The field has evolved from rule-based methods to deep learning approaches that combine visual, textual, and spatial understanding.

**Key Takeaways:**

1. **Layout analysis is foundational** — most "OCR failures" are actually layout failures
2. **Multimodal models dominate** — LayoutLM, DiT, and similar models combine text, layout, and vision
3. **Tables remain challenging** — TSR requires specialized models (TSRFormer, TFLOP)
4. **VLMs offer new paradigm** — implicit layout understanding through prompting
5. **Hybrid approaches excel** — combine traditional layout analysis with VLM understanding
6. **Standardized formats enable interoperability** — hOCR, ALTO, PAGE XML preserve layout information
7. **Tools like Docling democratize access** — production-ready open-source pipelines

The convergence of layout analysis, OCR, and language models continues to drive improvements in document understanding, making automated extraction increasingly viable across diverse document types.

---

## References

### Papers

- Xu et al., "LayoutLM: Pre-training of Text and Layout for Document Image Understanding" (KDD 2020)
- Xu et al., "LayoutLMv2: Multi-modal Pre-training for Visually-Rich Document Understanding" (2020)
- Huang et al., "LayoutLMv3: Pre-training for Document AI with Unified Text and Image Masking" (ACM MM 2022)
- Li et al., "DiT: Self-supervised Pre-training for Document Image Transformer" (2022)
- Hong et al., "BROS: A Pre-trained Language Model Focusing on Text and Layout" (AAAI 2022)
- Zhong et al., "PubLayNet: Largest Dataset Ever for Document Layout Analysis" (ICDAR 2019)
- Pfitzmann et al., "DocLayNet: A Large Human-Annotated Dataset for Document-Layout Analysis" (KDD 2022)
- Wang et al., "DLAFormer: An End-to-End Transformer-Based Approach for Document Layout Analysis" (2024)
- Lin et al., "TSRFormer: Table Structure Recognition with Transformers" (2022)
- Riba et al., "Table Detection in Invoice Documents by Graph Neural Networks" (ICDAR 2019)
- Gemelli et al., "Doc2Graph: A Task Agnostic Document Understanding Framework based on Graph Neural Networks" (ECCV 2022)

### Datasets

- PubLayNet: https://github.com/ibm-aur-nlp/PubLayNet
- DocLayNet: https://github.com/DS4SD/DocLayNet
- FUNSD: https://guillaumejaume.github.io/FUNSD/
- SROIE: https://rrc.cvc.uab.es/?ch=13
- CORD: https://github.com/clovaai/cord
- PubTabNet: https://github.com/ibm-aur-nlp/PubTabNet
- PubTables-1M: https://github.com/microsoft/table-transformer

### Tools

- Docling: https://github.com/docling-project/docling
- Layout Parser: https://github.com/Layout-Parser/layout-parser
- Surya: https://github.com/datalab-to/surya
- ocr-fileformat: https://github.com/UB-Mannheim/ocr-fileformat
- Doc2Graph: https://github.com/andreagemelli/doc2graph

### Standards

- hOCR Specification: http://kba.github.io/hocr-spec/
- ALTO Standard: https://www.loc.gov/standards/alto/
- PAGE XML: https://github.com/PRImA-Research-Lab/PAGE-XML