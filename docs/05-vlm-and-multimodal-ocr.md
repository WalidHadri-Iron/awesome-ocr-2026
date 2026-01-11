# VLM and Multimodal OCR

> The paradigm shift from pipeline-based OCR to end-to-end visual understanding.

Vision Language Models (VLMs) represent a fundamental change in how machines read documents. Instead of detecting text regions and recognizing characters separately, VLMs process entire images as visual input and generate text through language modeling — understanding what they see rather than just transcribing it.

---

## 1. Overview

### What Are VLMs?

Vision Language Models are neural networks that combine:
- A **vision encoder** that processes images into numerical representations
- A **language model** that generates text while attending to visual information

When applied to OCR, VLMs don't just extract text — they *understand* documents. They can answer questions, extract structured data, and reason about content in ways traditional OCR cannot.

### The Core Principle

> **VLM-based OCR prioritizes semantic understanding over deterministic character recognition.**

This is the fundamental trade-off. Traditional OCR aims for exact character-by-character transcription. VLM-based OCR aims for meaningful extraction — which sometimes means better results, and sometimes means hallucinated ones.

### The Promise

| Capability | Traditional OCR | VLM-Based OCR |
|------------|-----------------|---------------|
| Text extraction | ✅ Core strength | ✅ Capable |
| Layout understanding | ⚠️ Limited | ✅ Strong |
| Structured output (JSON) | ❌ Requires post-processing | ✅ Native |
| Context awareness | ❌ None | ✅ Understands semantics |
| Zero-shot generalization | ❌ Needs training | ✅ Works on new formats |
| Deterministic output | ✅ Reproducible | ⚠️ May vary |

### The Trade-offs

| Advantage | Corresponding Risk |
|-----------|-------------------|
| Understands context | May hallucinate content |
| Flexible output formats | Less predictable structure |
| Works on complex layouts | Slower processing |
| No training required | Higher per-document cost |
| Handles degraded inputs | May "fill in" missing text |

---

## 2. How VLM-Based OCR Works

### Architecture Components

```
┌─────────────────────────────────────────────────────────────────┐
│                        VLM Architecture                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────┐    ┌─────────────┐    ┌─────────────────┐    │
│   │   Vision    │    │ Projection  │    │   Language      │    │
│   │   Encoder   │ →  │   Layer     │ →  │   Model (LLM)   │    │
│   │             │    │             │    │                 │    │
│   │  ViT/CLIP/  │    │  MLP or     │    │  Transformer    │    │
│   │  SigLIP     │    │  Cross-Attn │    │  Decoder        │    │
│   └─────────────┘    └─────────────┘    └─────────────────┘    │
│         ↑                                       ↓              │
│      [Image]                              [Generated Text]     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**Vision Encoder:**
- Splits images into patches (typically 16×16 or 14×14 pixels)
- Processes patches through transformer layers
- Outputs visual embeddings (feature vectors)
- Common architectures: ViT, CLIP, SigLIP, SAM

**Projection Layer:**
- Bridges the gap between vision and language embedding spaces
- Vision encoders output ~1,408-dimensional vectors
- LLMs expect ~4,096-dimensional inputs
- Typically a 2-layer MLP that learns alignment during training

**Language Model (LLM):**
- Receives projected visual tokens + text prompt
- Generates output text autoregressively
- Attends to both visual and textual context
- Common backbones: LLaMA, Qwen, Mistral, proprietary (GPT, Claude)

### Tokenization & Representation

Understanding how images become tokens is crucial for working with VLMs:

**Visual Tokens:**
```
┌──────────────────────────────────┐
│  Original Image (1024 × 1024)    │
└──────────────────────────────────┘
                 ↓
┌──────────────────────────────────┐
│  Patch Grid (64 × 64 patches)    │
│  = 4,096 patches                 │
└──────────────────────────────────┘
                 ↓
┌──────────────────────────────────┐
│  Vision Tokens                   │
│  4,096 tokens (or compressed)    │
└──────────────────────────────────┘
```

**Positional Encoding:**
- Preserves spatial relationships between patches
- Methods: learned embeddings, RoPE (Rotary Position Embedding)
- Critical for understanding document layout

**Fusion Strategies:**

| Strategy | How It Works | Trade-off |
|----------|--------------|-----------|
| Concatenation | Visual tokens prepended to text tokens | Simple, high token count |
| Cross-attention | LLM attends to visual features at each layer | Richer, more compute |
| Early fusion | Visual + text processed together from start | Unified, harder to train |

**Token Compression:**

High-resolution documents generate many tokens. Compression techniques reduce cost:

| Model | Compression Approach | Tokens per Page |
|-------|---------------------|-----------------|
| Standard VLM | No compression | 2,000–4,000 |
| DeepSeek-OCR | 16× convolutional compression | 64–256 |
| Qwen2.5-VL | Adaptive resolution | 500–2,000 |

### Processing Flow

```
1. Image Input
   └─→ Document page, photo, screenshot

2. Preprocessing
   └─→ Resize, normalize, split into patches

3. Vision Encoding
   └─→ Patches → ViT → Visual embeddings

4. Projection
   └─→ Visual embeddings → Language model space

5. Prompt Construction
   └─→ [Visual tokens] + [System prompt] + [User instruction]

6. Language Model Decoding
   └─→ Autoregressive text generation

7. Output
   └─→ Plain text, Markdown, JSON, etc.
