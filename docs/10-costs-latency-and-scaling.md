# Costs, Latency, and Scaling

Deploying OCR in production requires balancing accuracy, speed, and cost. This document covers pricing models, latency optimization, and strategies for scaling from hundreds to millions of pages.

---

## Cost Models

### Cloud API Pricing (2025)

Major cloud providers charge per page or per request:

| Provider | Basic OCR | Tables/Forms | Volume Discount |
|----------|-----------|--------------|-----------------|
| **AWS Textract** | $1.50/1K pages | $15-65/1K pages | ~60% at 1M+ pages |
| **Google Document AI** | $1.50/1K pages | $30-45/1K pages | ~60% at 1M+ pages |
| **Azure Document Intelligence** | $1.50/1K pages | $10-50/1K pages | Custom pricing |
| **Mistral OCR 3** | $2/1K pages | $2/1K pages | $1/1K batch |

**Cost at scale:**

| Monthly Volume | Basic OCR Cost | With Tables/Forms |
|----------------|----------------|-------------------|
| 10,000 pages | $15 | $150-650 |
| 100,000 pages | $150 | $1,500-6,500 |
| 1,000,000 pages | $900-1,500 | $10,000-50,000 |
| 10,000,000 pages | $6,000-9,000 | $100,000-500,000 |

### Self-Hosted Costs

Running OCR on your own infrastructure shifts costs from per-page to compute time:

**GPU Infrastructure Costs (2025):**

| GPU | Cloud Hourly | Pages/Hour | Cost per 1K Pages |
|-----|--------------|------------|-------------------|
| NVIDIA A100 40GB | $2-4/hr | 8,000-12,000 | $0.08-0.25 |
| NVIDIA H100 80GB | $4-8/hr | 15,000-25,000 | $0.16-0.32 |
| NVIDIA RTX 4090 | $1-2/hr | 5,000-8,000 | $0.12-0.25 |
| NVIDIA L40S | $1.50-3/hr | 6,000-10,000 | $0.15-0.30 |

**Cost comparison at 10M pages/month:**

| Approach | Monthly Cost | Notes |
|----------|--------------|-------|
| Cloud API (basic) | $6,000-15,000 | No infrastructure management |
| Cloud API (tables) | $100,000-500,000 | Full extraction features |
| Self-hosted A100 | $800-2,000 | Requires ML ops expertise |
| Self-hosted H100 | $1,500-3,000 | Highest throughput |

**Self-hosted cost breakdown:**

Monthly cost for 10M pages on A100 includes GPU compute (~$800 for 1,000 hours at spot pricing), storage (~$100), and network (~$50), totaling approximately $1,000 plus engineering time. Breakeven versus cloud APIs occurs at roughly 50,000 pages/month for basic OCR or 5,000 pages/month when using tables/forms extraction.

### Open-Source Model Costs

Processing cost per million pages on H100 (2025 benchmarks):

| Model | Cost/1M Pages | Throughput | Notes |
|-------|---------------|------------|-------|
| LightOn OCR | $141 | Highest | Smallest model |
| PaddleOCR-VL | $186 | Very High | Best multilingual |
| DeepSeek-OCR | $297 | High | Best compression |
| olmOCR 2 | $420 | Medium-High | Best accuracy |
| Chandra | $485 | Medium | Good all-rounder |
| Nanonets OCR 2 | $697 | Medium | Best structure |

---

## Latency Benchmarks

### Single-Page Latency

Time to process one page (p50 latency):

| System | Clean PDF | Complex Table | Handwriting |
|--------|-----------|---------------|-------------|
| **Tesseract** (CPU) | 200-500ms | 500-1000ms | 300-600ms |
| **PaddleOCR** (GPU) | 50-100ms | 100-200ms | 80-150ms |
| **EasyOCR** (GPU) | 100-200ms | 200-400ms | 150-300ms |
| **Chandra** (A100) | 90ms | 120ms | 150ms |
| **Chandra** (4090) | 120ms | 150ms | 200ms |
| **DeepSeek-OCR** (A100) | 150-200ms | 200-300ms | 250-400ms |
| **olmOCR 2** (A100) | 200-300ms | 300-500ms | 400-600ms |
| **Cloud APIs** | 500-2000ms | 1000-3000ms | 1000-2500ms |

