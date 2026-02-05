# Cuneiform

> Former commercial Russian OCR engine, open-sourced in 2008 with multi-language support.

| | |
|---|---|
| **Original Developer** | Cognitive Technologies (1993–2008) |
| **Open Source** | 2008 |
| **License** | BSD 3-Clause |
| **Language** | C/C++ |
| **Status** | Abandoned (last update ~2012) |

---

## Overview

Cuneiform was a commercial OCR engine developed by Russian company Cognitive Technologies starting in 1993. In 2008, the company open-sourced the engine under a BSD license, making it one of the few commercial-grade OCR systems to become freely available.

The engine was known for its strong multi-language support (particularly Cyrillic scripts) and sophisticated layout analysis. However, development stalled after open-sourcing, and the project is now effectively abandoned.

---

## History

| Year | Event |
|------|-------|
| 1993 | Cognitive Technologies begins development |
| 1996 | First commercial release (CuneiForm) |
| 2000s | Becomes popular Russian OCR solution |
| 2008 | Open-sourced under BSD license |
| 2009 | Linux port created (cuneiform-linux) |
| 2011 | Limited maintenance continues |
| 2012+ | Development effectively stops |

---

## Architecture

```
Input Image
    ↓
Preprocessing Module
    ├── Binarization
    ├── Deskewing
    ├── Noise filtering
    └── Resolution normalization
    ↓
Layout Analysis (RSL)
    ├── Page segmentation
    ├── Column detection
    ├── Table recognition
    └── Image/text separation
    ↓
Line Segmentation
    ↓
Character Recognition
    ├── Feature extraction
    ├── Neural classifier (MLP)
    └── Voting between multiple classifiers
    ↓
Post-processing
    ├── Dictionary correction
    └── Language model
    ↓
Output (RTF, HTML, text)
```

### Key Components

1. **RSL (Recognition Specification Language)** — Custom language for defining recognition rules
2. **Multi-classifier voting** — Combines results from multiple recognition approaches
3. **Layout analysis** — Sophisticated page structure detection
4. **Neural network classifier** — MLP-based character recognition

---

## Installation

### Ubuntu/Debian (Historical)

```bash
# Note: Packages may no longer be maintained
sudo apt-get install cuneiform

# With language packs
sudo apt-get install cuneiform-lang-*
```

### From Source (cuneiform-linux)

```bash
# Clone repository
git clone https://github.com/paultcochrane/cuneiform-linux.git
cd cuneiform-linux

# Build
cmake .
make
sudo make install
```

**Note:** Building may require fixes for modern compilers due to abandoned codebase.

---

## Quick Start

### Basic Usage

```bash
# Simple OCR
cuneiform -l eng -o output.txt input.bmp

# Specify language
cuneiform -l rus -o output.txt input.bmp  # Russian
cuneiform -l ger -o output.txt input.bmp  # German

# Output formats
cuneiform -f text -o output.txt input.bmp
cuneiform -f html -o output.html input.bmp
cuneiform -f rtf -o output.rtf input.bmp
```

### Command-Line Options

| Option | Description |
|--------|-------------|
| `-l LANG` | Recognition language |
| `-o FILE` | Output file |
| `-f FORMAT` | Output format (text, html, rtf) |
| `--dotmatrix` | Dot matrix printer mode |
| `--fax` | Fax quality mode |
| `--singlecolumn` | Force single column |

### Supported Languages

| Code | Language |
|------|----------|
| `eng` | English |
| `rus` | Russian |
| `ger` | German |
| `fra` | French |
| `spa` | Spanish |
| `ita` | Italian |
| `por` | Portuguese |
| `pol` | Polish |
| `cze` | Czech |
| `ukr` | Ukrainian |
| `bul` | Bulgarian |
| `hrv` | Croatian |
| `hun` | Hungarian |
| `dut` | Dutch |
| `dan` | Danish |
| `swe` | Swedish |
| `ruseng` | Russian + English |

---

## Recognition Pipeline

### Feature Extraction

Cuneiform extracts multiple feature types:

1. **Contour features** — Character outline analysis
2. **Structural features** — Holes, endpoints, junctions
3. **Statistical features** — Pixel distributions
4. **Geometric features** — Aspect ratio, moments

### Classification

Uses ensemble approach:

```
Input Features
    ↓
┌─────────────┬─────────────┬─────────────┐
│   Classifier 1   │   Classifier 2   │   Classifier 3   │
│   (structural)   │   (geometric)    │   (neural)       │
└─────────────┴─────────────┴─────────────┘
    ↓              ↓              ↓
         Voting / Confidence Merging
                   ↓
            Final Classification
```

---

## Layout Analysis

One of Cuneiform's strengths was sophisticated layout handling:

### Capabilities

- **Multi-column detection** — Newspaper-style layouts
- **Table recognition** — Row/column extraction
- **Image region detection** — Skips non-text areas
- **Header/footer separation** — Proper zone ordering
- **Mixed layout** — Handles complex page structures

### Limitations

- No mathematical formula recognition
- Limited handling of rotated text
- Struggles with heavily stylized layouts

---

## Strengths

- **Multi-language** — Strong Cyrillic support
- **Layout analysis** — Sophisticated page segmentation
- **Multiple output formats** — RTF preserves formatting
- **BSD license** — Permissive open-source
- **Table handling** — Better than contemporaries
- **Ensemble recognition** — Multiple classifiers improve accuracy

---

## Weaknesses

- **Abandoned** — No updates since ~2012
- **Build issues** — Difficult to compile on modern systems
- **Limited input formats** — BMP, some TIFF
- **No Unicode internally** — Codepage-based
- **Documentation** — Sparse, mostly in Russian
- **No training support** — Cannot adapt to new fonts
- **Superseded** — Tesseract and modern tools are far better

---

## Accuracy (Historical)

When actively maintained, Cuneiform was competitive:

| Test | Cuneiform | Tesseract 2.x | Notes |
|------|-----------|---------------|-------|
| Clean Russian text | ~95% | ~90% | Cuneiform's strength |
| Clean English text | ~92% | ~94% | Comparable |
| Mixed layouts | ~85% | ~80% | Layout analysis helped |
| Degraded scans | ~75% | ~78% | Similar |

*These are historical figures; current Tesseract far exceeds this.*

---

## Best For (Historical Context)

- Russian/Cyrillic OCR (when maintained)
- Complex document layouts
- Table extraction
- RTF output preservation
- Research/comparison purposes

---

## Not Recommended For

- Any production use today
- Modern OCR projects
- Systems requiring maintenance/updates
- Non-Latin scripts beyond Cyrillic

---

## Legacy and Impact

Cuneiform's open-sourcing was significant:

1. **Demonstrated commercial viability** — Proved open-source OCR could compete
2. **Layout analysis techniques** — Influenced later systems
3. **Multi-language approach** — Set expectations for language support
4. **Ensemble methods** — Showed value of multiple classifiers

However, lack of continued development meant it was quickly surpassed by Tesseract and modern deep learning approaches.

---

## Alternatives

For users who might have considered Cuneiform:

| Need | Alternative |
|------|-------------|
| Russian OCR | Tesseract with `rus` traineddata |
| Layout analysis | docTR, Layout Parser |
| Table extraction | Camelot, Tabula |
| General OCR | Tesseract 5, EasyOCR, PaddleOCR |

---

## See Also

- [Tesseract v1-v3](tesseract-v1-v3.md) — Contemporary alternative
- [ABBYY FineReader Classic](../commercial-systems/abbyy-finereader-classic.md) — Commercial competitor
- [Feature-Based OCR Overview](overview.md) — Technical background
