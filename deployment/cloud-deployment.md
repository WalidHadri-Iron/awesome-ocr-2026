# Cloud Deployment

> Deploying OCR workloads on cloud platforms using managed services, serverless functions, and container orchestration.

## Overview

Cloud deployment for OCR spans three approaches: using cloud-native OCR APIs (Textract, Azure Document Intelligence, Google Document AI), deploying open-source OCR on cloud compute (EC2, GCE, AKS), and serverless functions that scale to zero. The right choice depends on volume, latency requirements, cost sensitivity, and whether you need custom models.

Cloud-native APIs offer the simplest path: no infrastructure to manage, automatic scaling, and pre-trained models optimized for common document types. Self-managed cloud deployment gives you more control and lower per-page costs at scale, while serverless works well for unpredictable, bursty workloads.

| Approach | Setup Effort | Per-Page Cost | Scaling | Customization |
|----------|-------------|---------------|---------|---------------|
| **Cloud OCR APIs** | Minutes | $1-15/1K pages | Automatic | Limited |
| **Containers on cloud** | Hours-days | $0.10-1/1K pages | Manual/auto | Full |
| **Serverless functions** | Hours | $0.50-5/1K pages | Automatic | Moderate |

## Architecture Options

```
Cloud OCR Deployment Patterns
================================

Pattern 1: Direct API
  Client → Cloud OCR API → Results
  (Simplest, highest per-page cost)

Pattern 2: Serverless Pipeline
  S3 Upload → Lambda/Cloud Function → OCR API → Results DB
  (Event-driven, scales to zero)

Pattern 3: Container Cluster
  Client → API Gateway → Load Balancer
                              |
              ┌───────────────┼───────────────┐
              v               v               v
        ┌──────────┐   ┌──────────┐   ┌──────────┐
        │ OCR Pod  │   │ OCR Pod  │   │ OCR Pod  │
        │ (GPU)    │   │ (GPU)    │   │ (GPU)    │
        └──────────┘   └──────────┘   └──────────┘
              |               |               |
              v               v               v
        ┌─────────────────────────────────────────┐
        │ Object Storage (S3/GCS/Blob)            │
        │ Results Database (RDS/Cloud SQL)         │
        └─────────────────────────────────────────┘

Pattern 4: Hybrid
  Simple docs → Cloud API (fast, reliable)
  Complex docs → Self-hosted model (specialized)
```

## Cloud Platform Comparison

| Feature | AWS | Azure | GCP |
|---------|-----|-------|-----|
| **Native OCR** | Textract | Document Intelligence | Document AI |
| **GPU instances** | p4d, g5, g6 | NCv3, NCasT4_v3 | A2, G2 |
| **Serverless** | Lambda (no GPU) | Functions | Cloud Functions |
| **Container** | ECS/EKS | ACI/AKS | Cloud Run/GKE |
| **Queue** | SQS | Service Bus | Pub/Sub |
| **Storage** | S3 | Blob Storage | GCS |

## Implementation Guide

### AWS: Serverless Pipeline with Textract

```python
# lambda_function.py
import boto3
import json

textract = boto3.client('textract')
s3 = boto3.client('s3')
dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('ocr-results')

def handler(event, context):
    """Triggered by S3 upload."""
    bucket = event['Records'][0]['s3']['bucket']['name']
    key = event['Records'][0]['s3']['object']['key']

    # Start async Textract job for multi-page PDFs
    response = textract.start_document_text_detection(
        DocumentLocation={'S3Object': {'Bucket': bucket, 'Name': key}}
    )

    table.put_item(Item={
        'document_key': key,
        'job_id': response['JobId'],
        'status': 'processing'
    })

    return {'jobId': response['JobId']}
```

```yaml
# serverless.yml (Serverless Framework)
service: ocr-pipeline

provider:
  name: aws
  runtime: python3.12
  region: us-east-1
  iam:
    role:
      statements:
        - Effect: Allow
          Action:
            - textract:*
            - s3:GetObject
            - dynamodb:PutItem
          Resource: "*"

functions:
  processDocument:
    handler: lambda_function.handler
    timeout: 300
    events:
      - s3:
          bucket: ocr-input
          event: s3:ObjectCreated:*
          rules:
            - suffix: .pdf
```