```

### Key Difference from Traditional OCR

| Aspect | Traditional OCR | VLM-Based OCR |
|--------|-----------------|---------------|
| **Pipeline** | Detection → Recognition → Post-processing | End-to-end |
| **Intermediate outputs** | Bounding boxes, character probabilities | None (black box) |
| **Text representation** | Explicit character sequence | Emergent from visual understanding |
| **Layout handling** | Separate module | Implicit in visual encoding |
| **Semantic understanding** | None | Built-in |

---

## 3. Key Capabilities

### Prompt-Based Extraction

Instead of getting all text, ask for what you need:

```
Prompt: "Extract the invoice number, date, and total amount."

Output: {
  "invoice_number": "INV-2024-0042",
  "date": "2024-03-15",
  "total_amount": "$1,234.56"
}
```

### Structured Output Generation

VLMs can output directly in structured formats:

| Format | Use Case | Example |
|--------|----------|---------|
| **JSON** | API integration, databases | `{"name": "John", "amount": 100}` |
| **Markdown** | Documentation, reports | `# Title\n- Item 1\n- Item 2` |
| **HTML tables** | Complex table preservation | `<table><tr><td>...</td></tr></table>` |
| **Key-value pairs** | Form extraction | `Name: John Doe` |

### Context Understanding

VLMs understand what text *means*, not just what it *says*:

```
Document contains: "Total: 1,234.56"

Traditional OCR: Returns "Total: 1,234.56" (just text)

VLM understands:
- This is a monetary amount
- It's the total (not a subtotal or tax)
- It's in dollars (from context)
- It relates to the line items above
```

### Multi-Modal Reasoning

VLMs combine text, tables, charts, and images:

```
Prompt: "What was the revenue growth from Q1 to Q4 based on this chart?"

VLM: "Based on the bar chart, revenue grew from $2.3M in Q1 to 
      $3.1M in Q4, representing a 35% increase."
```

### Zero-Shot Generalization

Works on document types never seen during training:

- No template configuration required
- No training data collection
- Handles novel layouts automatically
- Adapts to new formats through prompting

### Multi-Language Support

Handles mixed scripts naturally:

```
Document: "Invoice #12345 发票编号 Facture"

VLM correctly extracts content in English, Chinese, and French
without language-specific configuration.
```

### Cross-Page Reasoning

Modern VLMs can process multiple pages as context:

- Reference information across pages
- Maintain consistency in multi-page documents
- Extract data that spans page breaks
- Limited by context window size

---

## 4. Major VLM Models for OCR

### General-Purpose Multimodal LLMs

These are broad-capability models with strong OCR as one of many skills:

| Model | Provider | Strengths | Considerations |
|-------|----------|-----------|----------------|
| **GPT-4o / GPT-4.1** | OpenAI | High accuracy, wide capability | Content policy rejections, cost |
| **Gemini 2.5 Pro** | Google | Long context (1M+ tokens), speed | May refuse certain documents |
| **Claude 4 Opus/Sonnet** | Anthropic | Strong reasoning, low hallucination | Cost for high volume |

### OCR-Optimized VLMs

Models specifically trained or optimized for document understanding:

| Model | Provider | Params | Strengths |
|-------|----------|--------|-----------|
| **Qwen2.5-VL / Qwen3-VL** | Alibaba | 7B–72B | Top open-source OCR performer, 29+ languages |
| **InternVL3** | OpenGVLab | 78B | Industrial-level, 3D reasoning |
| **MiniCPM-V** | OpenBMB | 3B | Mobile-deployable, 30+ languages |
| **DeepSeek-OCR** | DeepSeek | 3B | Extreme token compression (10–20×) |
| **Mistral OCR 3** | Mistral | — | HTML table reconstruction, images extraction |
| **PaddleOCR-VL** | Baidu | 0.9B | 109 languages, resource-efficient |

### Hybrid OCR + LLM Systems

Combine traditional OCR with LLM post-processing:

| System | Approach |
|--------|----------|
| **PP-ChatOCR** (Baidu) | PaddleOCR + ERNIE for Q&A over documents |
| **Document AI** (Google) | Specialized models for forms, invoices, IDs |
| **Textract** (AWS) | OCR + ML for tables, forms, queries |
| **Nanonets-OCR-s** | VLM fine-tuned for semantic Markdown output |

### Model Comparison

| Model | Context Window | OCR Strength | Best For |
|-------|---------------|--------------|----------|
| GPT-4o | 128K tokens | Very strong | General documents, mixed content |
| Gemini 2.5 Pro | 1M+ tokens | Very strong | Long documents, multi-page |
| Claude 4 | 200K tokens | Strong | Complex reasoning, low hallucination |
| Qwen2.5-VL-72B | 128K tokens | Excellent | Self-hosted, JSON extraction |
| DeepSeek-OCR | Variable | Excellent | High-volume, cost-sensitive |
| Mistral OCR 3 | — | Excellent | Tables, structured extraction |

---

## 5. How OCR-Specialized VLMs Differ from General VLMs

General-purpose VLMs (GPT-4o, Claude, Gemini) can do OCR, but OCR-specialized VLMs are trained differently and optimized for document understanding. Understanding these differences helps you choose the right tool.

### What Makes a VLM "OCR-Specialized"?

| Aspect | General VLM | OCR-Specialized VLM |
|--------|-------------|---------------------|
| **Training data** | Web images, photos, diagrams | Documents, forms, tables, receipts |
| **Primary objective** | General visual understanding | Text extraction accuracy |
| **Output format** | Natural language | Structured (Markdown, HTML, JSON) |
| **Resolution handling** | Standard (often downsampled) | High-resolution optimized |
| **Layout awareness** | Implicit | Explicit (reading order, structure) |
| **Token efficiency** | Not optimized | Compressed for long documents |

