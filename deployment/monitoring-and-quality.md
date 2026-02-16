# Monitoring and Quality

> Maintaining OCR accuracy and system health in production through metrics, alerting, sampling, and continuous improvement.

## Overview

Production OCR systems degrade over time. Document quality varies, models drift when input distributions shift, infrastructure issues cause silent failures, and upstream changes (scanner settings, document formats) break assumptions. Without active monitoring, accuracy drops go undetected until users complain or downstream systems produce bad data.

OCR monitoring covers three layers: **system health** (latency, throughput, errors), **OCR quality** (accuracy, confidence distributions, error patterns), and **business impact** (extraction success rates, human review rates, downstream data quality).

| Monitoring Layer | What to Track | Why |
|-----------------|---------------|-----|
| **System health** | Latency, throughput, error rate, GPU utilization | Infrastructure reliability |
| **OCR quality** | Confidence scores, CER/WER, character distributions | Accuracy maintenance |
| **Business impact** | Field extraction rates, validation pass rates, review rates | End-to-end success |

## Architecture

```
OCR Monitoring Architecture
==============================

OCR Pipeline
     |
     ├─→ Metrics Collector
     |      |
     |      ├─→ Latency, throughput, errors (Prometheus/CloudWatch)
     |      ├─→ Confidence score distributions
     |      └─→ GPU/CPU/memory utilization
     |
     ├─→ Quality Sampler
     |      |
     |      ├─→ Random sample (1-5% of documents)
     |      ├─→ Store image + OCR output pairs
     |      └─→ Human review queue
     |
     ├─→ Anomaly Detector
     |      |
     |      ├─→ Confidence drop alerts
     |      ├─→ Error rate spike alerts
     |      └─→ Output distribution shift alerts
     |
     └─→ Dashboard
            |
            ├─→ Real-time metrics
            ├─→ Quality trends over time
            └─→ Per-engine / per-document-type breakdown
```

## Key Metrics

### System Metrics

| Metric | Description | Target | Alert Threshold |
|--------|-------------|--------|----------------|
| **Latency (p50/p95/p99)** | Processing time per page | p95 < 2s | p95 > 5s |
| **Throughput** | Pages processed per minute | Varies | < 50% of baseline |
| **Error rate** | Failed OCR requests | < 1% | > 5% |
| **Queue depth** | Pending documents | < 100 | > 1000 |
| **GPU utilization** | GPU compute usage | 60-85% | > 95% sustained |
| **Memory usage** | RAM/VRAM consumption | < 80% | > 90% |

### Quality Metrics

| Metric | Description | Target | Alert Threshold |
|--------|-------------|--------|----------------|
| **Mean confidence** | Average OCR confidence score | > 0.85 | < 0.75 |
| **Low-confidence rate** | % of results below threshold | < 10% | > 25% |
| **Empty page rate** | Pages with no text detected | < 2% | > 10% |
| **CER (sampled)** | Character Error Rate on samples | < 3% | > 8% |
| **WER (sampled)** | Word Error Rate on samples | < 5% | > 15% |

### Business Metrics

| Metric | Description | Target | Alert Threshold |
|--------|-------------|--------|----------------|
| **Field extraction rate** | % of expected fields extracted | > 95% | < 85% |
| **Validation pass rate** | % passing business rules | > 90% | < 75% |
| **Human review rate** | % routed to manual review | < 15% | > 30% |
| **Straight-through rate** | % processed without intervention | > 80% | < 60% |

## Implementation Guide

### Metrics Collection with Prometheus

```python
from prometheus_client import Counter, Histogram, Gauge, start_http_server
import time

# Define metrics
ocr_requests = Counter(
    'ocr_requests_total', 'Total OCR requests',
    ['engine', 'status']
)
ocr_latency = Histogram(
    'ocr_latency_seconds', 'OCR processing latency',
    ['engine'],
    buckets=[0.1, 0.25, 0.5, 1.0, 2.0, 5.0, 10.0, 30.0]
)
ocr_confidence = Histogram(
    'ocr_confidence', 'OCR confidence score distribution',
    ['engine'],
    buckets=[0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 0.95, 1.0]
)
ocr_queue_depth = Gauge(
    'ocr_queue_depth', 'Documents waiting in queue'
)

def process_with_metrics(image_path: str, engine: str) -> dict:
    """Process OCR with metric instrumentation."""
    start = time.time()
    try:
        result = run_ocr(image_path, engine)

        # Record metrics
        ocr_requests.labels(engine=engine, status='success').inc()
        duration = time.time() - start
        ocr_latency.labels(engine=engine).observe(duration)

        for line in result.get('lines', []):
            ocr_confidence.labels(engine=engine).observe(
                line['confidence']
            )

        return result
    except Exception as e:
        ocr_requests.labels(engine=engine, status='error').inc()
        raise

# Start metrics server
start_http_server(9090)
```

### Quality Sampling

```python
import random
import json
from pathlib import Path
from datetime import datetime

SAMPLE_RATE = 0.02  # 2% of documents

def quality_sample(image_path: str, ocr_result: dict, doc_type: str):
    """Store random samples for quality review."""
    if random.random() > SAMPLE_RATE:
        return

    sample = {
        "timestamp": datetime.utcnow().isoformat(),
        "image_path": image_path,
        "doc_type": doc_type,
        "ocr_output": ocr_result,
        "mean_confidence": sum(
            l["confidence"] for l in ocr_result["lines"]
        ) / max(len(ocr_result["lines"]), 1),
        "line_count": len(ocr_result["lines"]),
        "reviewed": False
    }

    # Store for human review
    sample_dir = Path("quality_samples") / datetime.utcnow().strftime("%Y-%m-%d")
    sample_dir.mkdir(parents=True, exist_ok=True)
    sample_path = sample_dir / f"{Path(image_path).stem}.json"

    with open(sample_path, "w") as f:
        json.dump(sample, f, indent=2)
```