### GCP: Cloud Run with PaddleOCR

```dockerfile
FROM paddlepaddle/paddle:2.6.1-gpu-cuda12.0-cudnn8.9-trt8.6

RUN pip install paddleocr fastapi uvicorn python-multipart \
    google-cloud-storage

COPY server.py /app/server.py
WORKDIR /app

RUN python -c "from paddleocr import PaddleOCR; PaddleOCR(lang='en')"

EXPOSE 8080
CMD ["uvicorn", "server:app", "--host", "0.0.0.0", "--port", "8080"]
```

```bash
# Deploy to Cloud Run with GPU
gcloud run deploy ocr-service \
  --image gcr.io/PROJECT/ocr-server:latest \
  --gpu 1 \
  --gpu-type nvidia-l4 \
  --memory 16Gi \
  --cpu 8 \
  --max-instances 10 \
  --region us-central1
```

### Azure: Container Instances with Azure OCR

```python
# azure_ocr_pipeline.py
from azure.ai.documentintelligence import DocumentIntelligenceClient
from azure.identity import DefaultAzureCredential
from azure.storage.blob import BlobServiceClient

credential = DefaultAzureCredential()

doc_client = DocumentIntelligenceClient(
    endpoint="https://YOUR-RESOURCE.cognitiveservices.azure.com/",
    credential=credential
)

blob_service = BlobServiceClient(
    account_url="https://YOUR-STORAGE.blob.core.windows.net/",
    credential=credential
)

def process_from_blob(container: str, blob_name: str) -> dict:
    """Process document from Azure Blob Storage."""
    blob_client = blob_service.get_blob_client(container, blob_name)
    blob_url = blob_client.url

    poller = doc_client.begin_analyze_document(
        "prebuilt-layout",
        analyze_request={"url_source": blob_url}
    )
    result = poller.result()

    pages = []
    for page in result.pages:
        lines = [line.content for line in page.lines]
        pages.append("\n".join(lines))

    return {"pages": pages, "page_count": len(pages)}
```

## Cost Optimization

| Strategy | Savings | Trade-off |
|----------|---------|-----------|
| **Spot/preemptible instances** | 60-80% | Interruption risk |
| **Reserved instances** | 30-50% | Commitment required |
| **Right-sizing GPUs** | 20-40% | Performance testing needed |
| **Batch processing off-peak** | 10-30% | Higher latency |
| **Scale to zero** | Pay only for usage | Cold start latency |
| **Hybrid: API + self-hosted** | 20-50% | Complexity |

## Best Practices

### Architecture
- Use event-driven pipelines (S3 trigger → Lambda → Textract) for simplicity
- Separate ingestion, processing, and storage into independent services
- Implement dead-letter queues for failed processing jobs
- Use cloud-native storage (S3, GCS, Blob) for document input/output

### Scaling
- Set autoscaling based on queue depth, not CPU utilization
- Use GPU spot instances for batch workloads (60-80% cost savings)
- Implement request batching to maximize GPU utilization
- Set concurrency limits to prevent overloading OCR workers

### Reliability
- Use multiple availability zones for high availability
- Implement circuit breakers for cloud API calls
- Store processing state in durable storage (DynamoDB, Cloud SQL)
- Set up automated failover between regions for critical workloads

### Cost Management
- Monitor per-document processing costs with cloud cost tags
- Use reserved capacity for predictable baseline, spot for peaks
- Compare cloud API costs vs self-hosted at your volume regularly
- Archive processed documents to cold storage (Glacier, Archive)

## See Also

- [Self-Hosting OCR](self-hosting.md) for on-premises deployment
- [Batch vs Streaming](batch-vs-streaming.md) for processing pattern selection
- [AWS Textract](../models/cloud-apis/aws-textract.md) for AWS-native OCR
- [Azure OCR](../models/cloud-apis/azure-ocr.md) for Azure-native OCR
- [Google Vision](../models/cloud-apis/google-vision.md) for GCP-native OCR