**Latency components:**

Total latency equals network time plus preprocessing plus inference plus postprocessing. For cloud APIs, this breaks down to network round-trip (100-500ms), queue wait (0-1000ms), inference (200-500ms), and response serialization (50-100ms). For self-hosted systems, the breakdown is image loading (10-50ms), preprocessing (20-100ms), model inference (50-300ms), and output formatting (10-50ms).

### Throughput Benchmarks

Pages per second at different batch sizes:

| Model | Batch 1 | Batch 8 | Batch 16 | Batch 32 |
|-------|---------|---------|----------|----------|
| **Chandra** (A100) | 11 | 15 | 17 | 18 |
| **DeepSeek-OCR** (A100) | 5 | 12 | 18 | 22 |
| **olmOCR 2** (A100) | 4 | 10 | 14 | 16 |
| **PaddleOCR-VL** (A100) | 8 | 18 | 24 | 28 |

**Daily throughput on single A100:**

| Model | Pages/Day | Notes |
|-------|-----------|-------|
| DeepSeek-OCR | 200,000+ | With batching |
| Chandra | 150,000+ | FP16 mode |
| olmOCR 2 | 120,000+ | With retries |
| PaddleOCR-VL | 180,000+ | Multilingual |

### Latency Optimization Techniques

**1. Batch Processing**

Processing documents one at a time is inefficient (e.g., 200ms each). Batch processing groups multiple pages together, reducing per-page latency significantly (e.g., 80ms per page with batch size 16). The optimal batch size depends on available GPU memory and document complexity.

**2. Resolution Optimization**

| DPI | Quality | Speed | Use Case |
|-----|---------|-------|----------|
| 100 | Low | Fastest | Preview/triage |
| 150 | Medium | Fast | Standard docs |
| 200 | Good | Medium | Default recommendation |
| 300 | High | Slow | Archival quality |
| 400+ | Very High | Very Slow | Fine print, legal |

**3. Async Processing**

Use asynchronous processing with thread pools to process multiple documents concurrently. This keeps the GPU fully utilized while handling I/O operations in parallel.

**4. Caching**

Cache OCR results by document hash to avoid reprocessing identical documents. Use a two-tier cache: in-memory (LRU) for hot documents and persistent storage (Redis) for longer-term caching with TTL expiration.

---

## Scaling Strategies

### Horizontal Scaling

**Multi-GPU Setup:**

Use distributed computing frameworks like Ray Serve to deploy OCR models across multiple GPUs. Each GPU runs an independent replica of the model, with a load balancer distributing requests.

**Scaling characteristics:**

| GPUs | Throughput Multiplier | Efficiency |
|------|----------------------|------------|
| 1 | 1.0x | 100% |
| 2 | 1.7-1.9x | 85-95% |
| 4 | 3.2-3.6x | 80-90% |
| 8 | 5.5-7.0x | 70-88% |

Efficiency drops due to:
- I/O bottlenecks
- Load balancing overhead
- Memory bandwidth contention

### Queue-Based Architecture

A typical queue-based OCR architecture consists of:

1. **Upload Service**: Receives documents from clients
2. **Message Queue**: Redis or AWS SQS to buffer jobs
3. **Worker Pool**: GPU workers that pull from the queue
4. **Storage**: S3 or similar for input/output files
5. **Results Store**: Database for OCR results
6. **Client Interface**: API for retrieving results

This architecture decouples ingestion from processing, allowing the system to handle burst traffic gracefully.

### Auto-Scaling

**Kubernetes HPA for OCR:**

Configure Horizontal Pod Autoscaler to scale OCR workers based on queue depth. Set minimum replicas to 1, maximum to 10, and scale up when queue length exceeds 100 jobs per worker. This ensures capacity matches demand while controlling costs.