### Confidence Anomaly Detection

```python
import numpy as np
from collections import deque

class ConfidenceMonitor:
    """Detect drops in OCR confidence scores."""

    def __init__(self, window_size: int = 1000, alert_threshold: float = 2.0):
        self.window = deque(maxlen=window_size)
        self.alert_threshold = alert_threshold
        self.baseline_mean = None
        self.baseline_std = None

    def update(self, confidence: float) -> dict | None:
        self.window.append(confidence)

        if len(self.window) < 100:
            return None

        current_mean = np.mean(list(self.window))

        # Set baseline from first full window
        if self.baseline_mean is None:
            self.baseline_mean = current_mean
            self.baseline_std = np.std(list(self.window))
            return None

        # Check for significant drop
        z_score = (self.baseline_mean - current_mean) / max(self.baseline_std, 0.01)

        if z_score > self.alert_threshold:
            return {
                "alert": "confidence_drop",
                "baseline_mean": round(self.baseline_mean, 3),
                "current_mean": round(current_mean, 3),
                "z_score": round(z_score, 2),
                "message": f"Confidence dropped from {self.baseline_mean:.3f} "
                           f"to {current_mean:.3f} ({z_score:.1f} sigma)"
            }
        return None

monitor = ConfidenceMonitor()
```

### Accuracy Measurement (CER/WER)

```python
def character_error_rate(reference: str, hypothesis: str) -> float:
    """Calculate Character Error Rate using edit distance."""
    import Levenshtein
    if not reference:
        return 0.0 if not hypothesis else 1.0
    distance = Levenshtein.distance(reference, hypothesis)
    return distance / len(reference)

def word_error_rate(reference: str, hypothesis: str) -> float:
    """Calculate Word Error Rate."""
    import Levenshtein
    ref_words = reference.split()
    hyp_words = hypothesis.split()
    if not ref_words:
        return 0.0 if not hyp_words else 1.0
    distance = Levenshtein.distance(
        " ".join(ref_words), " ".join(hyp_words)
    )
    return distance / len(" ".join(ref_words))

def evaluate_sample(sample: dict, ground_truth: str) -> dict:
    """Evaluate a quality sample against ground truth."""
    ocr_text = " ".join(l["text"] for l in sample["ocr_output"]["lines"])
    return {
        "cer": character_error_rate(ground_truth, ocr_text),
        "wer": word_error_rate(ground_truth, ocr_text),
        "mean_confidence": sample["mean_confidence"],
        "doc_type": sample["doc_type"]
    }
```

### Grafana Dashboard (PromQL Queries)

```yaml
# Example Grafana dashboard panels

# Panel: OCR Latency (p50, p95, p99)
# PromQL:
# histogram_quantile(0.50, rate(ocr_latency_seconds_bucket[5m]))
# histogram_quantile(0.95, rate(ocr_latency_seconds_bucket[5m]))
# histogram_quantile(0.99, rate(ocr_latency_seconds_bucket[5m]))

# Panel: Error Rate
# PromQL:
# rate(ocr_requests_total{status="error"}[5m])
# / rate(ocr_requests_total[5m])

# Panel: Mean Confidence Over Time
# PromQL:
# histogram_quantile(0.50, rate(ocr_confidence_bucket[15m]))

# Panel: Low Confidence Rate
# PromQL:
# rate(ocr_confidence_bucket{le="0.7"}[15m])
# / rate(ocr_confidence_count[15m])

# Alert: Confidence Drop
# expr: histogram_quantile(0.50, rate(ocr_confidence_bucket[30m])) < 0.75
# for: 10m
# severity: warning
```

## Best Practices

### Metrics
- Track confidence distributions, not just averages (detect bimodal distributions)
- Break down metrics by document type, engine, and source
- Set alerts on trends (rolling 1-hour average), not individual requests
- Store raw metrics for at least 90 days for trend analysis

### Sampling
- Sample 1-5% of documents for human quality review
- Over-sample low-confidence results (review 100% below 0.6 confidence)
- Maintain a ground-truth dataset of 500+ annotated documents
- Re-evaluate accuracy quarterly against ground truth with current models

### Alerting
- Alert on confidence drops (2+ sigma from 30-day baseline)
- Alert on error rate spikes (> 5% in 5-minute window)
- Alert on empty page rate increases (potential preprocessing failure)
- Page on-call for straight-through rate drops below business threshold

### Continuous Improvement
- Track error patterns (common misrecognitions) and address systematically
- A/B test new OCR models against production before switching
- Build feedback loops where human corrections improve future processing
- Re-benchmark OCR engines quarterly as new versions release

## See Also

- [CER and WER](../benchmarks-and-evaluation/metrics/cer-wer.md) for accuracy metric definitions
- [Batch vs Streaming](batch-vs-streaming.md) for processing pattern monitoring
- [Self-Hosting OCR](self-hosting.md) for infrastructure monitoring
- [Document OCR](../use-cases/document-ocr.md) for pipeline quality considerations
