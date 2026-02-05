# Template Matching OCR

> The simplest OCR approach: compare character images pixel-by-pixel against stored templates.

Template matching represents the earliest computational approach to OCR, dating back to the 1950s-1960s. While largely obsolete for production use, understanding template matching provides insight into why more sophisticated methods were developed.

---

## How It Works

### Basic Algorithm

```
1. Input: Binarized character image
2. For each template in database:
   - Align template with input image
   - Count matching pixels (or compute correlation)
   - Record similarity score
3. Output: Character with highest similarity score
```

### Similarity Metrics

| Metric | Formula | Description |
|--------|---------|-------------|
| **Pixel Matching** | `matches / total_pixels` | Simple percentage of identical pixels |
| **Cross-Correlation** | `Σ(I × T) / √(Σ I² × Σ T²)` | Normalized correlation coefficient |
| **Sum of Squared Differences** | `Σ(I - T)²` | Lower is better; sensitive to noise |
| **Hamming Distance** | Count of differing bits | Fast for binary images |

### Template Database

A template database typically contains:
- One or more templates per character class
- Multiple fonts may require separate template sets
- Templates stored as binary or grayscale images
- Fixed size (e.g., 32×32 pixels) after normalization

---

## Historical Context

| Year | Development |
|------|-------------|
| 1951 | David Shepard's **Gismo** used template matching for all 26 letters |
| 1954 | First commercial template-matching OCR by **Intelligent Machines Research Corp** |
| 1960s | **IBM 1287** used template matching for numeric recognition |
| 1968 | **OCR-A font** designed specifically to maximize template-matching accuracy |
| 1970s | Template matching remained dominant until feature-based methods emerged |

---

## Preprocessing Requirements

Template matching requires careful preprocessing:

1. **Binarization** — Convert to black/white
2. **Noise removal** — Median filtering, morphological operations
3. **Segmentation** — Isolate individual characters
4. **Normalization** — Scale to fixed size
5. **Centering** — Align character centroid with template centroid
6. **Skew correction** — Deskew rotated text

---

## Strengths

- **Simplicity** — Easy to implement and understand
- **Speed** — Very fast for small template databases
- **No training required** — Just collect template images
- **Deterministic** — Same input always produces same output
- **Works well for** — Fixed fonts like OCR-A, OCR-B, MICR

---

## Weaknesses

- **Font sensitivity** — Requires exact font match or multiple template sets
- **Scale sensitivity** — Characters must be normalized to exact template size
- **Rotation sensitivity** — Even small rotations cause mismatches
- **Noise sensitivity** — Single-pixel differences affect matching
- **No generalization** — Cannot recognize fonts not in template database
- **Segmentation dependent** — Requires perfect character isolation
- **Memory intensive** — Large databases for multiple fonts

---

## When Template Matching Works

Best suited for:
- **Controlled environments** — Bank checks, standardized forms
- **Machine-printed text** — Fixed fonts like OCR-A, OCR-B
- **MICR recognition** — Magnetic ink characters on checks
- **Barcode-adjacent applications** — Highly constrained character sets
- **Embedded systems** — Where simplicity trumps accuracy

---

## Modern Relevance

Template matching is rarely used as a primary OCR method today, but concepts persist in:

- **Character verification** — Post-processing step to validate recognition
- **MICR readers** — Bank check processing still uses template-based verification
- **Educational contexts** — Teaching OCR fundamentals
- **Fallback systems** — When neural networks fail on specific character classes

---

## Implementations

| Tool | Status | Notes |
|------|--------|-------|
| [GOCR](gocr.md) | Active | Open-source, uses template + feature hybrid |
| [Early OCR Systems](early-ocr-systems.md) | Historical | 1950s-1970s hardware systems |

---

## Further Reading

- [Feature-Based OCR](../feature-based/overview.md) — The evolution beyond template matching
- [History of OCR](../../../docs/01-history-of-ocr.md) — Full timeline of OCR development