### Training Data Differences

**General VLMs** are pretrained on diverse image-text pairs:
- Web images with captions (LAION, CC3M)
- Natural scenes, photos, artwork
- Some document images mixed in
- OCR is one of many capabilities

**OCR-Specialized VLMs** are trained on document-heavy datasets:

| Dataset Type | Examples | Purpose |
|--------------|----------|---------|
| **Scanned documents** | IIT-CDIP, RVL-CDIP | Layout understanding |
| **Receipts/invoices** | SROIE, CORD | Structured extraction |
| **Tables** | PubTabNet, FinTabNet | Table parsing |
| **Forms** | FUNSD, XFUND | Key-value extraction |
| **Scientific papers** | arXiv renders, Nougat data | Math, formulas, figures |
| **Synthetic documents** | Rendered HTML/PDF | Controlled training |

**Example: Qwen2.5-VL training mix:**
> "Pre-training data includes OCR datasets as explicitly mentioned in the technical report section 2.2.1"

**Example: NVIDIA Nemotron VLM Dataset:**
- 67% VQA samples
- 28.4% OCR samples
- 4.6% Image captioning
- Purpose-built for enterprise document processing

### Training Pipeline Differences

**General VLM training (simplified):**
```
1. Vision-language alignment (image-caption pairs)
2. Instruction tuning (diverse tasks)
3. RLHF/preference optimization
```

**OCR-Specialized VLM training (e.g., Ocean-OCR, olmOCR):**
```
1. Vision-language alignment
   └── Include document-heavy datasets

2. Vision-language pretraining
   └── 50% text data + 50% vision data
   └── Interleaved image-text from books/papers
   └── High-quality OCR annotations

3. OCR-specific supervised fine-tuning
   └── Document parsing tasks
   └── Table extraction
   └── Formula recognition
   └── Reading order preservation

4. (Optional) Reinforcement learning
   └── Unit test rewards (olmOCR 2)
   └── Binary verification of extraction correctness
```

### Architecture Optimizations

OCR-specialized VLMs often have architectural changes:

**High-Resolution Handling:**
- General VLMs often downsample images (lose fine text details)
- OCR VLMs use techniques like:
  - Adaptive tiling (split into patches, process separately)
  - Dynamic resolution (process at native resolution)
  - Token compression (reduce tokens while preserving text)

**Example: DeepSeek-OCR Architecture:**
```
┌─────────────────────────────────────────────────────┐
│                   DeepEncoder                        │
├─────────────────────────────────────────────────────┤
│  SAM-base (80M)     → Window attention (local)      │
│         ↓                                            │
│  16× Compressor     → Reduce 4096 → 256 tokens      │
│         ↓                                            │
│  CLIP-large (300M)  → Global attention              │
├─────────────────────────────────────────────────────┤
│  Result: High-res input → Few vision tokens          │
│  (1024×1024 image → 64-256 tokens vs 2000+ typical) │
└─────────────────────────────────────────────────────┘
```

**Token Efficiency Comparison:**

| Model | Tokens per Page | Approach |
|-------|-----------------|----------|
| Standard VLM | 2,000–4,000 | No compression |
| GOT-OCR 2.0 | 256 | Optimized encoder |
| DeepSeek-OCR | 64–256 | 16× compression |
| Qwen2.5-VL | 500–2,000 | Adaptive resolution |

### Fine-Tuning for Your Use Case

You can specialize a general VLM for OCR through fine-tuning:

**When to fine-tune:**
- Domain-specific documents (medical forms, legal contracts)
- Specific output schema requirements
- Languages underrepresented in base model
- Handwriting styles specific to your data

**Fine-tuning approaches:**

| Method | Parameters Updated | GPU Requirement | Best For |
|--------|-------------------|-----------------|----------|
| **Full fine-tuning** | All | High (40GB+) | Maximum accuracy |
| **LoRA** | Low-rank adapters | Medium (16GB) | Good balance |
| **QLoRA** | Quantized + LoRA | Low (8GB) | Resource-constrained |

**Typical fine-tuning recipe:**
```python
# Simplified example structure
training_data = [
    {
        "image": "receipt_001.jpg",
        "prompt": "Extract all text from this receipt",
        "response": "Store: ACME MART\nDate: 2024-03-15\n..."
    },
    # ... hundreds to thousands of examples
]

# Train with LoRA on Qwen2.5-VL
# 10-50 epochs, learning rate 1e-4 to 1e-5
```

**Data requirements:**
- Minimum: ~500 examples for noticeable improvement
- Recommended: 2,000–10,000 examples for robust performance
- Include edge cases and failure modes

### Key Takeaway

> **General VLMs can do OCR. OCR-specialized VLMs do it better, faster, and cheaper.**

Choose based on your needs:
- **Occasional OCR, varied content** → General VLM (GPT-4o, Claude)
- **High-volume document processing** → OCR-specialized (Qwen2.5-VL, DeepSeek-OCR)
- **Domain-specific documents** → Fine-tuned VLM on your data

---

## 6. Spatial Information and Bounding Boxes

One of the most significant differences between traditional OCR and VLM-based OCR: **traditional OCR tells you WHERE text is; VLMs typically don't.**

### The Spatial Information Gap

**Traditional OCR output:**
```json
{
  "text": "Invoice #12345",
  "bounding_box": {
    "x": 50,
    "y": 100,
    "width": 200,
    "height": 30
  },
  "confidence": 0.98
}
```

**Standard VLM OCR output:**
```
Invoice #12345
```