**Serverless for burst workloads:**

For unpredictable workloads, use serverless functions (AWS Lambda, Google Cloud Functions) triggered by queue messages. The function downloads the document from storage, processes it with a lightweight OCR model or API call, and stores the result. You pay only for actual processing time.

### Large-Scale Architecture

**Processing 33M pages/day (DeepSeek-OCR reference):**

Infrastructure requirements:
- 20 nodes × 8 A100 GPUs = 160 GPUs total
- NVLink interconnect within nodes
- 100Gbps network between nodes
- Distributed storage (parallel file system)

Pipeline stages:
- Ingestion: 400 pages/second sustained
- Preprocessing: Parallel image normalization
- Inference: Pipeline parallelism across GPUs
- Postprocessing: Async result formatting
- Storage: Partitioned by date/source

**Cost at scale:**

| Scale | Infrastructure | Monthly Cost | Cost/Page |
|-------|----------------|--------------|-----------|
| 1M pages/month | 1 A100 | $800 | $0.0008 |
| 10M pages/month | 4 A100s | $3,200 | $0.00032 |
| 100M pages/month | 20 A100s | $16,000 | $0.00016 |
| 1B pages/month | 160 A100s | $130,000 | $0.00013 |

---

## Performance Optimization

### GPU Memory Management

**VRAM requirements by model:**

| Model | FP32 | FP16 | INT8 | Min VRAM |
|-------|------|------|------|----------|
| Tesseract | N/A | N/A | N/A | CPU only |
| PaddleOCR | 4GB | 2GB | 1.5GB | 4GB |
| Chandra (8B) | 32GB | 16GB | 8GB | 8GB |
| DeepSeek-OCR (3B) | 12GB | 6GB | 4GB | 6GB |
| olmOCR 2 (7B) | 28GB | 14GB | 8GB | 12GB |

**Quantization impact:**

INT8 quantization reduces VRAM by approximately 35% with minimal accuracy loss. For example, Chandra in FP16 mode uses 8.6GB VRAM with 97.1% word accuracy, while INT8 mode uses only 5.6GB VRAM with 96.8% word accuracy (just 0.3% drop). Most inference frameworks support automatic quantization during model loading.

### Batching Strategies

**Static batching:** Fixed batch size (e.g., 16) for all documents. Simple to implement but may waste resources on small batches or run out of memory on complex documents.

**Dynamic batching:** Adjust batch size based on document complexity. Large images (>2M pixels) use batch size 4, medium images use batch size 8, and small images use batch size 16.

**Continuous batching:** Used by inference servers like vLLM. New requests can join a batch mid-processing, maximizing GPU utilization. The server manages a token budget and dynamically adds requests as capacity becomes available.

### Preprocessing Pipeline

An optimized preprocessing pipeline for OCR includes:

1. **Resize to target DPI**: Scale image to 200 DPI (default recommendation)
2. **Convert to grayscale**: Faster processing, smaller memory footprint
3. **Deskew**: Detect and correct rotation if angle exceeds 0.5 degrees
4. **Binarize**: Apply Otsu thresholding for clean text separation
5. **Denoise**: Remove noise artifacts that could confuse OCR

Each step adds 10-50ms but significantly improves accuracy on degraded documents.

---

## Cost Optimization Strategies

### 1. Tiered Processing

Route documents based on complexity to optimize cost:

- **Simple documents** (clean scans, standard forms): Use fast, cheap models like Tesseract (~$0.001/page)
- **Medium complexity** (mixed layouts, some tables): Use balanced models like PaddleOCR (~$0.01/page)
- **Complex documents** (dense tables, handwriting, degraded scans): Use high-accuracy models like DeepSeek-OCR (~$0.03/page)

Implement a lightweight classifier to route documents automatically, or use heuristics based on file metadata and initial scan quality.

### 2. Caching and Deduplication

Implement multi-level caching:

1. **Exact duplicate detection**: Hash each document and check cache before processing. Identical documents return cached results instantly (free).

