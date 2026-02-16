# Batch vs Streaming OCR

> Choosing between batch processing and streaming pipelines for OCR workloads based on latency, throughput, and cost requirements.

## Overview

OCR workloads fall into two processing patterns: **batch** (process large collections of documents on a schedule or trigger) and **streaming** (process documents as they arrive in real-time). The choice fundamentally shapes your architecture, cost structure, and user experience.

Batch processing optimizes for throughput and cost: queue documents, process in bulk during off-peak hours, and use GPU batching for efficiency. Streaming optimizes for latency: process each document immediately upon arrival, return results in seconds, and maintain always-on infrastructure.

Most production OCR systems use a hybrid: streaming for urgent documents with SLA requirements, batch for bulk ingestion and reprocessing.

| Factor | Batch | Streaming | Hybrid |
|--------|-------|-----------|--------|
| **Latency** | Minutes to hours | Seconds | Seconds (urgent), minutes (bulk) |
| **Throughput** | Very high | Moderate | High |
| **Cost efficiency** | Best (GPU batching) | Worst (always-on) | Good |
| **Complexity** | Simple | Moderate | Higher |
| **Use case** | Archive digitization | Upload-and-read | Most production systems |

## Architecture

```
Batch vs Streaming Architecture
==================================

Batch Pipeline:
  Documents → Queue/Bucket → Scheduler → Batch Processor → Results Store
                                              |
                                    ┌─────────┼─────────┐
                                    │ GPU Worker Pool    │
                                    │ Process N docs     │
                                    │ at once            │
                                    └────────────────────┘

Streaming Pipeline:
  Document → API Gateway → OCR Service → Results → Webhook/Response
  Arrives                   (always-on)

Hybrid Pipeline:
  Document arrives
       |
       v
  ┌──────────────┐
  │ Priority     │
  │ Router       │
  │              │
  │ Urgent? ─────┼──→ Streaming path (immediate processing)
  │              │
  │ Bulk? ───────┼──→ Batch queue (process on schedule)
  └──────────────┘
```

## When to Use Each Pattern

### Batch Processing

| Scenario | Why Batch |
|----------|-----------|
| Archive digitization (millions of pages) | Throughput matters, latency doesn't |
| Nightly invoice processing | Natural daily cycle, off-peak resources |
| Reprocessing with new models | Bulk rerun on existing documents |
| Training data preparation | One-time or periodic bulk extraction |
| Cost-sensitive high volume | GPU batching is 3-5x more efficient |

### Streaming Processing

| Scenario | Why Streaming |
|----------|---------------|
| User uploads document, waits for results | User expects immediate response |
| Mobile camera OCR | Real-time interaction |
| Email attachment processing | Process as emails arrive |
| Customer-facing document portal | SLA requires < 30s response |
| Fraud detection on ID documents | Time-sensitive decisions |

## Implementation Guide

### Batch Processing with Celery

```python
from celery import Celery, group
from paddleocr import PaddleOCR
import json

app = Celery('ocr', broker='redis://localhost:6379/0')
ocr = PaddleOCR(use_angle_cls=True, lang='en', use_gpu=True)

@app.task(bind=True, max_retries=3)
def process_page(self, image_path: str) -> dict:
    """Process a single page."""
    try:
        result = ocr.ocr(image_path, cls=True)
        lines = []
        for page in result:
            for line in page:
                bbox, (text, conf) = line
                lines.append({"text": text, "confidence": conf})
        return {"path": image_path, "lines": lines, "status": "success"}
    except Exception as e:
        self.retry(exc=e, countdown=60)

def process_batch(image_paths: list[str]):
    """Submit batch of pages for parallel processing."""
    job = group(process_page.s(path) for path in image_paths)
    result = job.apply_async()
    return result

# Schedule nightly batch
@app.on_after_configure.connect
def setup_periodic_tasks(sender, **kwargs):
    sender.add_periodic_task(
        86400.0,  # Every 24 hours
        run_nightly_batch.s(),
        name='nightly-ocr-batch'
    )

@app.task
def run_nightly_batch():
    """Process all queued documents."""
    from database import get_pending_documents
    docs = get_pending_documents()
    process_batch([d.path for d in docs])
```

### Streaming with FastAPI and WebSockets