The VLM gives you the text but not its location. This matters for:
- Document annotation and highlighting
- Form field association
- Table cell extraction
- Error verification (checking where mistakes occur)
- Human-in-the-loop interfaces

### Why VLMs Struggle with Spatial Output

Several factors make bounding box prediction challenging for VLMs:

| Challenge | Explanation |
|-----------|-------------|
| **Training data bias** | VLMs trained on natural images, not structured documents |
| **Tokenization abstraction** | Text becomes embeddings, losing explicit coordinates |
| **Resolution/scaling** | Image resizing loses fine-grained position information |
| **No explicit spatial loss** | Models not trained to predict coordinates |

### VLMs That Support Grounding

Some VLMs are specifically designed to output spatial information:

**Models with native grounding:**

| Model | Grounding Capability | Output Format |
|-------|---------------------|---------------|
| **Qwen-VL / Qwen2.5-VL** | Visual grounding, bounding boxes | `<ref>text</ref><box>(x1,y1),(x2,y2)</box>` |
| **Florence-2** | Detection, segmentation, grounding | Bounding boxes, masks |
| **PaliGemma 2** | Grounded captioning | Coordinates in output |
| **Kosmos-2** | Grounding, referring expressions | `<grounding>` tokens |
| **Nemotron Parse 1.1** | Spatial grounding for documents | Bounding boxes + class attributes |
| **CogVLM** | Visual grounding | Coordinate tokens |

**Example: Qwen-VL grounding output:**
```
Prompt: "Find the invoice number in this document"

Output: The invoice number is <ref>INV-2024-0042</ref><box>(245,87),(412,115)</box>
```

### How to Get Spatial Information

**Option 1: Use a grounding-capable VLM**

```python
# Qwen2.5-VL with grounding
prompt = """
Locate all text in this document.
For each text element, provide:
1. The text content
2. Bounding box coordinates as (x1,y1,x2,y2)
Output as JSON.
"""
```

**Option 2: Hybrid approach (VLM + Traditional OCR)**

```
┌──────────────┐     ┌──────────────┐
│   Document   │ →   │ Traditional  │ → Bounding boxes
│    Image     │     │    OCR       │   + text
└──────────────┘     └──────────────┘
        │                   ↓
        │            ┌──────────────┐
        └──────────→ │     VLM      │ → Structured data
                     │  (validate,  │   + corrections
                     │   structure) │
                     └──────────────┘
```

Use traditional OCR for coordinates, VLM for understanding.

**Option 3: Specialized document AI services**

| Service | Spatial Output |
|---------|----------------|
| **AWS Textract** | Word/line bounding boxes |
| **Google Document AI** | Entity locations |
| **Azure Form Recognizer** | Field bounding boxes |
| **VLM Run** | Grounded JSON extraction |

### Grounding Accuracy Challenges

Even VLMs with grounding capabilities have limitations:

**Common failure modes:**

| Failure | Description |
|---------|-------------|
| **Imprecise boxes** | Coordinates slightly off, especially for small text |
| **Merged regions** | Adjacent text grouped into one box |
| **Missing elements** | Some text detected but not grounded |
| **Hallucinated coordinates** | Plausible but incorrect positions |
| **Resolution sensitivity** | Accuracy drops with image resizing |

**Why grounding is harder than recognition:**

> "Traditional OCR models explicitly model spatial relationships. Many general-purpose VLMs treat images as high-dimensional features without strong spatial constraints, leading to arbitrary bounding box placements."

### When Spatial Information Matters

**You need bounding boxes when:**
- Building document annotation interfaces
- Highlighting extracted fields for user verification
- Processing forms where field position defines meaning
- Creating training data for other models
- Debugging extraction errors
- Compliance/audit requirements (prove where data came from)

**You don't need bounding boxes when:**
- Just extracting text content
- Outputting to JSON/structured format
- Document Q&A (answer questions about content)
- Summarization tasks

### Practical Recommendations

| Scenario | Recommended Approach |
|----------|---------------------|
| **Need exact coordinates** | Traditional OCR (Tesseract, PaddleOCR) |
| **Need coordinates + understanding** | Hybrid: OCR for boxes, VLM for structure |
| **Approximate locations sufficient** | Grounding-capable VLM (Qwen-VL, Florence-2) |
| **No spatial needs** | Standard VLM OCR |
| **Enterprise/compliance** | Document AI services with audit trails |

### Future Direction

The field is actively working on better grounding:
- **Explicit coordinate training** — Models trained with bounding box supervision
- **Unified architectures** — Single models for detection + recognition + understanding
- **Confidence scores** — Spatial confidence alongside text confidence

Models like Nemotron Parse 1.1 represent this direction:
> "Outputs structured text with bounding boxes and class attributes, enabling comprehensive document understanding"

---

## 7. Prompt Engineering for OCR

Prompt design dramatically affects VLM OCR quality. The difference between a naive prompt and an optimized one can be the difference between 60% and 98% accuracy.

### Being Specific

**❌ Vague prompt:**
```
Extract the information from this document.
```

**✅ Specific prompt:**
```
Extract the following fields from this invoice:
- Vendor name (company issuing the invoice)
- Invoice number (usually starts with "INV-")
- Invoice date (in YYYY-MM-DD format)
- Line items (description, quantity, unit price, total)
- Subtotal, tax amount, and grand total
```

### Schema Provision

Provide the exact output format you expect:

```
Extract invoice data and return as JSON matching this schema:

{
  "vendor": {
    "name": "string",
    "address": "string"
  },
  "invoice_number": "string",
  "date": "YYYY-MM-DD",
  "line_items": [
    {
      "description": "string",
      "quantity": number,
      "unit_price": number,
      "total": number
    }
  ],
  "totals": {
    "subtotal": number,
    "tax": number,
    "grand_total": number
  }
}
```

