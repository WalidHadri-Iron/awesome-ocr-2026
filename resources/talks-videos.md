# OCR Talks & Videos

> Conference talks, tutorial videos, demos, and educational content on OCR and document understanding.

## Conference Talks

### CVPR / ECCV / ICCV

- **GOT-OCR 2.0: Towards OCR-2.0 via a Unified End-to-End Model** (2024)
  StepFun's presentation introducing the OCR-2.0 paradigm and unified vision-language architecture for all OCR tasks. Covers the motivation for replacing multi-stage pipelines with a single VLM.

- **PARSeq: Scene Text Recognition with Permuted Autoregressive Sequence Models** (ECCV 2022)
  Presentation on permutation-based training for robust scene text recognition. Demonstrates how training on multiple decoding orders improves accuracy and enables flexible inference.

- **DBNet++: Real-Time Scene Text Detection with Differentiable Binarization** (CVPR 2022)
  Talk on the differentiable binarization approach that became the standard for text detection. Explains how making the binarization step differentiable enables end-to-end training.

- **ABINet: Autonomous, Bidirectional and Iterative Language Modeling** (CVPR 2021)
  Presentation on decoupling vision and language models in scene text recognition. Shows how iterative language correction improves recognition of occluded or ambiguous text.

- **CRAFT: Character Region Awareness for Text Detection** (CVPR 2019)
  Explains character-level text detection using affinity maps. Demonstrates how detecting individual characters and their relationships enables robust word and line detection.

- **EAST: Efficient and Accurate Scene Text Detection** (CVPR 2017)
  Seminal talk on single-stage text detection. Shows how predicting text geometry directly from a fully convolutional network achieves real-time detection.

### ICDAR (International Conference on Document Analysis and Recognition)

- **ICDAR 2023 Competition Results: Document Analysis and Recognition**
  Overview of competition results across text detection, recognition, table extraction, and document classification tasks. Includes analysis of winning methods and trends.

- **ICDAR 2023: Scene Text Detection and Recognition Challenges**
  Results from ICDAR scene text competitions including robust reading, arbitrary-shaped text, and multi-script recognition challenges.

- **The State of Document AI: From OCR to Understanding** (ICDAR 2023 Keynote)
  Keynote covering the evolution from character recognition to document understanding, including the impact of large language models on document processing.

### NeurIPS / AAAI / ICLR

- **TrOCR: Transformer-Based Optical Character Recognition** (AAAI 2023)
  Microsoft's presentation on combining ViT encoder with GPT-2 decoder for end-to-end OCR. Shows how pre-training on synthetic data enables strong performance with minimal fine-tuning.

- **Nougat: Neural Optical Understanding for Academic Documents** (NeurIPS 2023 Workshop)
  Meta's talk on converting academic PDFs to Markdown using a vision-language approach. Demonstrates handling of complex layouts, equations, and tables.

## Tutorial Videos

### Beginner Tutorials

- **OCR in Python: Complete Guide for Beginners**
  Covers Tesseract installation, basic Python usage with pytesseract, image preprocessing, and handling common issues. Includes practical examples with real documents.

- **PaddleOCR: The Best Free OCR Library**
  Walkthrough of PaddleOCR setup, usage for text detection and recognition, table extraction, and multilingual support. Demonstrates processing real-world documents.

- **Getting Started with Surya OCR**
  Introduction to Surya OCR covering installation, basic usage, layout analysis, and comparison with Tesseract and PaddleOCR on various document types.

- **EasyOCR Tutorial: OCR in 3 Lines of Code**
  Quick-start guide showing EasyOCR's simple API for text extraction from images and documents across 80+ languages.

### Advanced Tutorials

- **Building a Document Processing Pipeline with Python**
  End-to-end tutorial covering document ingestion, preprocessing, OCR with multiple engines, post-processing, and structured output. Includes error handling and quality monitoring.

- **Fine-Tuning TrOCR for Custom Documents**
  Step-by-step guide to preparing training data, configuring fine-tuning, and evaluating custom TrOCR models for domain-specific OCR (historical documents, medical labels, etc.).

- **Table Extraction from PDFs: 4 Approaches Compared**
  Compares rule-based (Camelot/Tabula), ML-based (Azure/Textract), layout-based (PaddleOCR), and VLM-based (Gemini/Claude) table extraction with accuracy analysis.

- **OCR Post-Processing with LLMs**
  Using language models to clean, correct, and structure raw OCR output. Covers spell correction, layout reconstruction, and entity extraction using GPT-4 and Claude.

### Cloud API Tutorials

- **AWS Textract: From Setup to Production**
  Complete walkthrough of AWS Textract including account setup, API usage, form extraction, table parsing, and async processing for multi-page documents.

- **Azure Document Intelligence Studio Walkthrough**
  Tutorial on using the Document Intelligence Studio for OCR, custom model training, and composed models. Covers the web interface and API usage.

- **Google Gemini for Document OCR**
  Using Gemini's vision capabilities for document text extraction, structured extraction with JSON mode, and multi-page PDF processing.

- **Mistral OCR API: Document to Markdown**
  Setting up and using Mistral's dedicated OCR API for converting documents to clean Markdown, with integration into RAG pipelines.

## Demos

### Live Demos and Playgrounds

- **Hugging Face Spaces: OCR Model Collection**
  Interactive demos for GOT-OCR, TrOCR, PaddleOCR, Surya, and other models on Hugging Face Spaces. Upload images and see results instantly.

- **Google AI Studio: Gemini OCR Demo**
  Free playground for testing Gemini's OCR capabilities on documents, images, and PDFs. Supports structured output and multi-page processing.

- **Azure Document Intelligence Studio**
  Microsoft's web-based demo for testing OCR, layout analysis, and prebuilt models (invoice, receipt, ID) with your own documents.

- **PaddleOCR Online Demo**
  Baidu's online demo for testing PaddleOCR's text detection, recognition, and table extraction on uploaded images.

### Video Demos

- **OCR-2.0 vs Traditional OCR: Side-by-Side Comparison**
  Visual comparison of GOT-OCR 2.0 vs Tesseract vs PaddleOCR on various document types showing accuracy differences and processing approach.

- **Real-Time Scene Text Detection with CRAFT + CRNN**
  Live demo of scene text detection and recognition on video streams using CRAFT detection and CRNN recognition.

- **Document Scanning to Structured Data: Full Pipeline Demo**
  End-to-end demo: phone camera capture → edge detection → OCR → structured extraction → database storage.

## See Also

- [Research Papers](papers.md) for academic publications
- [Blog Posts & Articles](blog-posts.md) for written tutorials
- [Communities](communities.md) for discussion forums