```python
from fastapi import FastAPI, UploadFile, WebSocket
from paddleocr import PaddleOCR
import asyncio
import tempfile

app = FastAPI()
ocr = PaddleOCR(use_angle_cls=True, lang='en', use_gpu=True)

@app.post("/ocr")
async def stream_ocr(file: UploadFile) -> dict:
    """Synchronous streaming: process and return immediately."""
    with tempfile.NamedTemporaryFile(suffix=".png", delete=True) as tmp:
        tmp.write(await file.read())
        tmp.flush()
        result = ocr.ocr(tmp.name, cls=True)

    lines = []
    for page in result:
        for line in page:
            bbox, (text, conf) = line
            lines.append({"text": text, "confidence": conf})

    return {"lines": lines}

@app.websocket("/ocr/ws")
async def websocket_ocr(websocket: WebSocket):
    """WebSocket streaming: process pages as they arrive."""
    await websocket.accept()
    while True:
        data = await websocket.receive_bytes()
        with tempfile.NamedTemporaryFile(suffix=".png", delete=True) as tmp:
            tmp.write(data)
            tmp.flush()
            result = ocr.ocr(tmp.name, cls=True)

        lines = [line[1][0] for page in result for line in page]
        await websocket.send_json({"lines": lines})
```

### Hybrid Router

```python
from enum import Enum

class Priority(Enum):
    URGENT = "urgent"     # Process immediately (streaming)
    NORMAL = "normal"     # Process within 5 minutes
    BULK = "bulk"         # Process in next batch window

def route_document(document: dict) -> Priority:
    """Determine processing priority based on document metadata."""
    if document.get("user_waiting"):
        return Priority.URGENT
    if document.get("source") == "email" and document.get("sla_minutes", 60) < 10:
        return Priority.URGENT
    if document.get("batch_id"):
        return Priority.BULK
    return Priority.NORMAL

def submit_document(document: dict):
    """Route document to appropriate processing path."""
    priority = route_document(document)

    if priority == Priority.URGENT:
        # Process immediately via streaming service
        result = stream_process(document["path"])
        notify_caller(document["callback_url"], result)
    elif priority == Priority.NORMAL:
        # Add to priority queue (processed within minutes)
        priority_queue.enqueue(document, priority=1)
    else:
        # Add to batch queue (processed on schedule)
        batch_queue.enqueue(document, priority=0)
```

### Cloud API Batch Processing

```python
# AWS Textract async (batch-friendly)
import boto3

textract = boto3.client('textract')

def start_batch_textract(s3_keys: list[str], bucket: str) -> list[str]:
    """Start async Textract jobs for batch of documents."""
    job_ids = []
    for key in s3_keys:
        response = textract.start_document_text_detection(
            DocumentLocation={
                'S3Object': {'Bucket': bucket, 'Name': key}
            },
            NotificationChannel={
                'SNSTopicArn': 'arn:aws:sns:us-east-1:123:textract-done',
                'RoleArn': 'arn:aws:iam::123:role/TextractRole'
            }
        )
        job_ids.append(response['JobId'])
    return job_ids

# Anthropic Claude Batch API (50% discount)
import anthropic

client = anthropic.Anthropic()

def submit_claude_batch(documents: list[dict]) -> str:
    """Submit batch of documents to Claude Batch API."""
    requests = []
    for doc in documents:
        requests.append({
            "custom_id": doc["id"],
            "params": {
                "model": "claude-sonnet-4-5-20250514",
                "max_tokens": 4096,
                "messages": [{
                    "role": "user",
                    "content": [
                        {"type": "document", "source": {
                            "type": "base64",
                            "media_type": "application/pdf",
                            "data": doc["base64_data"]
                        }},
                        {"type": "text", "text": "Extract all text."}
                    ]
                }]
            }
        })
    batch = client.batches.create(requests=requests)
    return batch.id
```

## Performance Comparison

| Metric | Batch (GPU) | Streaming (GPU) | Streaming (CPU) |
|--------|-------------|-----------------|-----------------|
| **Pages/second** | 20-50 | 5-15 | 0.5-3 |
| **Latency (p50)** | N/A (queued) | 200ms | 1-3s |
| **GPU utilization** | 80-95% | 30-60% | N/A |
| **Cost per 1K pages** | $0.10-0.50 | $0.30-1.50 | $0.50-2.00 |

## Best Practices

### Batch
- Use GPU batching (process 8-32 images per inference call) for maximum throughput
- Schedule batch jobs during off-peak hours for cheaper spot/preemptible instances
- Implement checkpointing so interrupted batches can resume
- Use cloud-native batch services (AWS Batch, Azure Batch, GCP Batch)

### Streaming
- Pre-load models on startup to eliminate cold-start latency
- Set timeouts (30-60s) and return partial results if processing is slow
- Use connection pooling for cloud API calls
- Implement backpressure to prevent overloading workers

### Hybrid
- Route by document priority (urgent → streaming, bulk → batch)
- Use the same OCR engine for both paths to ensure consistent results
- Monitor queue depth and dynamically shift capacity between paths
- Implement SLA tracking per priority level

## See Also

- [Self-Hosting OCR](self-hosting.md) for infrastructure setup
- [Cloud Deployment](cloud-deployment.md) for cloud-native batch/streaming
- [Monitoring and Quality](monitoring-and-quality.md) for tracking pipeline health
- [Document OCR](../use-cases/document-ocr.md) for processing pipeline guidance