### Negative Constraints

Tell the model what to *ignore*:

```
Extract all text from this document.

IGNORE:
- Page numbers
- Headers and footers that repeat on each page
- Watermarks
- Confidentiality notices
- Any handwritten annotations
```

### System Prompts

Set the model's role and behavior:

```
You are an expert OCR assistant specialized in financial documents.
Your task is to extract text with 100% accuracy.
If you cannot read a character clearly, output [unclear] rather than guessing.
Never invent or assume information that is not visible in the image.
```

### Temperature Settings

| Temperature | Behavior | Use Case |
|-------------|----------|----------|
| 0.0 | Most deterministic | Exact transcription needed |
| 0.1–0.3 | Low creativity | Structured extraction |
| 0.5–0.7 | Balanced | General document understanding |
| 0.8+ | High creativity | Never for OCR |

### Determinism Limits

**Critical understanding:** Even with temperature = 0, VLM output is not fully deterministic.

Sources of variance:
- **Sampling randomness** — some implementations still have stochastic elements
- **Vision encoding noise** — image preprocessing can vary
- **Floating-point precision** — GPU computations aren't perfectly reproducible
- **Batching effects** — different batch compositions can affect outputs

**Practical implication:** Running the same image twice may yield slightly different results. For critical applications, consider:
- Multiple inference passes with voting
- Confidence thresholds for flagging uncertain outputs
- Human review for high-stakes documents

### Prompt Comparison Example

**Task:** Extract receipt data

**Basic prompt (60-70% accuracy):**
```
What's in this receipt?
```

**Optimized prompt (95%+ accuracy):**
```
You are a receipt OCR system. Analyze this receipt image and extract:

1. Store name and address
2. Date and time of purchase
3. All line items with:
   - Item name (exactly as printed)
   - Quantity
   - Unit price
   - Line total
4. Subtotal
5. Tax (specify rate if shown)
6. Total amount paid
7. Payment method

Return as JSON. Use null for fields not visible.
Do not guess or infer values not clearly shown.
If text is unclear, use "[illegible]".
```

---

## 8. Structured Output Extraction

One of VLM-OCR's strongest advantages is native structured output generation.

### Output Formats

**JSON (most common for integration):**
```json
{
  "document_type": "invoice",
  "invoice_number": "INV-2024-0042",
  "vendor": "Acme Corp",
  "total": 1234.56,
  "line_items": [
    {"description": "Widget A", "qty": 10, "price": 99.99},
    {"description": "Widget B", "qty": 5, "price": 46.91}
  ]
}
```

**Markdown (for readable documents):**
```markdown
# Invoice #INV-2024-0042

**Vendor:** Acme Corp  
**Date:** March 15, 2024

## Line Items

| Item | Qty | Price | Total |
|------|-----|-------|-------|
| Widget A | 10 | $99.99 | $999.90 |
| Widget B | 5 | $46.91 | $234.55 |

**Total: $1,234.56**
```

**HTML Tables (for complex structures):**
```html
<table>
  <thead>
    <tr><th>Item</th><th>Qty</th><th>Price</th></tr>
  </thead>
  <tbody>
    <tr><td>Widget A</td><td>10</td><td>$99.99</td></tr>
    <tr><td colspan="2">Subtotal</td><td>$999.90</td></tr>
  </tbody>
</table>
```

### Use Cases

| Document Type | Extraction Target | Output Format |
|---------------|-------------------|---------------|
| Invoices | Vendor, line items, totals | JSON |
| Contracts | Parties, dates, clauses | JSON + Markdown |
| Forms | Field-value pairs | JSON |
| Reports | Full text with structure | Markdown |
| Tables | Structured data | JSON array or HTML |
| Receipts | Items, totals, payment | JSON |

### Accuracy Components

> **Important:** Structured output accuracy depends on both OCR correctness and schema adherence.

Two things can go wrong:
1. **OCR error:** Text misread ("$1,234" → "$1,334")
2. **Schema error:** Correct text, wrong field ("tax" placed in "total")

Evaluate both separately:
- **Text accuracy:** Compare extracted text to ground truth
- **Schema accuracy:** Compare JSON structure to expected schema
- **Field accuracy:** Compare each field value individually

### Downstream Integration

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Document   │ →   │   VLM OCR    │ →   │    JSON      │
│    Image     │     │  Extraction  │     │   Output     │
└──────────────┘     └──────────────┘     └──────────────┘
                                                  ↓
                     ┌────────────────────────────┴────────────────────────────┐
                     ↓                            ↓                            ↓
              ┌──────────────┐           ┌──────────────┐           ┌──────────────┐
              │   Database   │           │     ERP      │           │   Workflow   │
              │    Insert    │           │   System     │           │  Automation  │
              └──────────────┘           └──────────────┘           └──────────────┘
```

---

## 9. Limitations and Failure Modes

Understanding failure modes is critical for production deployment.

### Hallucination

**What it is:** Model generates text not present in the image.

**Types:**

| Hallucination Type | Example |
|--------------------|---------|
| **Invented text** | Adding a line item that doesn't exist |
| **Plausible completion** | Filling in partial text with likely (but wrong) content |
| **Format hallucination** | Generating expected fields with made-up values |
| **Confident errors** | Wrong text stated with high confidence |

**Example:**
```
Image shows: "Total: $1,2[smudged]4.56"

