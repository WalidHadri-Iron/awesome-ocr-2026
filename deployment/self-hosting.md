# Self-Hosting OCR

> Running OCR engines on your own infrastructure for full control over data privacy, cost at scale, and customization.

## Overview

Self-hosting OCR means running open-source or licensed OCR engines on infrastructure you control: bare metal servers, VMs, Kubernetes clusters, or private cloud. This approach eliminates per-page API costs, keeps sensitive documents on-premises, and allows deep customization of models and pipelines.

The trade-off is operational complexity. You manage GPU provisioning, model serving, scaling, monitoring, and updates. Self-hosting makes sense when you process high volumes (10K+ pages/day where API costs exceed infrastructure costs), handle sensitive data that cannot leave your network, or need custom-trained models.

| Factor | Self-Hosted | Cloud API |
|--------|-------------|-----------|
| **Cost at scale** | Fixed infrastructure cost | Per-page pricing |
| **Data privacy** | Full control, on-premises | Data sent to third party |
| **Customization** | Full model/pipeline control | Limited to API options |
| **Maintenance** | You manage everything | Vendor manages |
| **Scaling** | You provision capacity | Auto-scales |
| **Break-even** | ~10K-50K pages/day | Below break-even |

## Recommended Engines for Self-Hosting

| Engine | GPU Required | Languages | Best For |
|--------|-------------|-----------|----------|
| [PaddleOCR](../models/deep-learning/cnn-attention/paddleocr.md) | Optional (faster with) | 80+ | General purpose, high throughput |
| [Surya](../models/deep-learning/end-to-end/surya.md) | Yes | 90+ | Best accuracy, layout analysis |
| [Tesseract](../models/deep-learning/cnn-lstm-ctc/tesseract-v4-v5.md) | No | 100+ | CPU-only, simple deployment |
| [EasyOCR](../models/deep-learning/cnn-lstm-ctc/easyocr.md) | Optional | 80+ | Quick setup, good accuracy |
| [GOT-OCR](../models/deep-learning/end-to-end/got-ocr.md) | Yes | Multi | Sheet music, formulas, mixed |
| [TrOCR](../models/deep-learning/transformer/trocr.md) | Yes | Configurable | Recognition stage |

## Architecture

```
Self-Hosted OCR Infrastructure
=================================

                    Load Balancer
                         |
            ┌────────────┼────────────┐
            v            v            v
     ┌───────────┐ ┌───────────┐ ┌───────────┐
     │ OCR Worker│ │ OCR Worker│ │ OCR Worker│
     │ GPU/CPU   │ │ GPU/CPU   │ │ GPU/CPU   │
     │ PaddleOCR │ │ PaddleOCR │ │ PaddleOCR │
     └─────┬─────┘ └─────┬─────┘ └─────┬─────┘
           |              |              |
           v              v              v
     ┌──────────────────────────────────────┐
     │     Message Queue (Redis/RabbitMQ)   │
     └──────────────┬───────────────────────┘
                    |
           ┌────────┼────────┐
           v        v        v
     ┌─────────┐ ┌──────┐ ┌───────┐
     │ Object  │ │ API  │ │ Result│
     │ Storage │ │Server│ │  DB   │
     │ (MinIO) │ │(Fast │ │(Postgres)
     │         │ │ API) │ │       │
     └─────────┘ └──────┘ └───────┘
```

## Implementation Guide

### Docker Deployment with PaddleOCR

```dockerfile
# Dockerfile
FROM paddlepaddle/paddle:2.6.1-gpu-cuda12.0-cudnn8.9-trt8.6

RUN pip install paddleocr fastapi uvicorn python-multipart

COPY server.py /app/server.py
WORKDIR /app

# Pre-download models on build
RUN python -c "from paddleocr import PaddleOCR; PaddleOCR(lang='en')"

EXPOSE 8000
CMD ["uvicorn", "server:app", "--host", "0.0.0.0", "--port", "8000"]
```

