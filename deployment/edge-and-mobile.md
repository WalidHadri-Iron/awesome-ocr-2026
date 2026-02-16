# Edge and Mobile OCR

> Deploying OCR models on mobile devices, embedded systems, and edge hardware for offline, low-latency text recognition.

## Overview

Edge and mobile OCR runs inference directly on end-user devices: smartphones, tablets, embedded systems, IoT devices, and edge servers. This eliminates network latency, enables offline operation, preserves data privacy (images never leave the device), and reduces cloud costs.

The challenge is fitting accurate OCR models into constrained environments: limited RAM (2-8 GB), no GPU or specialized NPU only, battery power constraints, and storage limitations. Model optimization techniques like quantization, pruning, and distillation make this feasible with modern hardware accelerators.

| Platform | Compute | RAM | Accelerator | Typical Latency |
|----------|---------|-----|-------------|----------------|
| **iPhone 15+** | A17 Pro | 6-8 GB | Neural Engine (35 TOPS) | 20-50ms |
| **Android flagship** | Snapdragon 8 Gen 3 | 8-12 GB | Hexagon NPU (45 TOPS) | 30-60ms |
| **Raspberry Pi 5** | Cortex-A76 | 4-8 GB | None (CPU only) | 200-500ms |
| **NVIDIA Jetson Orin** | Cortex-A78 + GPU | 8-64 GB | Ampere GPU (275 TOPS) | 10-30ms |
| **Edge TPU (Coral)** | — | — | Edge TPU (4 TOPS) | 30-100ms |

## Architecture

```
Edge/Mobile OCR Architecture
===============================

On-Device Pipeline:
  Camera → Preprocessing → Detection → Recognition → Output
              |                |              |
              v                v              v
         ┌─────────────────────────────────────────┐
         │         Hardware Accelerator             │
         │  Neural Engine / NPU / GPU / Edge TPU   │
         └─────────────────────────────────────────┘

Model Optimization:
  Full Model (300MB, FP32)
       |
       v
  Quantized (75MB, INT8)     ← 4x smaller, ~same accuracy
       |
       v
  Pruned + Quantized (40MB)  ← 7x smaller, slight accuracy loss
       |
       v
  Distilled (15MB, INT8)     ← 20x smaller, moderate accuracy loss

Runtime Options:
  ┌────────────┐  ┌────────────┐  ┌────────────┐
  │ Core ML    │  │ TFLite     │  │ ONNX       │
  │ (iOS)      │  │ (Android)  │  │ Runtime    │
  │            │  │            │  │ (Cross)    │
  └────────────┘  └────────────┘  └────────────┘
```

## Recommended Frameworks

| Framework | Platform | Accelerator Support | Best For |
|-----------|----------|-------------------|----------|
| **Apple Vision** | iOS/macOS | Neural Engine | iOS apps, best iOS experience |
| **Google ML Kit** | Android/iOS | GPU delegate, NNAPI | Cross-platform mobile |
| **PaddleOCR-Lite** | Android/iOS/Embedded | GPU, NPU | Multi-language, customizable |
| **ONNX Runtime Mobile** | Android/iOS/Embedded | NNAPI, Core ML, CUDA | Cross-platform, any model |
| **TensorFlow Lite** | Android/iOS/Embedded | GPU, NNAPI, Edge TPU | Wide ecosystem |
| **Tesseract (native)** | Android/iOS/Linux | CPU only | No ML framework needed |

## Implementation Guide

### iOS with Core ML

```swift
import Vision
import CoreML

class OnDeviceOCR {
    func recognizeText(in image: CGImage) async -> [(String, Float)] {
        let request = VNRecognizeTextRequest()
        request.recognitionLevel = .fast    // .accurate for higher quality
        request.usesLanguageCorrection = true
        request.recognitionLanguages = ["en-US"]

        let handler = VNImageRequestHandler(cgImage: image)
        try? handler.perform([request])

        guard let observations = request.results else { return [] }
        return observations.compactMap { obs in
            guard let candidate = obs.topCandidates(1).first else { return nil }
            return (candidate.string, candidate.confidence)
        }
    }
}
```

### Android with ML Kit

