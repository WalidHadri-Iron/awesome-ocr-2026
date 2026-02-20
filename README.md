# Awesome OCR 2026 [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A comprehensive, up-to-date guide to OCR in the VLM era — models, benchmarks, deployment patterns, and practical decision guides.

---

## Live Leaderboards

Current model rankings — check these first to see what's state-of-the-art before choosing a model.

| Benchmark | What it measures | Leaderboard |
|---|---|---|
| **OCRBench v2** | VLM OCR across 10 capabilities (text rec, scene, doc, tables, math) | [HF Space ↗](https://huggingface.co/spaces/ling99/OCRBench-v2-leaderboard) |
| **OCRBench v1** | Original VLM OCR evaluation, widely cited | [HF Space ↗](https://huggingface.co/spaces/echo840/ocrbench-leaderboard) |
| **olmOCR-Bench** | PDF parsing quality via 7k unit tests (tables, math, layout) | [HF Dataset + scores ↗](https://huggingface.co/datasets/allenai/olmOCR-bench) |
| **OmniDocBench** | Diverse PDF parsing — 9 doc types, layout + formula + handwriting | [HF Dataset ↗](https://huggingface.co/datasets/opendatalab/OmniDocBench) |
| **DocVQA** | Document visual question answering (ANLS metric) | [Papers with Code ↗](https://paperswithcode.com/sota/visual-question-answering-on-docvqa-test) |
| **ICDAR 2015** | Scene text detection in natural images | [Papers with Code ↗](https://paperswithcode.com/sota/scene-text-detection-on-icdar-2015) |
| **ICDAR 2013** | Focused (clean) scene text detection | [Papers with Code ↗](https://paperswithcode.com/sota/scene-text-detection-on-icdar-2013) |

> In-depth analysis and local rankings: [benchmarks-and-evaluation/leaderboards/](benchmarks-and-evaluation/leaderboards/)

---

## What is OCR Today?

OCR (Optical Character Recognition) has gone through three distinct eras. Understanding which era a tool belongs to is the first step to choosing the right one.

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Era 1 — Classical (1960s–2010s)
  ─────────────────────────────────────────────────────────────────
  Image → Binarize → Segment → Feature Engineering → Rule Engine → Text
  Tools: Tesseract v3, ABBYY classic, OCRAD, OmniPage
  Good for: clean scans of typed text, legacy pipelines

  Era 2 — Deep Learning (2012–2022)
  ─────────────────────────────────────────────────────────────────
  Image → CNN → LSTM → CTC Decoder → Text
  Tools: EasyOCR, PaddleOCR, Tesseract v5, TrOCR, Surya
  Good for: scene text, multilingual docs, handwriting

  Era 3 — VLM (2023–present)   ◄ Where most new work happens
  ─────────────────────────────────────────────────────────────────
  Document → Vision Encoder ──► Language Model → Text + Structure
                             └──► Layout + Tables + Fields
  Tools: GOT-OCR, Nanonets-OCR, Mistral OCR, Claude, GPT-4o, Qwen-VL
  Good for: complex documents, tables, forms, mixed content

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## How to Choose

Answer three questions to narrow down your options:

### Step 1 — What content are you processing?

```mermaid
flowchart TD
    A([Start]) --> B{Content type?}

    B -->|"Documents<br/>PDFs · scans · forms"| C{"Need structure?<br/>Tables · fields · layout"}
    B -->|"Scene text<br/>Photos · signs · labels"| G{Deployment?}
    B -->|Handwriting| J{Type?}
    B -->|"Math · code<br/>specialised content"| M([Mathpix · Specialized VLMs])

    C -->|Yes| D(["VLM-based<br/>GOT-OCR · Nanonets · Mistral OCR<br/>Claude · GPT-4o"])
    C -->|"No — plain text only"| E{Constraints?}

    E -->|"Privacy / cost<br/>self-hosted"| F(["Open source<br/>Surya · Tesseract · EasyOCR<br/>DocTR · PaddleOCR"])
    E -->|"Max accuracy<br/>cloud OK"| DA(["Cloud API<br/>AWS Textract · Azure · Google Vision"])

    G -->|"Real-time · mobile"| H(["On-device<br/>Apple Vision · ML Kit<br/>TFLite models"])
    G -->|"Batch / server"| I(["CRAFT + PARSeq<br/>DBNet + CRNN · PaddleOCR"])

    J -->|"Modern cursive"| K(["VLM · HTR-Flor<br/>TrOCR · EasyOCR"])
    J -->|"Historical manuscripts"| L(["Kraken · Calamari<br/>specialised HTR"])
```

### Step 2 — What are your constraints?

| Constraint | Recommended path |
|---|---|
| **Privacy / on-prem required** | Open-source self-hosted: Surya, Tesseract, PaddleOCR, EasyOCR, DocTR |
| **Tight budget (< $0.001/page)** | Open-source models or batch cloud tiers |
| **Highest possible accuracy** | VLM-based APIs (Mistral OCR, Nanonets, Claude, GPT-4o) |
| **Low latency (< 500ms)** | Edge models or fast cloud APIs (Google Vision, Apple Vision) |
| **Many languages (> 50)** | EasyOCR (80+), PaddleOCR, multilingual VLMs |
| **Tables & structured data** | AWS Textract (AnalyzeDocument), GOT-OCR, Nanonets, Mistral OCR |
| **Handwriting at scale** | TrOCR, HTR-Flor, or VLM-based (Claude, GPT-4o) |

### Step 3 — Open source or cloud API?

```
Open source                         Cloud API
────────────────────                ─────────────────────────
✓ No per-page cost                  ✓ No infra to manage
✓ Data stays on-premise             ✓ State-of-the-art accuracy
✓ Fully customisable                ✓ Scales instantly
✗ You own the infra & ops           ✗ Cost grows with volume
✗ Accuracy gap on hard docs         ✗ Data leaves your network

Hybrid: use open source for simple pages, cloud API for hard ones.
→ See comparisons/open-source-vs-api.md
```

---

## Repository Structure

```
awesome-ocr-2026/
│
├── docs/                          ← Start here if you're new to OCR
│   ├── 01-history-of-ocr.md
│   ├── 02-how-ocr-works.md
│   ├── 03-ocr-taxonomy.md
│   ├── 04-document-vs-scene-ocr.md
│   ├── 05-vlm-and-multimodal-ocr.md     ← The paradigm shift explained
│   ├── 06-layout-structure-and-kie.md   ← Tables, forms, KIE
│   ├── 07-handwriting-ocr.md
│   ├── 08-multilingual-ocr.md
│   ├── 09-benchmarks-and-metrics.md
│   ├── 10-costs-latency-and-scaling.md
│   ├── 11-failure-modes-and-evaluation.md
│   └── 12-future-of-ocr.md
│
├── models/
│   ├── pre-deep-learning/         ← Classical & statistical methods
│   │   ├── template-matching/
│   │   ├── feature-based/         (Tesseract v1-v3, Cuneiform)
│   │   ├── statistical-sequence/  (HMM, FSM-based)
│   │   ├── classical-handwriting/
│   │   ├── layout-analysis/       (XY-Cut, Voronoi, Docstrum)
│   │   └── commercial-systems/    (ABBYY classic, OmniPage)
│   │
│   ├── deep-learning/             ← Neural network models
│   │   ├── cnn-lstm-ctc/          (EasyOCR, Tesseract v5, Kraken)
│   │   ├── cnn-attention/         (PaddleOCR, DocTR, MMOCR)
│   │   ├── transformer-based/     (TrOCR, SVTR, MGP-STR)
│   │   ├── end-to-end/            (Surya, PPOCRv4-v5)
│   │   └── handwriting/           (HTR-Flor, SimpleTR)
│   │
│   ├── scene-text/                ← Text in natural images
│   │   ├── detection/             (CRAFT, DBNet, EAST, PSENet)
│   │   ├── recognition/           (CRNN, ASTER, ABINet, PARSeq)
│   │   └── end-to-end/            (FOTS, Mask TextSpotter)
│   │
│   ├── vlm-based/                 ← The current frontier
│   │   ├── general-purpose/       (InternVL, Qwen-VL, MiniCPM-O)
│   │   └── ocr-specialised/       (GOT-OCR, Nanonets, OlmOCR,
│   │                               DeepSeek-OCR, Mistral OCR,
│   │                               PaddleOCR-VL, Ocean-OCR)
│   │
│   └── cloud-apis/                ← Managed services
│       ├── aws-textract.md
│       ├── azure-ocr.md
│       ├── google-vision.md
│       ├── mistral-ocr.md
│       ├── anthropic-claude.md
│       ├── openai.md
│       ├── google-gemini.md
│       ├── mathpix.md
│       ├── nanonets.md
│       ├── abbyy.md
│       ├── apple-vision.md
│       └── baidu-ocr.md
│
├── benchmarks-and-evaluation/
│   ├── metrics/                   (CER, WER, ANLS, TEDS, F1)
│   ├── document-benchmarks/
│   ├── scene-text-benchmarks/
│   ├── vlm-benchmarks/
│   └── leaderboards/
│
├── use-cases/                     ← Implementation guides
│   ├── document-ocr.md
│   ├── invoice-extraction.md
│   ├── id-document-ocr.md
│   ├── scene-text-and-mobile.md
│   ├── ocr-to-rag.md
│   └── hybrid-and-ensemble-ocr.md
│
├── comparisons/                   ← Side-by-side decision guides
│   ├── best-for-documents.md
│   ├── best-for-scenes.md
│   ├── best-for-handwriting.md
│   ├── best-for-multilingual.md
│   ├── best-low-cost.md
│   └── open-source-vs-api.md
│
├── deployment/                    ← Production guides
│   ├── self-hosting.md            (Docker, Kubernetes, queues)
│   ├── cloud-deployment.md        (AWS, Azure, GCP)
│   ├── edge-and-mobile.md         (iOS, Android, embedded)
│   ├── batch-vs-streaming.md
│   └── monitoring-and-quality.md
│
└── resources/
    ├── papers.md
    ├── blog-posts.md
    ├── talks-and-videos.md
    └── communities.md
```

---

## Quick Navigation by Goal

| I want to… | Start here |
|---|---|
| Understand OCR from scratch | [docs/02-how-ocr-works.md](docs/02-how-ocr-works.md) |
| Understand the VLM shift | [docs/05-vlm-and-multimodal-ocr.md](docs/05-vlm-and-multimodal-ocr.md) |
| Extract tables and forms | [docs/06-layout-structure-and-kie.md](docs/06-layout-structure-and-kie.md) |
| Compare all models quickly | [comparisons/](comparisons/) |
| Pick a cloud API | [models/cloud-apis/](models/cloud-apis/) |
| Process invoices | [use-cases/invoice-extraction.md](use-cases/invoice-extraction.md) |
| Deploy to production | [deployment/](deployment/) |
| Evaluate OCR quality | [benchmarks-and-evaluation/](benchmarks-and-evaluation/) |
| Feed OCR into an LLM pipeline | [use-cases/ocr-to-rag.md](use-cases/ocr-to-rag.md) |
| See model rankings | [benchmarks-and-evaluation/leaderboards/](benchmarks-and-evaluation/leaderboards/) |

---

## The Model Landscape at a Glance

```
Accuracy on hard documents
        ▲
  High  │  ┌──────────────────────────────────────────────┐
        │  │  VLM-based (OCR-specialised)                 │
        │  │  GOT-OCR · Nanonets · Mistral OCR            │
        │  │  OlmOCR · DeepSeek-OCR · PaddleOCR-VL       │
        │  ├──────────────────────────────────────────────┤
        │  │  General-purpose VLMs                        │
        │  │  Claude · GPT-4o · Gemini · Qwen-VL          │
        │  ├──────────────────────────────────────────────┤
        │  │  Modern deep learning                        │
        │  │  Surya · PaddleOCR · TrOCR · DocTR           │
        │  ├──────────────────────────────────────────────┤
        │  │  Classic deep learning                       │
        │  │  EasyOCR · Tesseract v5 · Kraken             │
        │  ├──────────────────────────────────────────────┤
  Low   │  │  Classical / pre-DL                          │
        │  │  Tesseract v3 · OCRAD · GOCR                 │
        │  └──────────────────────────────────────────────┘
        └──────────────────────────────────────────────────►
              Low cost / fast                   High cost / slow
```

---

## Contents

### [docs/](docs/) — Concepts & Learning Path

1. [History of OCR](docs/01-history-of-ocr.md)
2. [How OCR Works](docs/02-how-ocr-works.md)
3. [OCR Taxonomy](docs/03-ocr-taxonomy.md)
4. [Document vs Scene OCR](docs/04-document-vs-scene-ocr.md)
5. [VLMs and Multimodal OCR](docs/05-vlm-and-multimodal-ocr.md)
6. [Layout, Structure & KIE](docs/06-layout-structure-and-kie.md)
7. [Handwriting OCR](docs/07-handwriting-ocr.md)
8. [Multilingual OCR](docs/08-multilingual-ocr.md)
9. [Benchmarks & Metrics](docs/09-benchmarks-and-metrics.md)
10. [Costs, Latency & Scaling](docs/10-costs-latency-and-scaling.md)
11. [Failure Modes & Evaluation](docs/11-failure-modes-and-evaluation.md)
12. [Future of OCR](docs/12-future-of-ocr.md)

### [models/](models/) — Model Reference

- **[Pre-deep learning](models/pre-deep-learning/)** — Classical, statistical, commercial
- **[Deep learning](models/deep-learning/)** — CNN-LSTM-CTC, attention, transformer, end-to-end
- **[Scene text](models/scene-text/)** — Detection, recognition, end-to-end
- **[VLM-based](models/vlm-based/)** — General-purpose and OCR-specialised VLMs
- **[Cloud APIs](models/cloud-apis/)** — AWS, Azure, Google, OpenAI, Anthropic, Mistral, ABBYY, Mathpix, Baidu, Apple

### [benchmarks-and-evaluation/](benchmarks-and-evaluation/) — Measuring Quality

- [Metrics](benchmarks-and-evaluation/metrics/) — CER, WER, ANLS, TEDS, F1, Edit Distance
- [Document benchmarks](benchmarks-and-evaluation/document-benchmarks/)
- [Scene text benchmarks](benchmarks-and-evaluation/scene-text-benchmarks/)
- [VLM benchmarks](benchmarks-and-evaluation/vlm-benchmarks/)
- [Leaderboards](benchmarks-and-evaluation/leaderboards/)

### [use-cases/](use-cases/) — Implementation Guides

- [Document OCR](use-cases/document-ocr.md)
- [Invoice Extraction](use-cases/invoice-extraction.md)
- [ID Document OCR](use-cases/id-document-ocr.md)
- [Scene Text & Mobile](use-cases/scene-text-and-mobile.md)
- [OCR to RAG](use-cases/ocr-to-rag.md)
- [Hybrid & Ensemble OCR](use-cases/hybrid-and-ensemble-ocr.md)

### [comparisons/](comparisons/) — Decision Guides

- [Best for Documents](comparisons/best-for-documents.md)
- [Best for Scenes](comparisons/best-for-scenes.md)
- [Best for Handwriting](comparisons/best-for-handwriting.md)
- [Best for Multilingual](comparisons/best-for-multilingual.md)
- [Best Low Cost](comparisons/best-low-cost.md)
- [Open Source vs API](comparisons/open-source-vs-api.md)

### [deployment/](deployment/) — Production Patterns

- [Self-Hosting](deployment/self-hosting.md) — Docker, Kubernetes, queues
- [Cloud Deployment](deployment/cloud-deployment.md) — AWS, Azure, GCP
- [Edge & Mobile](deployment/edge-and-mobile.md) — iOS, Android, embedded
- [Batch vs Streaming](deployment/batch-vs-streaming.md)
- [Monitoring & Quality](deployment/monitoring-and-quality.md)

### [resources/](resources/) — Community & Research

- [Papers](resources/papers.md)
- [Blog Posts](resources/blog-posts.md)
- [Talks & Videos](resources/talks-and-videos.md)
- [Communities](resources/communities.md)

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). PRs welcome for new models, benchmarks, use cases, and corrections.

## License

[MIT](LICENSE)