Hallucinated output: "Total: $1,234.56"  (could be $1,244.56, $1,254.56, etc.)
```

**Mitigation:**
- Use prompts that encourage "[unclear]" for ambiguous text
- Cross-validate critical fields
- Flag low-confidence extractions

### Spatial Hallucination

**What it is:** Model invents spatial relationships between elements.

**Examples:**
- Assigning a value to the wrong column
- Creating table structure that doesn't exist
- Merging separate text blocks
- Wrong reading order

```
Actual layout:         VLM interpretation:
┌────────┬────────┐    ┌─────────────────┐
│ Name   │ Alice  │    │ Name: Alice Bob │
├────────┼────────┤    │ Age: 25 30      │
│ Age    │ 25     │    └─────────────────┘
├────────┼────────┤    
│ Name   │ Bob    │    (Merged rows incorrectly)
├────────┼────────┤
│ Age    │ 30     │
└────────┴────────┘
```

### Character-Level Errors

Common misreadings:

| Actual | Misread As | Reason |
|--------|------------|--------|
| `0` (zero) | `O` (letter O) | Visual similarity |
| `1` (one) | `l` (lowercase L) | Font-dependent |
| `rn` | `m` | Kerning |
| `cl` | `d` | Low resolution |
| `$` | `S` | Degraded image |

### Layout Preservation Failures

**Multi-column documents:**
- Columns merged into single flow
- Text from different columns interleaved
- Reading order jumps incorrectly

**Tables:**
- Header/body confusion
- Merged cell handling errors
- Spanning cells not recognized

**Forms:**
- Label-value misassociation
- Checkbox state misread
- Handwritten entries missed

### Content Policy Rejections

Some VLMs refuse to process certain documents:

| Document Type | Risk |
|---------------|------|
| Government IDs | Often rejected (GPT-4o) |
| Passports | Often rejected |
| Medical records | Sometimes flagged |
| Financial statements | Usually fine |
| Legal documents | Usually fine |

**Problem:** Rejections are often unpredictable and inconsistent.

### Cost and Latency

| Metric | Traditional OCR | VLM-Based OCR |
|--------|-----------------|---------------|
| Latency per page | <1 second | 5–15 seconds |
| Cost per 1000 pages | Low | 10–100× higher |
| Throughput | High | Limited |

### Debugging Difficulty

**Traditional OCR:**
- Bounding boxes visible
- Character confidence scores
- Intermediate outputs inspectable

**VLM-Based OCR:**
- No intermediate outputs
- No confidence scores (usually)
- "Black box" behavior
- Hard to diagnose systematic errors

---

## 10. VLM vs Traditional OCR: When to Use What

### Comparison Matrix

| Scenario | Traditional OCR | VLM-Based OCR |
|----------|-----------------|---------------|
| High-volume batch processing | ✅ Fast, cheap | ❌ Slow, expensive |
| Simple text extraction | ✅ Sufficient | ❌ Overkill |
| Complex layouts, mixed content | ❌ Struggles | ✅ Excels |
| Structured data extraction | ❌ Needs post-processing | ✅ Native JSON |
| Low-quality/degraded scans | ❌ Accuracy drops | ✅ Context helps |
| Handwritten text | ❌ Weak | ✅ Better |
| Exact character accuracy critical | ✅ Deterministic | ⚠️ May hallucinate |
| Tables with complex structure | ⚠️ Often fails | ✅ Strong |
| Multi-language documents | ⚠️ Needs configuration | ✅ Automatic |
| Forms with checkboxes | ⚠️ Limited | ✅ Good |
| Real-time processing | ✅ Fast enough | ❌ Too slow |
| Air-gapped environment | ✅ Easy to deploy | ⚠️ Needs GPU |

> **Note:** "Better" ≠ "character-perfect." VLMs may understand more context but transcribe less exactly than traditional OCR.

### Decision Factors

**Choose Traditional OCR when:**
- Processing >10,000 pages/day
- Exact character accuracy is mandatory
- Documents are clean and well-structured
- Cost is a primary constraint
- Real-time response required
- Reproducibility is critical

**Choose VLM-Based OCR when:**
- Documents have complex layouts
- Structured output (JSON) is needed
- Context understanding matters
- Documents are degraded or handwritten
- Zero-shot capability is valuable
- Volume is moderate (<1,000 pages/day)

**Choose Hybrid when:**
- Need both speed and intelligence
- High volume with some complex documents
- Cost-sensitive but need structured output

---

## 11. Hybrid Approaches

Pure VLM or pure traditional OCR is often not optimal. Hybrid approaches combine strengths.

### OCR + VLM Validation

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Document   │ →   │ Traditional  │ →   │   VLM        │
│    Image     │     │    OCR       │     │ Validation   │
└──────────────┘     └──────────────┘     └──────────────┘
                            ↓                     ↓
                     Raw text output      Corrected + structured
```

**Workflow:**
1. Traditional OCR extracts text quickly
2. VLM reviews and corrects errors
3. VLM structures output as needed

**Benefits:** Speed of OCR + intelligence of VLM

### OCR → LLM Structuring

```
Document → Tesseract → Raw text → GPT-4 → Structured JSON
```

**Use case:** When you need structured output but VLM vision isn't required

**Cost:** Much cheaper than full VLM (text tokens << image tokens)

### Confidence-Based Routing

```
┌──────────────┐     ┌──────────────┐
│   Document   │ →   │   Classify   │
│    Image     │     │  Complexity  │
└──────────────┘     └──────────────┘
                            ↓
              ┌─────────────┴─────────────┐
              ↓                           ↓
       ┌──────────────┐           ┌──────────────┐
       │    Simple    │           │   Complex    │
       │  → Trad OCR  │           │   → VLM      │
       └──────────────┘           └──────────────┘
```

