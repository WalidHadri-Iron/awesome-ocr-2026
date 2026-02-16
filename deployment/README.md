# OCR Deployment

> Production deployment guides covering infrastructure, scaling, processing patterns, and quality monitoring for OCR systems.

## Guides

| Guide | Description |
|-------|-------------|
| [Self-Hosting](self-hosting.md) | Running OCR on your own infrastructure with Docker, Kubernetes, and queue-based processing |
| [Cloud Deployment](cloud-deployment.md) | Deploying on AWS, Azure, and GCP using managed services, serverless, and containers |
| [Edge and Mobile](edge-and-mobile.md) | On-device OCR for iOS, Android, and embedded systems with model optimization |
| [Batch vs Streaming](batch-vs-streaming.md) | Choosing processing patterns based on latency, throughput, and cost requirements |
| [Monitoring and Quality](monitoring-and-quality.md) | Metrics, alerting, sampling, and continuous improvement for production OCR |

## Quick Decision Guide

| Scenario | Start Here |
|----------|-----------|
| Need full data privacy, high volume | [Self-Hosting](self-hosting.md) |
| Want managed infrastructure, auto-scaling | [Cloud Deployment](cloud-deployment.md) |
| Mobile app or offline capability | [Edge and Mobile](edge-and-mobile.md) |
| Designing a processing pipeline | [Batch vs Streaming](batch-vs-streaming.md) |
| Already in production, need observability | [Monitoring and Quality](monitoring-and-quality.md) |