```python
# server.py
from fastapi import FastAPI, UploadFile
from paddleocr import PaddleOCR
import tempfile

app = FastAPI()
ocr = PaddleOCR(use_angle_cls=True, lang='en', use_gpu=True)

@app.post("/ocr")
async def run_ocr(file: UploadFile):
    with tempfile.NamedTemporaryFile(suffix=".png", delete=True) as tmp:
        tmp.write(await file.read())
        tmp.flush()
        result = ocr.ocr(tmp.name, cls=True)

    lines = []
    for page in result:
        for line in page:
            bbox, (text, confidence) = line
            lines.append({
                "text": text,
                "confidence": confidence,
                "bbox": bbox
            })
    return {"results": lines}
```

### Kubernetes Deployment

```yaml
# ocr-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ocr-worker
spec:
  replicas: 3
  selector:
    matchLabels:
      app: ocr-worker
  template:
    metadata:
      labels:
        app: ocr-worker
    spec:
      containers:
      - name: ocr
        image: your-registry/ocr-server:latest
        ports:
        - containerPort: 8000
        resources:
          limits:
            nvidia.com/gpu: 1
            memory: "8Gi"
          requests:
            memory: "4Gi"
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
        env:
        - name: CUDA_VISIBLE_DEVICES
          value: "0"
---
apiVersion: v1
kind: Service
metadata:
  name: ocr-service
spec:
  selector:
    app: ocr-worker
  ports:
  - port: 80
    targetPort: 8000
  type: ClusterIP
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: ocr-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: ocr-worker
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

### Queue-Based Processing

```python
import redis
import json
from paddleocr import PaddleOCR

rq = redis.Redis(host='localhost', port=6379)
ocr = PaddleOCR(use_angle_cls=True, lang='en', use_gpu=True)

def worker():
    """Process OCR jobs from queue."""
    while True:
        _, job_data = rq.blpop("ocr:queue")
        job = json.loads(job_data)

        result = ocr.ocr(job["file_path"], cls=True)

        lines = []
        for page in result:
            for line in page:
                bbox, (text, conf) = line
                lines.append({"text": text, "confidence": conf})

        rq.set(f"ocr:result:{job['id']}", json.dumps(lines))
        rq.publish(f"ocr:done:{job['id']}", "complete")

if __name__ == "__main__":
    worker()
```

## GPU vs CPU Considerations

| Factor | GPU | CPU-Only |
|--------|-----|----------|
| **Throughput** | 5-50 pages/sec | 0.5-3 pages/sec |
| **Cost** | $500-10K/GPU | Standard server |
| **Models** | All engines | Tesseract, PaddleOCR (slower) |
| **Scaling** | GPU availability constraints | Easy horizontal scale |
| **Batch size** | Larger batches efficient | Single-page processing |

## Best Practices

### Infrastructure
- Use GPU instances for throughput-sensitive workloads (NVIDIA T4 is cost-effective)
- Pre-download models into Docker images to avoid cold-start delays
- Use shared storage (NFS, MinIO, S3) for input/output files
- Separate API servers from OCR workers for independent scaling

### Reliability
- Implement health checks that verify model loading, not just HTTP response
- Use queue-based processing with retry logic for failed jobs
- Set request timeouts (30-60s per page) to prevent hung workers
- Monitor GPU memory usage and restart workers on OOM

### Performance
- Batch multiple pages per request when processing multi-page documents
- Use model warmup on startup (process a dummy image before accepting traffic)
- Enable TensorRT or ONNX Runtime for 2-3x inference speedup
- Pin models to specific GPU devices in multi-GPU setups

### Security
- Run OCR containers with non-root users
- Limit network access (OCR workers only need queue and storage access)
- Clean temporary files after processing
- Encrypt data at rest and in transit

## See Also

- [Cloud Deployment](cloud-deployment.md) for managed cloud alternatives
- [Batch vs Streaming](batch-vs-streaming.md) for processing patterns
- [Monitoring and Quality](monitoring-and-quality.md) for production observability
- [PaddleOCR](../models/deep-learning/cnn-attention/paddleocr.md) for the most popular self-hosted engine
