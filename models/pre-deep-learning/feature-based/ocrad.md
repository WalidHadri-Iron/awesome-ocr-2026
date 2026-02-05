# OCRad

> GNU's lightweight OCR engine using feature-based recognition with minimal dependencies.

| | |
|---|---|
| **Website** | [gnu.org/software/ocrad](https://www.gnu.org/software/ocrad/) |
| **Source** | [GNU Savannah](https://savannah.gnu.org/projects/ocrad/) |
| **License** | GPL v3 |
| **First Release** | 2003 |
| **Developer** | Antonio Diaz Diaz |
| **Language** | C++ |
| **Latest Version** | 0.29 (2024) |

---

## Overview

OCRad (GNU Ocrad) is a feature-based OCR engine developed as part of the GNU project. It takes a different approach than template matching — instead of comparing against stored patterns, it analyzes the structure of characters by examining their shape features.

OCRad was designed to be simple, portable, and free of dependencies. While less accurate than Tesseract, it remains useful for lightweight applications and educational purposes.

---

## Architecture

```
Input Image (PBM/PGM/PPM)
    ↓
Binarization (if needed)
    ↓
Layout Analysis
    ├── Page segmentation
    ├── Block detection
    └── Line finding
    ↓
Character Segmentation
    ↓
Feature Extraction
    ├── Structural analysis
    ├── Blob decomposition
    └── Geometric features
    ↓
Character Recognition
    ├── Feature matching
    └── Heuristic rules
    ↓
Output Text
```

### Recognition Approach

OCRad uses a **feature vector** approach:

1. **Blob analysis** — Decompose character into connected regions
2. **Structural features** — Count holes, endpoints, junctions
3. **Geometric features** — Aspect ratio, position, density
4. **Rule-based matching** — Compare against known feature patterns

---

## Installation

### Package Managers

```bash
# Debian/Ubuntu
sudo apt-get install ocrad

# Fedora
sudo dnf install ocrad

# macOS (Homebrew)
brew install ocrad

# Arch Linux
sudo pacman -S ocrad
```

### From Source

```bash
wget https://ftp.gnu.org/gnu/ocrad/ocrad-0.29.tar.lz
tar -xf ocrad-0.29.tar.lz
cd ocrad-0.29
./configure
make
sudo make install
```

---

## Quick Start

### Basic Usage

```bash
# Simple OCR (outputs to stdout)
ocrad image.pbm

# Save to file
ocrad image.pbm -o output.txt

# From PGM/PPM (auto-threshold)
ocrad image.pgm

# Process multiple files
ocrad *.pbm > combined_output.txt
```

### Common Options

| Option | Description |
|--------|-------------|
| `-o FILE` | Output to file instead of stdout |
| `-c CHARS` | Only recognize specified characters |
| `-e CHARS` | Exclude specified characters |
| `-f FORMAT` | Output format (byte, utf8) |
| `-F FORMAT` | Detailed output format |
| `-i` | Invert image (white text on black) |
| `-l` | Layout analysis mode |
| `-s` | Scale factor for recognition |
| `-t TRANSFORM` | Apply transformation |
| `-T THRESHOLD` | Binarization threshold (0–255) |
| `-u` | Disable heuristic Unicode mapping |
| `-x FILE` | Export ORF (Ocrad Results File) |

### Output Formats

```bash
# UTF-8 output (default)
ocrad -f utf8 image.pbm

# Byte output (ASCII only)
ocrad -f byte image.pbm

# ORF format (includes coordinates)
ocrad -x output.orf image.pbm
```

### Character Filtering

```bash
# Only recognize digits
ocrad -c 0123456789 image.pbm

# Only recognize uppercase
ocrad -c ABCDEFGHIJKLMNOPQRSTUVWXYZ image.pbm

# Exclude certain characters
ocrad -e O0Il1 image.pbm
```

---

## Layout Analysis

OCRad includes basic layout analysis:

```bash
# Enable layout analysis
ocrad -l image.pbm

# Layout modes
ocrad -l 0 image.pbm  # Disabled
ocrad -l 1 image.pbm  # Column detection
ocrad -l 2 image.pbm  # Full layout analysis
```

---

## Image Preprocessing

OCRad works best with preprocessed images:

### Recommended Pipeline

```bash
# Convert to PBM with ImageMagick
convert input.jpg -colorspace gray -threshold 50% output.pbm

# Deskew before OCR
convert input.jpg -deskew 40% output.pbm

# Scale for better recognition
convert input.jpg -resize 300% output.pbm
```

### Supported Formats

| Format | Extension | Notes |
|--------|-----------|-------|
| PBM | `.pbm` | Binary (1-bit), native format |
| PGM | `.pgm` | Grayscale, auto-thresholded |
| PPM | `.ppm` | Color, converted to grayscale |

---

## Feature-Based Recognition

### How OCRad Recognizes Characters

1. **Decomposition:** Break character into primitive components (blobs)
2. **Feature extraction:**
   - Number of holes (e.g., 'o' has 1, 'B' has 2)
   - Vertical/horizontal lines
   - Curves and arcs
   - Aspect ratio
3. **Matching:** Compare against feature database
4. **Disambiguation:** Use context and heuristics

### Example Feature Analysis

```
Character 'A':
- Holes: 1 (triangular)
- Vertical lines: 2 (legs)
- Horizontal lines: 1 (crossbar)
- Peak: 1 (top)
- Aspect ratio: ~0.8

Character 'H':
- Holes: 0
- Vertical lines: 2
- Horizontal lines: 1 (middle)
- Aspect ratio: ~0.7
```

---

## Strengths

- **Minimal dependencies** — No external libraries required
- **Small footprint** — Binary under 500KB
- **Portable** — Compiles on any POSIX system
- **GNU licensed** — Fully free software
- **Predictable** — Deterministic, rule-based
- **Fast** — Lightweight processing
- **Still maintained** — Updates through 2024

---

## Weaknesses

- **Limited accuracy** — Below Tesseract and modern engines
- **Latin-centric** — Best for ASCII/Latin scripts
- **No training** — Cannot learn new fonts
- **Basic preprocessing** — Requires clean input
- **No language models** — Pure character recognition
- **Limited fonts** — Works best with standard fonts

---

## Accuracy Benchmarks

| Input Type | Accuracy | Notes |
|------------|----------|-------|
| Clean printed (single font) | 85–95% | Good quality scans |
| Mixed fonts | 70–85% | Multiple typefaces |
| Degraded images | 50–70% | Noise, artifacts |
| Handwriting | <50% | Not designed for handwriting |

---

## Best For

- **Embedded systems** — Minimal resource requirements
- **Simple automation** — Shell script integration
- **Clean documents** — High-quality scans
- **GNU compliance** — When GPL licensing is required
- **Educational use** — Learning OCR concepts
- **Batch processing** — Simple, fast pipeline

---

## Not Recommended For

- Production OCR systems
- Multilingual documents (non-Latin)
- Handwriting recognition
- Complex layouts
- Low-quality images
- High-accuracy requirements

---

## Comparison with Alternatives

| Feature | OCRad | GOCR | Tesseract v3 |
|---------|-------|------|--------------|
| Accuracy | Medium | Low | High |
| Speed | Fast | Fast | Medium |
| Languages | Latin | ASCII | 100+ |
| Training | No | Yes | Yes |
| Dependencies | None | None | Leptonica |
| Maintenance | Active | Dormant | Active |
| License | GPL v3 | GPL v2 | Apache 2.0 |

---

## Library API

OCRad can be used as a library:

```c
#include <ocrad.h>

// Create OCRad object
struct OCRAD_Descriptor * ocrdes = OCRAD_open();

// Set image
OCRAD_set_image_from_file( ocrdes, "image.pbm", 0 );

// Perform recognition
OCRAD_recognize( ocrdes, 0 );

// Get results
int blocks = OCRAD_result_blocks( ocrdes );
for( int i = 0; i < blocks; ++i ) {
    int lines = OCRAD_result_lines( ocrdes, i );
    for( int j = 0; j < lines; ++j ) {
        const char * text = OCRAD_result_line( ocrdes, i, j );
        printf( "%s\n", text );
    }
}

// Cleanup
OCRAD_close( ocrdes );
```

---

## See Also

- [GOCR](../template-matching/gocr.md) — Similar lightweight OCR
- [Tesseract v1-v3](tesseract-v1-v3.md) — More capable alternative
- [Feature-Based OCR Overview](overview.md) — Technical background
