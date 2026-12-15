# Cloud OCR APIs

> Commercial OCR services and APIs from major cloud providers, AI companies, and specialized vendors.

Cloud OCR APIs provide managed document processing without infrastructure management. They range from traditional OCR services (AWS Textract, Azure, Google Vision) to modern VLM-based APIs (Gemini, Claude, GPT-4o) to specialized solutions (Mathpix for math, Baidu for Chinese).

## Services

| Service | Provider | Type | Best For | Pricing (per 1K pages) |
|---------|----------|------|----------|----------------------|
| [AWS Textract](aws-textract.md) | Amazon | Traditional OCR | Forms and tables | $1.50-50 |
| [Azure OCR](azure-ocr.md) | Microsoft | Traditional OCR | Custom models, handwriting | $1.50-24 |
| [Google Vision](google-vision.md) | Google | Traditional OCR | Multi-language, scene text | $1.50-32 |
| [Google Gemini](google-gemini.md) | Google | VLM | Document understanding | ~$1-10 |
| [OpenAI](openai.md) | OpenAI | VLM | Flexible extraction | ~$1-5 |
| [Anthropic Claude](anthropic-claude.md) | Anthropic | VLM | PDF processing, reasoning | ~$2-30 |
| [Mistral OCR](mistral-ocr.md) | Mistral AI | Dedicated OCR | RAG pipelines, markdown | ~$1 |
| [ABBYY](abbyy.md) | ABBYY | Traditional OCR | Enterprise, on-premises | Custom |
| [Mathpix](mathpix.md) | Mathpix | Specialized | Math and science, LaTeX | ~$10 |
| [Apple Vision](apple-vision.md) | Apple | On-device | Privacy, offline, iOS/macOS | Free |
| [Baidu OCR](baidu-ocr.md) | Baidu | Traditional OCR | Chinese documents | ~$0.50-2 |
| [Nanonets](nanonets.md) | Nanonets | IDP Platform | Automated pipelines | $499/mo+ |
| [Blue Wolf Labs (Tsuki, Hoshi)](https://bluewolflabs.ai) | Blue Wolf Labs | VLM (API + open weights) | Documents, scans and phone photos to Markdown, tables, JSON | $5 (Hoshi) / $15 (Tsuki) |

## Choosing a Cloud OCR API

### By Use Case

| Use Case | Recommended | Why |
|----------|-------------|-----|
| **Simple text extraction** | [Google Vision](google-vision.md), [Mistral OCR](mistral-ocr.md) | Low cost, fast, good accuracy |
| **Form/table extraction** | [AWS Textract](aws-textract.md), [Azure OCR](azure-ocr.md) | Purpose-built for structured docs |
| **Document understanding** | [Google Gemini](google-gemini.md), [Anthropic Claude](anthropic-claude.md) | VLM reasoning + OCR |
| **Handwriting** | [Azure OCR](azure-ocr.md) | Best handwriting recognition |
| **Math/science** | [Mathpix](mathpix.md) | Specialized LaTeX conversion |
| **Chinese documents** | [Baidu OCR](baidu-ocr.md) | Optimized for Chinese |
| **On-premises** | [ABBYY](abbyy.md), [Azure OCR](azure-ocr.md) | Air-gapped deployment |
| **Privacy/offline** | [Apple Vision](apple-vision.md) | Fully on-device |
| **RAG pipelines** | [Mistral OCR](mistral-ocr.md) | Clean markdown output |
| **Automated workflows** | [Nanonets](nanonets.md) | End-to-end IDP |

### By Budget

| Budget | Options |
|--------|---------|
| **Free** | [Apple Vision](apple-vision.md) (on-device), [Baidu OCR](baidu-ocr.md) (50K/day free), [Google Vision](google-vision.md) (1K/month free) |
| **Low ($1-5/1K pages)** | [Mistral OCR](mistral-ocr.md), [Google Gemini](google-gemini.md) Flash, [Baidu OCR](baidu-ocr.md) |
| **Medium ($5-15/1K pages)** | [AWS Textract](aws-textract.md), [Azure OCR](azure-ocr.md), [Mathpix](mathpix.md) |
| **Enterprise** | [ABBYY](abbyy.md), [Azure OCR](azure-ocr.md) custom, [Nanonets](nanonets.md) |

## See Also

- [Best for Documents](../../comparisons/best-for-documents.md) for detailed document OCR comparison
- [Best Low Cost](../../comparisons/best-low-cost.md) for budget OCR solutions
- [Open Source vs API](../../comparisons/open-source-vs-api.md) for deployment model comparison
- [VLM-Based Models](../vlm-based/general-purpose/overview.md) for self-hosted VLM alternatives