2. **Template matching**: Identify document templates (invoices from same vendor, standardized forms). For known templates, extract only the variable fields instead of full OCR (80% cost reduction).

3. **Result caching**: Store OCR results with TTL (e.g., 24 hours) for documents that might be reprocessed.

### 3. Off-Peak Processing

Schedule batch jobs during off-peak hours (2 AM - 6 AM) when spot instance prices are lowest. Use tiered processing:

- **Real-time tier** (9 AM - 5 PM): On-demand instances for SLA-bound requests
- **Standard batch** (evenings): Mixed spot/on-demand for next-day delivery
- **Cheap batch** (overnight): 100% spot instances for non-urgent processing

### 4. Spot Instance Usage

AWS Spot Instances offer 60-90% cost savings over on-demand pricing. For batch OCR workloads:

- Set maximum spot price (e.g., $10/hr vs $32/hr on-demand for p4d.24xlarge)
- Use persistent spot requests for long-running jobs
- Implement checkpoint/restart logic to handle interruptions
- Save processing state and requeue unfinished jobs on termination notice

---

## Monitoring and Observability

### Key Metrics

Track these metrics for OCR system health:

**Throughput metrics:**
- Pages processed (total, by model, by status)
- Pages per minute/hour/day

**Latency metrics:**
- Processing time histogram (p50, p95, p99)
- Breakdown by model and document type

**Resource metrics:**
- GPU utilization percentage
- Memory usage
- Queue depth

**Quality metrics:**
- Confidence score distribution
- Error/retry rates

### Dashboard Essentials

An OCR system dashboard should display:

**Throughput panel:** Pages/minute (current), pages/hour (rolling), pages/day (cumulative)

**Latency panel:** p50, p95, p99 latency; breakdown by document type and model

**Quality panel:** Confidence score distribution, error rate, retry rate

**Resources panel:** GPU utilization, memory usage, queue depth

**Costs panel:** Cost per page (rolling average), daily/monthly spend, cost breakdown by document type

---

## Decision Framework

### When to Use Cloud APIs

✅ **Good fit:**
- < 50,000 pages/month
- Variable/unpredictable volume
- No ML engineering resources
- Need SLA guarantees
- Regulatory compliance requirements

❌ **Poor fit:**
- > 500,000 pages/month
- Need tables/forms extraction at scale
- Latency-sensitive applications
- Custom model requirements

### When to Self-Host

✅ **Good fit:**
- > 100,000 pages/month
- Predictable, steady volume
- Have ML engineering capacity
- Need customization
- Data privacy requirements

❌ **Poor fit:**
- Highly variable demand
- Limited technical resources
- Need enterprise SLAs
- Compliance requirements (SOC2, HIPAA)

### Quick Reference

| Scenario | Recommendation | Est. Cost |
|----------|----------------|-----------|
| Startup MVP | Cloud API | $50-200/mo |
| SMB (100K pages/mo) | Cloud API or light self-host | $150-500/mo |
| Enterprise (1M pages/mo) | Self-hosted | $1,000-3,000/mo |
| High-volume (10M+ pages/mo) | Self-hosted cluster | $5,000-15,000/mo |

---

## References

### Pricing Pages
- **AWS Textract**: https://aws.amazon.com/textract/pricing/
- **Google Document AI**: https://cloud.google.com/document-ai/pricing
- **Azure Document Intelligence**: https://azure.microsoft.com/pricing/details/ai-document-intelligence/
- **Mistral OCR**: https://mistral.ai/products/

### Benchmarks
- **E2E Networks OCR Guide**: https://www.e2enetworks.com/blog/complete-guide-open-source-ocr-models-2025
- **Chandra Benchmarks**: https://skywork.ai/blog/sheets/chandra-ocr-benchmark/
- **DeepSeek-OCR Paper**: https://arxiv.org/abs/2510.18234

### Tools
- **vLLM**: https://github.com/vllm-project/vllm
- **Ray Serve**: https://docs.ray.io/en/latest/serve/
- **olmOCR Toolkit**: https://github.com/allenai/olmocr