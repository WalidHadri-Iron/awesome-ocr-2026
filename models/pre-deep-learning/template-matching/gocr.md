# GOCR

> Open-source OCR engine using template matching with feature extraction fallback.

| | |
|---|---|
| **Website** | [jocr.sourceforge.net](http://jocr.sourceforge.net/) |
| **Source** | [SourceForge](https://sourceforge.net/projects/jocr/) |
| **License** | GPL v2 |
| **First Release** | 2000 |
| **Language** | C |
| **Latest Version** | 0.52 (2019) |

---

## Overview

GOCR (GNU Optical Character Recognition) is one of the oldest open-source OCR programs still available. Originally developed by Joerg Schulenburg starting in 2000, it uses a hybrid approach combining template matching with geometric feature analysis.

GOCR was designed as a lightweight alternative to commercial OCR systems, prioritizing simplicity and portability over accuracy. While largely superseded by modern tools like Tesseract, GOCR remains useful for understanding classical OCR techniques and for embedded applications where minimal dependencies are required.

---

## Architecture

```
Input Image
    ↓
Preprocessing (binarization, noise removal)
    ↓
Connected Component Analysis
    ↓
Character Segmentation
    ↓
Feature Extraction
    ├── Template Matching (primary)
    └── Geometric Features (fallback)
    ↓
Character Classification
    ↓
Output Text
```

### Recognition Pipeline

1. **Preprocessing**: Otsu binarization, deskewing, noise removal
2. **Segmentation**: Connected component analysis to find character blobs
3. **Feature Extraction**:
   - Pixel density in zones
   - Stroke endpoints and junctions
   - Character aspect ratio
   - Hole detection (for letters like 'o', 'a', 'e')
4. **Classification**: Template comparison with feature-based disambiguation

---

## Installation

### From Package Manager

```bash
# Debian/Ubuntu
sudo apt-get install gocr

# Fedora
sudo dnf install gocr

# macOS (Homebrew)
brew install gocr
```

### From Source

```bash
wget https://sourceforge.net/projects/jocr/files/jocr/0.52/gocr-0.52.tar.gz
tar -xzf gocr-0.52.tar.gz
cd gocr-0.52
./configure
make
sudo make install
```

---

## Quick Start

### Basic Usage

```bash
# Simple OCR
gocr image.pnm

# Specify output file
gocr -o output.txt image.pnm

# Adjust recognition mode
gocr -m 256 image.pnm  # Use database mode
```

### Supported Input Formats

- PNM (PBM, PGM, PPM) — Native format
- PNG, JPEG, TIFF — Via conversion with NetPBM or ImageMagick

### Common Options

| Option | Description |
|--------|-------------|
| `-i file` | Input image file |
| `-o file` | Output text file |
| `-e file` | Error/debug output |
| `-m mode` | Recognition mode (bitmask) |
| `-C chars` | Limit to specific character set |
| `-a certainty` | Set recognition certainty threshold (0-100) |
| `-l level` | Layout analysis level (0-3) |
| `-s spacewidth` | Set minimum space width |
| `-d database` | Use character database file |

### Recognition Modes

```bash
# Mode flags (can be combined)
-m 2    # Use database for recognition
-m 4    # Layout analysis
-m 8    # Use divider (for tables)
-m 16   # Context correction
-m 32   # Character packing
-m 256  # Extended database mode
```

---

## Character Database

GOCR can learn new characters:

```bash
# Train on new characters
gocr -m 130 -d ./my_database image.pnm

# Use trained database
gocr -m 2 -d ./my_database test.pnm
```

The database stores:
- Character bitmaps
- Associated Unicode values
- Feature vectors for disambiguation

---

## Strengths

- **Minimal dependencies** — Pure C, no external libraries required
- **Lightweight** — Small binary size (~200KB)
- **Portable** — Compiles on virtually any Unix-like system
- **Simple API** — Easy to integrate into shell scripts
- **Trainable** — Can learn new fonts via database
- **Open source** — GPL licensed, fully inspectable

---

## Weaknesses

- **Low accuracy** — Significantly less accurate than Tesseract or modern engines
- **Limited preprocessing** — Basic binarization only
- **No language models** — Pure character-by-character recognition
- **Limited font support** — Works best with clean, monospaced fonts
- **No Unicode output** — ASCII-centric design
- **Minimal maintenance** — Last release in 2019, limited development
- **No layout analysis** — Single-column text only

---

## Accuracy Benchmarks

| Dataset | GOCR | Tesseract 3.x | Notes |
|---------|------|---------------|-------|
| Clean printed text | ~85% | ~95% | Single font, good quality |
| Mixed fonts | ~60% | ~90% | Multiple typefaces |
| Degraded scans | ~40% | ~80% | Noise, blur, artifacts |

*Note: These are approximate figures from community testing, not official benchmarks.*

---

## Best For

- **Educational purposes** — Learning classical OCR techniques
- **Embedded systems** — Minimal resource requirements
- **Simple automation** — Shell script integration
- **Controlled documents** — Clean, single-font printed text
- **Legacy systems** — Where installing Tesseract is impractical

---

## Not Recommended For

- Production OCR systems
- Multi-language documents
- Handwriting recognition
- Complex layouts
- Degraded or noisy images

---

## Comparison with Alternatives

| Feature | GOCR | Tesseract | OCRad |
|---------|------|-----------|-------|
| Accuracy | Low | High | Medium |
| Speed | Fast | Medium | Fast |
| Languages | ASCII only | 100+ | ASCII + Latin |
| Dependencies | None | Leptonica | None |
| Maintenance | Dormant | Active | Dormant |

---

## See Also

- [Early OCR Systems](early-ocr-systems.md) — Historical context
- [Tesseract v1-v3](../feature-based/tesseract-v1-v3.md) — More capable alternative
- [OCRad](../feature-based/ocrad.md) — Similar lightweight tool