```kotlin
import com.google.mlkit.vision.text.TextRecognition
import com.google.mlkit.vision.text.latin.TextRecognizerOptions
import com.google.mlkit.vision.common.InputImage

class OnDeviceOCR(private val context: Context) {
    private val recognizer = TextRecognition.getClient(
        TextRecognizerOptions.Builder().build()
    )

    fun processImage(bitmap: Bitmap, onResult: (List<TextBlock>) -> Unit) {
        val image = InputImage.fromBitmap(bitmap, 0)
        recognizer.process(image)
            .addOnSuccessListener { result ->
                val blocks = result.textBlocks.map { block ->
                    TextBlock(
                        text = block.text,
                        confidence = block.lines
                            .mapNotNull { it.confidence }
                            .average().toFloat(),
                        boundingBox = block.boundingBox
                    )
                }
                onResult(blocks)
            }
    }

    data class TextBlock(
        val text: String,
        val confidence: Float,
        val boundingBox: Rect?
    )
}
```

### ONNX Runtime for Embedded/Cross-Platform

```python
import onnxruntime as ort
import numpy as np
from PIL import Image

class EdgeOCR:
    def __init__(self, det_model: str, rec_model: str):
        # Use execution providers based on available hardware
        providers = ['CUDAExecutionProvider', 'CPUExecutionProvider']
        self.detector = ort.InferenceSession(det_model, providers=providers)
        self.recognizer = ort.InferenceSession(rec_model, providers=providers)

    def preprocess(self, image: Image.Image, target_size: tuple) -> np.ndarray:
        img = image.resize(target_size)
        arr = np.array(img).astype(np.float32) / 255.0
        arr = np.transpose(arr, (2, 0, 1))  # HWC → CHW
        return np.expand_dims(arr, axis=0)

    def detect(self, image: Image.Image) -> list:
        input_tensor = self.preprocess(image, (640, 640))
        outputs = self.detector.run(None, {"input": input_tensor})
        return self._parse_detections(outputs[0])

    def recognize(self, crop: Image.Image) -> tuple:
        input_tensor = self.preprocess(crop, (320, 48))
        outputs = self.recognizer.run(None, {"input": input_tensor})
        text, confidence = self._decode_output(outputs[0])
        return text, confidence
```

### Model Quantization

```python
# Convert PaddleOCR to ONNX and quantize for mobile
import paddle
from paddle.static import InputSpec
from onnxruntime.quantization import quantize_dynamic, QuantType

# Export PaddleOCR to ONNX
paddle.onnx.export(
    model,
    "paddle_rec",
    input_spec=[InputSpec(shape=[1, 3, 48, 320], dtype='float32')],
    opset_version=13
)

# Dynamic quantization (INT8)
quantize_dynamic(
    model_input="paddle_rec.onnx",
    model_output="paddle_rec_int8.onnx",
    weight_type=QuantType.QInt8
)
# Result: ~4x smaller model, minimal accuracy loss
```

## Model Size and Performance

| Model | Full Size | INT8 Size | CPU Latency | Accelerated |
|-------|-----------|-----------|-------------|-------------|
| PaddleOCR v4 (det) | 4.7 MB | 1.3 MB | 80ms | 15ms |
| PaddleOCR v4 (rec) | 10 MB | 2.8 MB | 25ms | 8ms |
| Tesseract eng | 15 MB | N/A | 200ms | N/A |
| TrOCR-small | 130 MB | 35 MB | 500ms | 50ms |
| SVTR-tiny | 8 MB | 2.2 MB | 30ms | 10ms |

## Best Practices

### Model Optimization
- Start with INT8 quantization (4x smaller, < 1% accuracy loss)
- Use dynamic quantization for recognition, static for detection
- Benchmark on target device before and after optimization
- Consider model distillation for extreme size constraints (< 5 MB)

### Battery and Thermal
- Process only when camera detects text-like regions (avoid running on every frame)
- Reduce inference frequency for continuous scanning (every 3rd-5th frame)
- Use lower resolution for detection, full resolution only for recognition crops
- Implement adaptive frame skipping based on device thermal state

### Memory Management
- Load models lazily (on first OCR request, not app launch)
- Release model memory when OCR is not actively in use
- Use memory-mapped model loading to reduce peak RAM usage
- Process one page at a time for multi-page documents

### Offline Capability
- Bundle models in the app package or download on first launch
- Cache language-specific models and download additional languages on demand
- Provide graceful fallback if model download fails
- Store vocabulary/dictionary files for language correction offline

## See Also

- [Scene Text and Mobile](../use-cases/scene-text-mobile.md) for mobile OCR use cases
- [Apple Vision](../models/cloud-apis/apple-vision.md) for iOS on-device OCR
- [PaddleOCR](../models/deep-learning/cnn-attention/paddleocr.md) for cross-platform mobile models
- [Self-Hosting OCR](self-hosting.md) for server-side self-hosting
