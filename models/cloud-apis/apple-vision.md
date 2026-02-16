# Apple Vision Framework

> Apple's on-device OCR framework providing text recognition across iOS, macOS, iPadOS, and visionOS without cloud dependency.

| Property | Value |
|----------|-------|
| **Provider** | Apple |
| **Service Type** | On-Device Framework (no cloud API) |
| **Framework** | Vision (VNRecognizeTextRequest) |
| **Platforms** | iOS 13+, macOS 10.15+, iPadOS 13+, visionOS 1.0+ |
| **Languages** | Swift, Objective-C |
| **Processing** | Entirely on-device (Neural Engine / GPU) |
| **Languages Supported** | 18 languages (iOS 18+) |
| **Cost** | Free (included in Apple SDKs) |
| **Privacy** | No data leaves device |
| **Documentation** | [Apple Vision Docs](https://developer.apple.com/documentation/vision) |

## Overview

Apple's Vision framework provides on-device text recognition capabilities across all Apple platforms. Unlike cloud OCR services, Vision processes everything locally on the device using Apple's Neural Engine (on Apple Silicon) or GPU, meaning no images or text leave the device. This makes it the strongest choice for privacy-sensitive applications and workflows that must operate offline.

The framework was introduced in iOS 13 (2019) with basic text recognition and has been significantly enhanced with each subsequent release. iOS 16 added Live Text (real-time camera OCR), iOS 17 expanded language support, and iOS 18 introduced improved accuracy with the Apple Intelligence neural models. On macOS, the same framework powers Quick Look text recognition, Preview OCR, and system-wide Live Text.

Vision's OCR operates in two recognition levels: **fast** (optimized for real-time camera input, lower accuracy) and **accurate** (optimized for quality, higher latency). Both modes run entirely on-device, with the accurate mode providing results competitive with cloud APIs on clean documents.

## Architecture

```
Apple Vision OCR Pipeline
===========================

Input:
  UIImage / CGImage / CVPixelBuffer / CMSampleBuffer
       |
       v
┌──────────────────────────────────┐
│ VNRecognizeTextRequest           │
│                                   │
│ Recognition Level:               │
│  .fast    → Real-time camera     │
│  .accurate → High quality        │
│                                   │
│ Language Correction:             │
│  .on  → Context-aware correction │
│  .off → Raw recognition          │
│                                   │
│ Languages:                       │
│  Automatic detection or specified │
└──────────┬───────────────────────┘
           |
     On-Device Processing
     (Neural Engine / GPU / CPU)
           |
           v
┌──────────────────────────────────┐
│ VNRecognizedTextObservation      │
│  → Recognized text string        │
│  → Confidence score (0.0-1.0)    │
│  → Bounding box (normalized)     │
│  → Character-level boxes         │
│  → Multiple candidates           │
└──────────────────────────────────┘
```

## Key Features

### On-Device Processing
All OCR processing runs locally on the device. No internet connection required, no data sent to any server. This is critical for healthcare (HIPAA), financial (PCI-DSS), and government applications with strict data handling requirements.

### Two Recognition Levels
- **Fast**: Optimized for real-time processing at 30fps camera input. Uses a lighter model with lower accuracy but minimal latency. Ideal for live camera overlays and real-time text detection.
- **Accurate**: Uses the full neural model for maximum accuracy. Processes in 100-500ms per image. Suitable for document scanning and batch processing.

### Language Correction
Built-in language model applies contextual correction to recognized text. Corrects common OCR errors based on language-specific patterns (e.g., "rn" vs "m" in English). Can be disabled for raw recognition when processing non-natural-language content like serial numbers or codes.

### Bounding Box Information
Returns precise bounding boxes at multiple levels:
- Text block level (paragraph regions)
- Line level
- Word level
- Character level (via `boundingBox(for:)`)

All coordinates are normalized (0-1 range), making it easy to overlay results on any display size.

### Multiple Candidates
Returns up to 10 recognition candidates per text observation, ranked by confidence. Useful for implementing custom post-processing or displaying correction suggestions to users.

### Live Text Integration
On iOS 16+ and macOS 13+, Live Text provides system-wide OCR in Camera, Photos, Quick Look, and Safari. Developers can integrate Live Text into custom views using `DataScannerViewController` for real-time camera OCR with interactive text selection.

### Document Camera
`VNDocumentCameraViewController` provides a built-in document scanning UI with automatic edge detection, perspective correction, and image enhancement. Combines well with Vision OCR for complete scan-to-text workflows.

## Pricing

| Component | Cost |
|-----------|------|
| **Vision Framework** | Free (included in Xcode SDK) |
| **Apple Developer Program** | $99/year (required for App Store distribution) |
| **Per-page processing** | $0 (no per-use charges) |
| **Cloud dependency** | None |

Vision is completely free to use with no per-page costs, API keys, or usage limits. The only cost is the Apple Developer Program membership required to distribute apps.

## Quick Start

### Swift (iOS/macOS)

```swift
import Vision
import UIKit

func recognizeText(in image: UIImage) {
    guard let cgImage = image.cgImage else { return }

    // Create request
    let request = VNRecognizeTextRequest { request, error in
        guard let observations = request.results
            as? [VNRecognizedTextObservation] else { return }

        for observation in observations {
            // Get top candidate
            guard let candidate = observation.topCandidates(1).first else {
                continue
            }

            print("Text: \(candidate.string)")
            print("Confidence: \(candidate.confidence)")

            // Get bounding box (normalized coordinates)
            let boundingBox = observation.boundingBox
            print("Box: \(boundingBox)")
        }
    }

    // Configure
    request.recognitionLevel = .accurate
    request.usesLanguageCorrection = true
    request.recognitionLanguages = ["en-US", "fr-FR"]

    // Process
    let handler = VNImageRequestHandler(cgImage: cgImage)
    try? handler.perform([request])
}
```

### Live Text with DataScanner

```swift
import VisionKit

class ScannerViewController: UIViewController,
    DataScannerViewControllerDelegate {

    func startScanning() {
        let scanner = DataScannerViewController(
            recognizedDataTypes: [.text()],
            isHighlightingEnabled: true
        )
        scanner.delegate = self
        present(scanner, animated: true) {
            try? scanner.startScanning()
        }
    }

    func dataScanner(_ dataScanner: DataScannerViewController,
                     didTapOn item: RecognizedItem) {
        if case .text(let text) = item {
            print("Tapped text: \(text.transcript)")
        }
    }
}
```

### Batch Processing

```swift
func processMultiplePages(images: [UIImage]) async -> [String] {
    var results: [String] = []

    for image in images {
        guard let cgImage = image.cgImage else { continue }

        let request = VNRecognizeTextRequest()
        request.recognitionLevel = .accurate
        request.usesLanguageCorrection = true

        let handler = VNImageRequestHandler(cgImage: cgImage)
        try? handler.perform([request])

        let pageText = (request.results ?? [])
            .compactMap { $0.topCandidates(1).first?.string }
            .joined(separator: "\n")

        results.append(pageText)
    }

    return results
}
```

## Performance

| Metric | Fast Mode | Accurate Mode |
|--------|-----------|---------------|
| **Latency (iPhone 15 Pro)** | 20-50ms | 100-500ms |
| **Latency (Mac M-series)** | 10-30ms | 50-200ms |
| **Printed Text Accuracy** | 88-94% | 94-98% |
| **Handwriting Accuracy** | 70-80% | 80-90% |
| **Camera Real-time** | 30fps capable | Not recommended |

Performance varies significantly by device generation. Apple Silicon devices (M1+ Mac, A14+ iPhone) provide substantially better speed and accuracy than older devices.

## Supported Languages (iOS 18+)

| Language | Recognition | Language Correction |
|----------|-------------|-------------------|
| English | Yes | Yes |
| French | Yes | Yes |
| German | Yes | Yes |
| Spanish | Yes | Yes |
| Italian | Yes | Yes |
| Portuguese | Yes | Yes |
| Chinese (Simplified) | Yes | Yes |
| Chinese (Traditional) | Yes | Yes |
| Japanese | Yes | Yes |
| Korean | Yes | Yes |
| Thai | Yes | Yes |
| Vietnamese | Yes | Yes |
| Ukrainian | Yes | Yes |
| Hindi | Yes | Yes |
| Arabic | Yes | Yes |
| Persian | Yes | Yes |
| Hebrew | Yes | Yes |
| Indonesian | Yes | Yes |

## Strengths

- Completely on-device (no data leaves the device)
- Free with no per-page costs or usage limits
- Fast recognition (20-50ms in fast mode)
- Built-in document camera with edge detection
- Live Text integration for real-time camera OCR
- Character-level bounding boxes
- Multiple recognition candidates
- No API keys, accounts, or internet required
- Strong integration with Apple ecosystem (Photos, Files, Safari)

## Weaknesses

- Apple platforms only (iOS, macOS, iPadOS, visionOS)
- Limited to 18 languages (far fewer than Azure's 300+)
- No table structure extraction
- No form field detection or structured extraction
- No custom model training
- Accuracy below top cloud APIs on complex documents
- No support for PDFs (must render to images first)
- Swift/Objective-C only (no Python, JavaScript, etc.)
- Performance varies significantly by device hardware

## Best For

- Privacy-sensitive applications (healthcare, legal, finance)
- Offline document scanning apps
- Real-time camera OCR (Live Text-style features)
- iOS/macOS native applications
- Cost-sensitive deployments (zero per-page cost)
- Mobile document capture workflows
- Accessibility features (reading text aloud from camera)

## See Also

- [Google Vision](google-vision.md) for Google's cloud OCR with broader language support
- [Azure OCR](azure-ocr.md) for enterprise OCR with 300+ languages
- [EasyOCR](../deep-learning/cnn-lstm-ctc/easyocr.md) for open-source cross-platform OCR
- [Open Source vs API](../../comparisons/open-source-vs-api.md) for deployment model comparison

## Sources

- [Apple Vision Framework Documentation](https://developer.apple.com/documentation/vision)
- [Recognizing Text in Images (Apple)](https://developer.apple.com/documentation/vision/recognizing-text-in-images)
- [VNDocumentCameraViewController](https://developer.apple.com/documentation/visionkit/vndocumentcameraviewcontroller)