**Routing criteria:**
- Document type (invoice → OCR, mixed content → VLM)
- Image quality (clean → OCR, degraded → VLM)
- Layout complexity (single column → OCR, multi-column → VLM)

### Ensemble Methods

Multiple models, combined output:

```
Document → [Model A, Model B, Model C] → Voting/Aggregation → Final output
```

**Voting strategies:**
- Majority vote for each character/word
- Confidence-weighted combination
- Cascading (try cheaper first, escalate if uncertain)

---

## 12. Benchmarks and Evaluation

### Key Benchmarks

| Benchmark | Focus | Metrics |
|-----------|-------|---------|
| **OCRBench** | General OCR evaluation | Accuracy, edit distance |
| **DocVQA** | Document question answering | ANLS (Answer Normalized Levenshtein Similarity) |
| **FUNSD** | Form understanding | Entity F1, relation F1 |
| **OmniDocBench** | Comprehensive document parsing | Edit distance, structure accuracy |
| **SROIE** | Receipt extraction | Entity-level accuracy |
| **CORD** | Receipt parsing (more complex) | Field accuracy, table metrics |
| **TextVQA** | Scene text + QA | VQA accuracy |

### Standard Metrics

**Character Error Rate (CER):**
```
CER = (Insertions + Deletions + Substitutions) / Total Characters
```

**Word Error Rate (WER):**
```
WER = (Insertions + Deletions + Substitutions) / Total Words
```

**Edit Distance (Levenshtein):**
- Minimum edits to transform output into ground truth
- Often normalized by length

**JSON Field Accuracy:**
- Percentage of fields correctly extracted
- Exact match or fuzzy match options

### Why Traditional OCR Metrics Break for VLMs

Standard metrics don't fully capture VLM behavior:

**1. Semantic correctness not captured:**
```
Ground truth: "10 Main Street, Suite 100"
OCR output:   "10 Main St., Ste. 100"

CER: High (many character differences)
Semantic accuracy: 100% (same meaning)
```

**2. JSON accuracy ≠ text accuracy:**
```
Text perfectly OCR'd but placed in wrong JSON field
→ Text accuracy: 100%
→ Field accuracy: 0%
```

**3. Prompt sensitivity affects reproducibility:**
- Same model, different prompts → different scores
- Benchmarks may not reflect real-world prompts
- "Prompt-optimal" scores may not transfer

**4. Benchmark contamination concerns:**
- VLMs trained on massive web data
- May have seen benchmark documents
- Scores may not generalize

### Evaluation Recommendations

For production evaluation:

1. **Use your own data** — benchmark on documents you'll actually process
2. **Define task-specific metrics** — what matters for your use case?
3. **Test prompt variations** — find robust prompts
4. **Evaluate failure modes** — not just accuracy, but *types* of errors
5. **Human review sampling** — spot-check a percentage of outputs

---

## 13. Security, Privacy & Compliance

Enterprise deployment requires careful consideration of data handling.

### Data Retention Risks

**API-based VLMs:**
- Documents sent to third-party servers
- May be logged for debugging/improvement
- Retention policies vary by provider

| Provider | Data Policy (check current terms) |
|----------|-----------------------------------|
| OpenAI | API data not used for training (by default) |
| Anthropic | API data not used for training |
| Google | Varies by product/tier |

**Always verify current policies before processing sensitive documents.**

### Model Training Concerns

Questions to ask:
- Will my documents be used to train future models?
- Can I opt out of data collection?
- What anonymization is applied?

### Compliance Considerations

| Regulation | Implications for VLM OCR |
|------------|--------------------------|
| **HIPAA** | Medical documents may require on-premise processing |
| **GDPR** | Data residency requirements, right to deletion |
| **SOC 2** | Audit requirements for data handling |
| **PCI-DSS** | Payment card data handling restrictions |

### On-Premise vs API

| Aspect | Cloud API | Self-Hosted |
|--------|-----------|-------------|
| Data leaves network | Yes | No |
| Compliance control | Limited | Full |
| Setup complexity | Low | High |
| Cost model | Per-request | Infrastructure |
| Model updates | Automatic | Manual |

### Self-Hosting Options

For air-gapped or compliance-sensitive environments:

| Model | Size | GPU Requirement |
|-------|------|-----------------|
| Qwen2.5-VL-7B | 7B | 16GB VRAM |
| Qwen2.5-VL-72B | 72B | 80GB+ VRAM (multi-GPU) |
| DeepSeek-OCR | 3B | 8GB VRAM |
| MiniCPM-V | 3B | 8GB VRAM |
| PaddleOCR-VL | 0.9B | 4GB VRAM |

### Redaction Before Processing

For sensitive documents sent to APIs:

1. **Pre-OCR redaction** — Black out sensitive regions before VLM processing
2. **Field-level masking** — Replace sensitive values in prompts
3. **Post-processing filtering** — Remove PII from outputs

### Content Policy Risks

**Problem:** VLMs may refuse legitimate documents unpredictably.

**Examples:**
- ID verification workflows blocked
- Medical images flagged
- Legal documents with sensitive content

**Mitigation:**
- Test with representative samples before deployment
- Have fallback workflows for rejected documents
- Consider self-hosted models for sensitive document types

---

## 14. Cost and Deployment Considerations

### Cost Factors

**Order of magnitude comparison:**

