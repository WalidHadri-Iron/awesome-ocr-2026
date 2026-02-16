# Scene Text & Mobile OCR

> On-device scene text recognition for mobile apps, AR overlays, real-time translation, and camera-based text capture.

## Overview

Scene text OCR reads text from natural images: signs, menus, product labels, license plates, whiteboards, and other real-world text captured through a camera. Unlike document OCR which processes clean, structured pages, scene text OCR handles perspective distortion, variable lighting, complex backgrounds, partial occlusion, and diverse fonts.

Mobile OCR adds the constraint of running on device: limited compute, real-time latency requirements, offline capability, and battery efficiency. Modern mobile OCR leverages on-device neural engines (Apple Neural Engine, Qualcomm NPU, Google Tensor) to achieve real-time performance without cloud connectivity.

## Requirements

| Requirement | Typical Specification |
|-------------|----------------------|
| **Input** | Camera stream (30fps), captured photos |
| **Text types** | Signs, labels, menus, plates, handwritten |
| **Latency** | < 100ms for real-time, < 1s for capture |
| **Accuracy** | 85-95% (scene text is inherently harder) |
| **Connectivity** | Offline-capable for mobile |
| **Languages** | Multi-script support |
| **Platform** | iOS, Android, cross-platform |

## Architecture

```
Mobile Scene Text Pipeline
============================

Camera Frame (30fps)
       |
       v
┌──────────────────────────┐
│ Text Detection            │
│  CRAFT / DBNet / EAST    │
│  → Bounding boxes         │
│  → 20-50ms on-device     │
└──────────┬───────────────┘
           |
           v
┌──────────────────────────┐
│ Text Recognition          │
│  CRNN / SVTR / TrOCR     │
│  → Character sequences    │
│  → 10-30ms per region    │
└──────────┬───────────────┘
           |
           v
┌──────────────────────────┐
│ Post-Processing           │
│  Language correction      │
│  Confidence filtering     │
│  Result stabilization     │
└──────────┬───────────────┘
           |
           v
Output: Text + Bounding Boxes
  → AR overlay
  → Translation
  → Search / Action
```

## Recommended Tools

### On-Device (Offline)

| Tool | Platform | Languages | Speed | Best For |
|------|----------|-----------|-------|----------|
| [Apple Vision](../models/cloud-apis/apple-vision.md) | iOS/macOS | 18 | 20-50ms | iOS native apps |
| Google ML Kit | Android/iOS | 100+ | 30-60ms | Cross-platform mobile |
| [PaddleOCR Lite](../models/deep-learning/cnn-attention/paddleocr.md) | Android/iOS | 80+ | 50-100ms | Multi-language mobile |
| Tesseract (mobile) | Android/iOS | 100+ | 100-300ms | Offline, many languages |

### Cloud-Assisted

| Tool | Best For | Latency |
|------|----------|---------|
| [Google Vision TEXT_DETECTION](../models/cloud-apis/google-vision.md) | Scene text in photos | 1-3s |
| [Google Gemini](../models/cloud-apis/google-gemini.md) | Understanding + OCR | 2-5s |
| [EasyOCR](../models/deep-learning/cnn-lstm-ctc/easyocr.md) | Self-hosted, 80+ langs | 0.5-2s |

## Implementation Guide

### iOS with Apple Vision

```swift
import Vision
import AVFoundation

class CameraOCRController: UIViewController {
    let captureSession = AVCaptureSession()

    func processFrame(_ sampleBuffer: CMSampleBuffer) {
        guard let pixelBuffer = CMSampleBufferGetImageBuffer(sampleBuffer)
            else { return }

        let request = VNRecognizeTextRequest { request, error in
            guard let observations = request.results
                as? [VNRecognizedTextObservation] else { return }

            let texts = observations.compactMap { obs in
                obs.topCandidates(1).first.map { candidate in
                    (text: candidate.string,
                     confidence: candidate.confidence,
                     bounds: obs.boundingBox)
                }
            }

            DispatchQueue.main.async {
                self.updateOverlay(with: texts)
            }
        }

        request.recognitionLevel = .fast  // Real-time
        request.usesLanguageCorrection = true

        let handler = VNImageRequestHandler(
            cvPixelBuffer: pixelBuffer,
            orientation: .right
        )
        try? handler.perform([request])
    }
}
```

### Android with ML Kit

```kotlin
import com.google.mlkit.vision.text.TextRecognition
import com.google.mlkit.vision.text.latin.TextRecognizerOptions
import com.google.mlkit.vision.common.InputImage

class CameraOCR {
    private val recognizer = TextRecognition.getClient(
        TextRecognizerOptions.Builder().build()
    )

    fun processImage(image: InputImage) {
        recognizer.process(image)
            .addOnSuccessListener { result ->
                for (block in result.textBlocks) {
                    val text = block.text
                    val bounds = block.boundingBox
                    val confidence = block.lines.firstOrNull()
                        ?.confidence ?: 0f
                    displayResult(text, bounds, confidence)
                }
            }
    }
}
```

### Cross-Platform with PaddleOCR

```python
from paddleocr import PaddleOCR

ocr = PaddleOCR(
    use_angle_cls=True,
    lang='en',
    det_model_dir='en_PP-OCRv4_det_infer',
    rec_model_dir='en_PP-OCRv4_rec_infer',
    use_gpu=True
)

def process_scene_image(image_path: str) -> list[dict]:
    """Process scene text image and return results."""
    result = ocr.ocr(image_path, cls=True)

    detections = []
    for page in result:
        for line in page:
            bbox, (text, confidence) = line
            detections.append({
                "text": text,
                "confidence": confidence,
                "bbox": bbox
            })
    return detections
```

## Best Practices

### Real-Time Performance
- Use lightweight detection models (DBNet-mobile, EAST) for camera streams
- Process at reduced resolution (640x480) for real-time, full resolution for capture
- Skip frames if processing can't keep up (process every 3rd frame)
- Stabilize results across frames to avoid flickering

### Accuracy
- Use language-specific models when the target language is known
- Apply perspective correction before recognition
- Implement result voting across multiple frames
- Filter short or low-confidence detections

### User Experience
- Show detection boxes immediately, recognition results when ready
- Provide haptic feedback when text is detected
- Support tap-to-copy for recognized text
- Offer language selection for multi-script environments

### Mobile Optimization
- Quantize models to INT8 for mobile deployment
- Use ONNX Runtime or TFLite for cross-platform inference
- Leverage hardware accelerators (Neural Engine, NPU)
- Manage battery impact with adaptive processing rates

## See Also

- [Apple Vision](../models/cloud-apis/apple-vision.md) for iOS on-device OCR
- [PaddleOCR](../models/deep-learning/cnn-attention/paddleocr.md) for cross-platform mobile OCR
- [Edge and Mobile Deployment](../deployment/edge-and-mobile.md) for deployment guidance
- [Best for Scenes](../comparisons/best-for-scenes.md) for scene text model comparison
