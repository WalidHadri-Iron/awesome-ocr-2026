# FUNSD

> Form Understanding in Noisy Scanned Documents: 199 annotated forms with entity recognition and semantic linking for understanding complex form structures.

| Property | Value |
|----------|-------|
| **Dataset** | FUNSD (Form Understanding in Noisy Scanned Documents) |
| **Task** | Entity recognition, entity linking, semantic understanding |
| **Size** | 199 fully annotated forms |
| **Release** | 2019 (ICDAR-OST) |
| **Developer** | EPFL, Middle East Technical University |
| **Paper** | ["FUNSD: A Dataset for Form Understanding in Noisy Scanned Documents"](https://arxiv.org/abs/1905.13538) |
| **GitHub** | [crcresearch/FUNSD](https://github.com/crcresearch/FUNSD) |
| **Website** | [guillaumejaume.github.io/FUNSD](https://guillaumejaume.github.io/FUNSD/) |
| **Download** | [Official Website](https://guillaumejaume.github.io/FUNSD/) |
| **License** | Available for research |

## Overview

FUNSD is a specialized dataset for form understanding that goes beyond simple text extraction to capture semantic relationships between form elements. Released in 2019 and presented at ICDAR-OST, FUNSD contains 199 real, fully annotated, noisy scanned forms from the RVL-CDIP dataset. The dataset addresses a critical challenge: understanding not just what text appears in forms, but what it means—distinguishing headers from questions, questions from answers, and capturing which answer belongs to which question.

Forms are ubiquitous in business, government, healthcare, and legal domains, yet they present unique challenges for document understanding systems. Unlike receipts with standardized fields or invoices with predictable layouts, forms exhibit enormous structural variability: multi-column layouts, nested sections, checkboxes, handwritten responses, and complex spatial relationships. FUNSD's annotations capture this complexity through four entity types (header, question, answer, other) and semantic links connecting related entities.

The dataset's emphasis on "noisy scanned documents" reflects real-world conditions: forms are often poorly scanned, contain handwritten text, have stamps or signatures overlapping printed text, exhibit skew and warping, and include crossed-out or corrected information. With 30,000+ word-level annotations and 10,000+ entities across 199 images (149 train, 50 test), FUNSD provides a challenging benchmark for models attempting to understand form semantics in realistic conditions.

## Dataset Statistics

**Images and Annotations:**
- **Total forms:** 199 annotated images
- **Training set:** 149 forms
- **Test set:** 50 forms
- **Word-level annotations:** 30,000+
- **Entity annotations:** ~10,000
- **Entity links:** ~5,000 relationships

**Entity Types (4):**
1. **Header:** Section titles, form titles, category labels
2. **Question:** Field labels, prompts asking for information
3. **Answer:** Filled-in responses to questions
4. **Other:** Auxiliary text not fitting above categories

**Entity Distribution:**
- Headers: ~10% of entities
- Questions: ~40% of entities
- Answers: ~40% of entities
- Other: ~10% of entities

**Document Characteristics:**
- **Source:** RVL-CDIP "form" category
- **Quality:** Noisy scans (faded, skewed, stained)
- **Text types:** Printed questions + handwritten/typed answers
- **Layouts:** Single-column, multi-column, nested sections
- **Form types:** Applications, surveys, reports, registrations

## Task Description

FUNSD supports three inter-related tasks:

### Task 1: Entity Recognition

**Goal:** Classify each text segment into one of four entity types.

**Input:** Document image + word bounding boxes + OCR text
**Output:** Entity label for each word or text segment

**Example:**
```
Text: "Full Name:"  → Label: question
Text: "John Smith" → Label: answer
Text: "Section A"  → Label: header
Text: "(optional)" → Label: other
```

**Challenge:** Distinguishing subtle differences:
- "Date:" (question) vs "Application Form" (header)
- Pre-printed checkboxes vs filled checkboxes
- Instructions (other) vs questions

### Task 2: Entity Linking

**Goal:** Identify semantic relationships between entities, primarily linking questions to their corresponding answers.

**Input:** Document image + entities with types
**Output:** Directed links between related entities

**Example:**
```
Entity 1: "Full Name:" (question)
Entity 2: "John Smith" (answer)
Link: Entity 1 → Entity 2 (question-answer pair)

Entity 3: "Date of Birth:" (question)
Entity 4: "01/15/1990" (answer)
Link: Entity 3 → Entity 4
```

**Link Types:**
- Question → Answer (most common)
- Header → Question (section membership)
- Header → Header (nested sections)

**Challenge:** Spatial reasoning required:
- Answers may be below, to the right, or within questions
- Multiple answers per question (checkboxes, multiple fields)
- Missing answers (unfilled forms)

### Task 3: End-to-End Form Understanding

**Goal:** Jointly perform entity recognition and linking from raw document images.

**Input:** Document image only (no OCR provided)
**Output:** Entities with types + links between entities

**Pipeline:**
1. Text detection and recognition (OCR)
2. Entity classification
3. Entity linking

## Evaluation Metrics

### Entity Recognition Metrics

**Primary:** F1-score per entity type

```
Precision = Correct entity predictions / Total predictions
Recall = Correct entity predictions / Total ground truth entities
F1 = 2 × (Precision × Recall) / (Precision + Recall)
```

**Matching criterion:**
- IoU ≥ 0.5 for bounding box overlap
- Correct entity type label

**Aggregate metrics:**
- Macro-F1: Average F1 across 4 entity types
- Micro-F1: Aggregate all predictions

### Entity Linking Metrics

**Primary:** F1-score for link prediction

```
Precision = Correct links / Predicted links
Recall = Correct links / Ground truth links
F1 = 2 × (Precision × Recall) / (Precision + Recall)
```

**Matching criterion:**
- Both source and target entities correctly identified (IoU ≥ 0.5)
- Link direction correct (source → target)

**Challenge:** Harder than entity recognition because errors compound:
- Must correctly identify both entities
- Must correctly predict link existence and direction

## Example Data

**Example Form: Job Application**

```
╔═══════════════════════════════════════╗
║  [Header] EMPLOYMENT APPLICATION FORM ║
╠═══════════════════════════════════════╣
║                                       ║
║ [Header] Personal Information        ║
║                                       ║
║ [Question] Name: ___________________  ║
║            [Answer] John A. Smith     ║
║                                       ║
║ [Question] Date of Birth: __________  ║
║            [Answer] 03/15/1985        ║
║                                       ║
║ [Question] Address:                   ║
║    [Answer] 123 Main Street          ║
║    [Answer] Apt 4B                   ║
║    [Answer] Boston, MA 02101         ║
║                                       ║
║ [Header] Employment History          ║
║                                       ║
║ [Question] Current Employer:         ║
║    [Answer] ABC Corporation          ║
║                                       ║
║ [Question] Position: _______________  ║
║    [Answer] Software Engineer        ║
║                                       ║
║ [Other] (Please print clearly)       ║
╚═══════════════════════════════════════╝
```

**Entity Annotations:**
```
Entities:
1. "EMPLOYMENT APPLICATION FORM" - header
2. "Personal Information" - header
3. "Name:" - question
4. "John A. Smith" - answer
5. "Date of Birth:" - question
6. "03/15/1985" - answer
7. "Address:" - question
8. "123 Main Street" - answer
9. "Apt 4B" - answer
10. "Boston, MA 02101" - answer
11. "Employment History" - header
12. "Current Employer:" - question
13. "ABC Corporation" - answer
14. "Position:" - question
15. "Software Engineer" - answer
16. "(Please print clearly)" - other

Links:
3 → 4  (Name question → answer)
5 → 6  (DOB question → answer)
7 → 8  (Address question → answer 1)
7 → 9  (Address question → answer 2)
7 → 10 (Address question → answer 3)
12 → 13 (Employer question → answer)
14 → 15 (Position question → answer)
2 → 3  (Section header → question)
2 → 5  (Section header → question)
2 → 7  (Section header → question)
11 → 12 (Section header → question)
11 → 14 (Section header → question)
```

## Common Challenges

**Noisy Scans**
Faded text, stains, skew, and low resolution make OCR difficult, especially for handwritten answers.

**Layout Complexity**
Multi-column forms, nested sections, and irregular spacing challenge spatial reasoning.

**Ambiguous Entity Types**
- Is "Required*" part of the question or "other"?
- Are checkbox options separate answers or part of the question?
- Pre-filled vs manually filled fields

**Complex Linking**
- One question, multiple answers (address fields)
- Spatial ambiguity: answer to the right or below?
- Missing answers (unfilled fields)
- Crossed-out or corrected answers

**Handwriting Recognition**
Cursive handwriting, especially in historical forms, often defeats OCR, propagating errors to entity recognition.

**Small Dataset Size**
Only 199 forms limits training data for deep learning models, requiring transfer learning or pre-training.

## SOTA Results

**Baseline (FUNSD Paper, 2019):**
- Entity Recognition: ~60% F1
- Entity Linking: ~40% F1

**Recent SOTA (2023-2024):**
- **LayoutLMv2:** ~85% F1 (entity), ~70% F1 (linking)
- **LayoutLMv3:** ~90% F1 (entity), ~75% F1 (linking)
- **StructuralLM:** ~88% F1 (entity), ~73% F1 (linking)
- **FormNet:** ~87% F1 (entity), ~72% F1 (linking)

**Key Improvements:**
- Pre-training on large document datasets (IIT-CDIP, PubLayNet)
- Multi-modal transformers (vision + text + layout)
- Graph neural networks for entity linking
- Data augmentation and synthetic form generation

**Remaining Challenges:**
- Handwritten text recognition
- Complex multi-answer questions
- Generalization to unseen form types
- Zero-shot form understanding

## Model Approaches

**Pipeline Approach:**
1. OCR: Extract text and bounding boxes
2. Entity Recognition: Classify each text box
3. Entity Linking: Predict links using spatial + semantic features

**End-to-End Transformers:**
Models like LayoutLMv3 jointly learn all tasks:
- Vision encoder: Image patches
- Text encoder: OCR text
- Layout encoder: 2D positions
- Multi-task heads: Entity labels + link predictions

**Graph Neural Networks:**
Represent form as graph:
- Nodes: Text boxes
- Edges: Spatial relationships
- Node classification: Entity types
- Edge classification: Link existence

## Practical Applications

**Automated Form Processing**
Extract structured data from application forms, surveys, insurance claims without manual data entry.

**Government Services**
Process citizen forms for licenses, permits, registrations, tax filings.

**Healthcare**
Extract information from patient intake forms, insurance claims, medical histories.

**Legal and Compliance**
Understand contracts, agreements, disclosure forms with question-answer structure.

**HR and Recruitment**
Automate processing of job applications, employee onboarding forms.

## Dataset Advantages

**Semantic Annotations**
Beyond text extraction, captures meaning through entity types and links.

**Real-World Noise**
Authentic scanned forms with quality issues representative of actual use cases.

**Entity Linking**
First dataset to annotate relationships between form elements at scale.

**Diverse Form Types**
Applications, surveys, reports, registrations from various domains.

## Dataset Limitations

**Small Scale**
Only 199 forms; modern deep learning benefits from orders of magnitude more data.

**Domain Coverage**
Limited form types compared to real-world diversity (medical, legal, financial forms underrepresented).

**Single-Page Only**
Multi-page forms not included.

**Annotation Complexity**
Entity boundaries and link definitions can be subjective, leading to inconsistencies.

**OCR Dependency**
Most models require external OCR; truly end-to-end methods underexplored.

## See Also

- [Document Benchmarks Overview](overview.md) — Complete document benchmark landscape
- [SROIE](sroie.md) — Receipt information extraction
- [CORD](cord.md) — Hierarchical receipt parsing
- [DocVQA](docvqa.md) — Document visual question answering
- [F1 Score](../metrics/f1-precision-recall.md) — Evaluation metric
- [Document OCR Leaderboard](../leaderboards/document-ocr.md) — Current top models