| Approach | Relative Cost |
|----------|---------------|
| Traditional OCR (Tesseract) | 1× (baseline) |
| Commercial OCR API | 10× |
| VLM API (standard) | 50–100× |
| VLM API (optimized/batch) | 20–50× |
| Self-hosted VLM | Variable (infrastructure) |

**Pricing models:**
- **Per-token:** Input and output tokens (output typically 2–4× more expensive)
- **Per-page:** Fixed cost per document page
- **Per-request:** Fixed cost regardless of content

**Cost optimization:**
- Use smaller models when sufficient
- Batch requests when possible
- Compress images before upload
- Use token-efficient prompts

### Deployment Options

**Cloud APIs:**
- ✅ Lowest setup effort
- ✅ Automatic updates
- ❌ Highest per-unit cost
- ❌ Data leaves your network

**Self-Hosted (On-Premise):**
- ✅ Full data control
- ✅ Lower marginal cost at scale
- ❌ GPU infrastructure required
- ❌ Maintenance burden

**Hybrid:**
- Use APIs for peaks, self-hosted for baseline
- Route by document sensitivity
- Fallback between systems

### Technical Constraints

**Context window limits:**
- Determines max pages per request
- Gemini 2.5 Pro: 1M+ tokens (~hundreds of pages)
- GPT-4o: 128K tokens (~tens of pages)
- Smaller models: Often <32K tokens

**Batch amortization:**
- Grouping requests reduces overhead
- Some APIs offer batch pricing discounts (50%+)
- Trade-off: latency for cost savings

**GPU requirements for self-hosting:**

| Model Size | Minimum VRAM | Recommended |
|------------|--------------|-------------|
| 3B | 8GB | 16GB |
| 7B | 16GB | 24GB |
| 13B | 24GB | 40GB |
| 72B | 80GB+ | Multi-GPU |

**Latency considerations:**
- Real-time: Traditional OCR or small VLMs
- Near-real-time (5–10s): Standard VLM APIs
- Batch (async): Any approach, optimize for cost

---

## 15. Summary and Decision Guide

### Decision Flowchart

```
START: Document OCR Task
          │
          ▼
┌─────────────────────────────────┐
│ Is exact character accuracy     │
│ critical (legal, financial)?    │
└─────────────────────────────────┘
          │
    ┌─────┴─────┐
    ▼           ▼
   YES          NO
    │           │
    ▼           ▼
Traditional   ┌─────────────────────────────────┐
   OCR        │ Is structured output (JSON,     │
              │ tables) needed?                 │
              └─────────────────────────────────┘
                        │
                  ┌─────┴─────┐
                  ▼           ▼
                 YES          NO
                  │           │
                  ▼           ▼
         ┌────────────┐  ┌─────────────────────────────────┐
         │ VLM or     │  │ Is document layout complex      │
         │ Hybrid     │  │ (multi-column, mixed content)?  │
         └────────────┘  └─────────────────────────────────┘
                                    │
                              ┌─────┴─────┐
                              ▼           ▼
                             YES          NO
                              │           │
                              ▼           ▼
                            VLM     Traditional OCR
                                    (sufficient)
```

```
VOLUME CHECK:
          │
          ▼
┌─────────────────────────────────┐
│ Is volume > 10,000 pages/day?   │
└─────────────────────────────────┘
          │
    ┌─────┴─────┐
    ▼           ▼
   YES          NO
    │           │
    ▼           ▼
Traditional   VLM viable
OCR or        (if benefits
Hybrid        apply)
```

```
COMPLIANCE CHECK:
          │
          ▼
┌─────────────────────────────────┐
│ Are there strict privacy/       │
│ compliance requirements?        │
└─────────────────────────────────┘
          │
    ┌─────┴─────┐
    ▼           ▼
   YES          NO
    │           │
    ▼           ▼
Self-hosted   API-based
VLM or        VLM acceptable
Traditional
OCR
```

### Quick Reference

| If you need... | Use... |
|----------------|--------|
| Fast, cheap, high-volume processing | Traditional OCR |
| Structured JSON output | VLM or VLM+OCR hybrid |
| Complex document layouts | VLM |
| Handwritten text | VLM |
| Degraded/low-quality images | VLM |
| 100% reproducible output | Traditional OCR |
| Zero configuration for new formats | VLM |
| On-premise with no GPU | Traditional OCR |
| Compliance-sensitive data | Self-hosted VLM or Traditional OCR |

### Key Takeaways

1. **VLMs excel at understanding; traditional OCR excels at transcription**
   - Different tools for different jobs
   - Not a replacement, but an evolution

2. **Hybrid approaches often optimal for production**
   - Speed of traditional OCR + intelligence of VLM
   - Route by document complexity

3. **Prompt engineering is critical for VLM success**
   - Specific prompts dramatically improve accuracy
   - Schema provision ensures structured output

4. **Always validate outputs — hallucination is real**
   - VLMs can confidently output wrong text
   - Critical fields need verification

5. **Consider the full cost picture**
   - API costs, latency, accuracy, maintenance
   - Cheapest per-page isn't always cheapest overall

6. **Privacy and compliance are non-negotiable**
   - Know where your data goes
   - Self-host when required

---

## Further Reading

- [How OCR Works](02-how-ocr-works.md) — Traditional pipeline deep dive
- [Document vs Scene OCR](04-document-vs-scene-ocr.md) — Domain differences
- [OCR Taxonomy](03-ocr-taxonomy.md) — Classification framework
- [Benchmarks and Metrics](09-benchmarks-and-metrics.md) — Evaluation details
- [Models Overview](../models/) — Individual model documentation

---

*Next: [Preprocessing Best Practices →](06-preprocessing-best-practices.md)*
