# TEDS (Tree Edit Distance Score)

> Metric for evaluating table structure recognition that compares predicted and ground truth tables as HTML trees, measuring both structure and content accuracy.

| Property | Value |
|----------|-------|
| **Full Name** | Tree Edit Distance-based Similarity |
| **Introduced** | 2019 |
| **Authors** | Zhong et al. |
| **Range** | [0, 1], higher is better |
| **Primary Use** | Table structure recognition, document parsing |
| **Paper** | ["Image-based table recognition: data, model, and evaluation"](https://arxiv.org/abs/1911.10683) |
| **Variants** | TEDS, TEDS-S (structure-only) |

## Definition

TEDS (Tree Edit Distance-based Similarity) is a metric for evaluating how accurately a model recognizes table structure and content from images. Unlike traditional metrics that treat tables as flat text or measure only cell-level accuracy, TEDS models tables as hierarchical tree structures (typically HTML) and computes the edit distance between predicted and ground truth trees.

The key insight behind TEDS is that tables have inherent structure: rows contain cells, cells may span multiple columns or rows, and the spatial relationships between cells carry meaning. A good table recognition system must correctly identify not just the cell contents but also the structural relationships. TEDS captures both dimensions by representing tables as trees where nodes encode structure (`<table>`, `<tr>`, `<td>`, `rowspan`, `colspan`) and leaf nodes contain cell text.

Introduced by Zhong et al. in 2019 for the TableBank benchmark, TEDS has become the standard evaluation metric for table structure recognition tasks. It provides a single score that balances structure correctness and content accuracy, making it ideal for end-to-end table understanding systems that must extract both layout and text from document images.

## Formula

### Tree Edit Distance

The tree edit distance between two trees T_a and T_b is the minimum cost of operations needed to transform T_a into T_b. Operations include:

1. **Delete a node:** Remove a node and connect its children to its parent
2. **Insert a node:** Add a node between an existing node and its children
3. **Substitute a node:** Change a node's label or attributes

```
TreeEditDistance(T_a, T_b) = minimum cost of operations to transform T_a into T_b
```

### TEDS Formula

TEDS normalizes tree edit distance by the size of the larger tree:

```
TEDS(T_a, T_b) = 1 - (EditDistance(T_a, T_b) / max(|T_a|, |T_b|))
```

Where:
- `EditDistance(T_a, T_b)` is the tree edit distance
- `|T|` is the number of nodes in tree T (including structure and text nodes)
- Result range: [0, 1], where 1 = perfect match, 0 = completely different

### TEDS-S (Structure-Only)

TEDS-S evaluates only structural similarity by removing text content from nodes before comparison:

```
TEDS-S(T_a, T_b) = TEDS(RemoveText(T_a), RemoveText(T_b))
```

This variant isolates structure recognition from OCR errors, useful for evaluating structure extraction independently.

## Python Implementation

### Using APTED Algorithm

```python
from apted import APTED
from apted.helpers import Tree

class TableNode:
    """Node in a table tree structure."""
    def __init__(self, tag, text='', attributes=None):
        self.tag = tag
        self.text = text
        self.attributes = attributes or {}
        self.children = []

    def add_child(self, child):
        self.children.append(child)
        return child

def html_to_tree(html_string):
    """Convert HTML table to tree structure."""
    from bs4 import BeautifulSoup
    soup = BeautifulSoup(html_string, 'html.parser')

    def build_tree(element):
        # Create node with tag name
        node_label = element.name if element.name else str(element)

        # Add attributes to label
        if hasattr(element, 'attrs'):
            for key, value in element.attrs.items():
                node_label += f":{key}={value}"

        # Add text content
        if element.string and element.string.strip():
            node_label += f"|{element.string.strip()}"

        # Build APTED tree format: {label{children}}
        children = [build_tree(child) for child in element.children
                   if hasattr(child, 'name')]

        if children:
            return Tree(node_label).from_text(f"{{{node_label}}}")
        return Tree(node_label)

    table = soup.find('table')
    return build_tree(table) if table else Tree('empty')


def teds_score(pred_html, gt_html):
    """
    Compute TEDS score between predicted and ground truth HTML tables.

    Args:
        pred_html: Predicted table as HTML string
        gt_html: Ground truth table as HTML string

    Returns:
        TEDS score in [0, 1]
    """
    # Convert HTML to tree structures
    pred_tree = html_to_tree(pred_html)
    gt_tree = html_to_tree(gt_html)

    # Compute tree edit distance
    apted = APTED(pred_tree, gt_tree)
    distance = apted.compute_edit_distance()

    # Count nodes in each tree
    pred_size = len(list(pred_tree.iter()))
    gt_size = len(list(gt_tree.iter()))
    max_size = max(pred_size, gt_size)

    if max_size == 0:
        return 1.0  # Both trees empty

    # Compute TEDS
    teds = 1.0 - (distance / max_size)
    return max(0.0, teds)  # Clamp to [0, 1]


def teds_score_structure_only(pred_html, gt_html):
    """
    Compute TEDS-S (structure-only) score.
    Removes text content before comparison.
    """
    from bs4 import BeautifulSoup

    def remove_text(html):
        soup = BeautifulSoup(html, 'html.parser')
        # Remove text but keep structure
        for element in soup.find_all(text=True):
            element.extract()
        return str(soup)

    pred_structure = remove_text(pred_html)
    gt_structure = remove_text(gt_html)

    return teds_score(pred_structure, gt_structure)
```

### Complete Implementation with Table Representation

```python
from bs4 import BeautifulSoup
from typing import List, Tuple
import numpy as np

class TableTreeNode:
    """Node representing part of a table structure."""
    def __init__(self, tag: str, attrs: dict = None, text: str = ''):
        self.tag = tag
        self.attrs = attrs or {}
        self.text = text.strip()
        self.children: List[TableTreeNode] = []

    def __repr__(self):
        attr_str = ','.join(f"{k}={v}" for k, v in self.attrs.items())
        content = f"{self.tag}"
        if attr_str:
            content += f"[{attr_str}]"
        if self.text:
            content += f":'{self.text[:20]}...'" if len(self.text) > 20 else f":'{self.text}'"
        return content

    def size(self):
        """Count total nodes in subtree."""
        return 1 + sum(child.size() for child in self.children)


def parse_html_table(html: str) -> TableTreeNode:
    """Parse HTML table into tree structure."""
    soup = BeautifulSoup(html, 'html.parser')

    def parse_element(elem):
        if isinstance(elem, str):
            return TableTreeNode('text', text=elem)

        # Extract attributes relevant to table structure
        attrs = {}
        if 'colspan' in elem.attrs:
            attrs['colspan'] = elem.attrs['colspan']
        if 'rowspan' in elem.attrs:
            attrs['rowspan'] = elem.attrs['rowspan']

        # Get text content (only direct text, not from children)
        text = ''
        if elem.string:
            text = elem.string.strip()

        node = TableTreeNode(elem.name, attrs, text)

        # Recursively parse children
        for child in elem.children:
            if child.name:  # Skip pure text nodes at this level
                node.children.append(parse_element(child))
            elif isinstance(child, str) and child.strip():
                node.text = child.strip()

        return node

    table = soup.find('table')
    if not table:
        return TableTreeNode('empty')

    return parse_element(table)


def tree_edit_distance(tree1: TableTreeNode, tree2: TableTreeNode) -> int:
    """
    Compute tree edit distance using dynamic programming.
    Simplified implementation - for production use APTED or zss library.
    """
    # For simplicity, use a recursive approach with memoization
    # In production, use APTED or zss library for efficiency

    def node_cost(n1: TableTreeNode, n2: TableTreeNode) -> int:
        """Cost of substituting n1 with n2."""
        if n1.tag != n2.tag:
            return 1
        if n1.attrs != n2.attrs:
            return 1
        if n1.text != n2.text:
            return 1
        return 0

    def recursive_distance(t1: TableTreeNode, t2: TableTreeNode, memo: dict) -> int:
        key = (id(t1), id(t2))
        if key in memo:
            return memo[key]

        # Base cases
        if not t1.children and not t2.children:
            result = node_cost(t1, t2)
        elif not t1.children:
            result = 1 + sum(child.size() for child in t2.children)
        elif not t2.children:
            result = 1 + sum(child.size() for child in t1.children)
        else:
            # Recursive case: match children optimally
            costs = []

            # Delete from t1
            for i, child1 in enumerate(t1.children):
                remaining1 = [c for j, c in enumerate(t1.children) if j != i]
                cost = child1.size() + recursive_distance(
                    TableTreeNode(t1.tag, t1.attrs, t1.text),
                    t2, memo
                )
                costs.append(cost)

            # Insert into t1
            for child2 in t2.children:
                cost = child2.size()
                costs.append(cost)

            # Match children
            if t1.children and t2.children:
                match_cost = node_cost(t1, t2)
                for child1, child2 in zip(t1.children, t2.children):
                    match_cost += recursive_distance(child1, child2, memo)
                costs.append(match_cost)

            result = min(costs) if costs else node_cost(t1, t2)

        memo[key] = result
        return result

    return recursive_distance(tree1, tree2, {})


def compute_teds(pred_html: str, gt_html: str, structure_only: bool = False) -> float:
    """
    Compute TEDS score for table recognition evaluation.

    Args:
        pred_html: Predicted table HTML
        gt_html: Ground truth table HTML
        structure_only: If True, compute TEDS-S (ignore text content)

    Returns:
        TEDS score in [0, 1]
    """
    # Parse HTML to trees
    pred_tree = parse_html_table(pred_html)
    gt_tree = parse_html_table(gt_html)

    # Remove text for structure-only evaluation
    if structure_only:
        def remove_text_recursive(node):
            node.text = ''
            for child in node.children:
                remove_text_recursive(child)
        remove_text_recursive(pred_tree)
        remove_text_recursive(gt_tree)

    # Compute tree edit distance
    distance = tree_edit_distance(pred_tree, gt_tree)

    # Normalize by max tree size
    max_size = max(pred_tree.size(), gt_tree.size())

    if max_size == 0:
        return 1.0

    teds = 1.0 - (distance / max_size)
    return max(0.0, min(1.0, teds))
```

### Batch Evaluation

```python
def evaluate_teds(predictions: List[str], ground_truths: List[str]) -> dict:
    """
    Evaluate TEDS and TEDS-S for a dataset.

    Returns:
        Dictionary with TEDS and TEDS-S scores
    """
    teds_scores = []
    teds_s_scores = []

    for pred, gt in zip(predictions, ground_truths):
        try:
            teds = compute_teds(pred, gt, structure_only=False)
            teds_s = compute_teds(pred, gt, structure_only=True)
            teds_scores.append(teds)
            teds_s_scores.append(teds_s)
        except Exception as e:
            print(f"Error processing table: {e}")
            teds_scores.append(0.0)
            teds_s_scores.append(0.0)

    return {
        'TEDS': np.mean(teds_scores),
        'TEDS-S': np.mean(teds_s_scores),
        'TEDS_std': np.std(teds_scores),
        'TEDS-S_std': np.std(teds_s_scores)
    }
```

## When to Use

### Appropriate Scenarios

**Table Structure Recognition**
Evaluating systems that detect table layouts and extract structure (rows, columns, spanning cells) from document images.

**End-to-End Table Extraction**
When both structure detection and OCR are evaluated together. TEDS captures both dimensions.

**Document Parsing Benchmarks**
For datasets like TableBank, PubTabNet, FinTabNet where tables are represented as HTML.

**Comparing Table Extraction Systems**
TEDS provides a single metric for comparing different approaches (detection-based, segmentation-based, end-to-end).

### When NOT to Use

**Pure OCR Tasks**
If table structure is given and only cell text needs extraction, use CER/WER instead.

**Non-Tabular Structured Data**
For lists, forms, or other layouts, TEDS may not capture the right structural properties.

**Cell-Level Accuracy**
If you need per-cell precision/recall, use cell-level F1 scores instead of or in addition to TEDS.

**Tables Without Clear HTML Mapping**
For tables with complex visual layouts that don't map cleanly to HTML (nested structures, floating elements), TEDS may not be appropriate.

## Example

### Example 1: Perfect Match

**Ground Truth:**
```html
<table>
  <tr>
    <td>Name</td>
    <td>Age</td>
  </tr>
  <tr>
    <td>Alice</td>
    <td>30</td>
  </tr>
</table>
```

**Prediction:** (identical)

```python
Tree structure:
table
├── tr
│   ├── td: "Name"
│   └── td: "Age"
└── tr
    ├── td: "Alice"
    └── td: "30"

Nodes: 9 (1 table + 2 tr + 4 td + 2 text)
Edit Distance: 0
TEDS = 1 - (0 / 9) = 1.0
```

### Example 2: OCR Error (Structure Correct)

**Ground Truth:**
```html
<table>
  <tr><td>Alice</td><td>30</td></tr>
</table>
```

**Prediction:** (OCR error in name)
```html
<table>
  <tr><td>Alise</td><td>30</td></tr>
</table>
```

```python
Structure: Identical
Only difference: "Alice" vs "Alise" (1 text node difference)

Nodes: 5
Edit Distance: 1 (substitute text)
TEDS = 1 - (1 / 5) = 0.80

TEDS-S (structure only):
Remove text → structures identical
TEDS-S = 1.0
```

This shows TEDS-S isolates structure from OCR errors.

### Example 3: Structure Error (Missing Cell)

**Ground Truth:**
```html
<table>
  <tr>
    <td>Name</td>
    <td>Age</td>
    <td>City</td>
  </tr>
</table>
```

**Prediction:** (missing one cell)
```html
<table>
  <tr>
    <td>Name</td>
    <td>Age</td>
  </tr>
</table>
```

```python
Ground truth nodes: 5 (table + tr + 3 td)
Prediction nodes: 4 (table + tr + 2 td)

Operations needed:
- Insert 1 td node with "City"

Edit Distance: 2 (insert td + insert text)
Max nodes: 5
TEDS = 1 - (2 / 5) = 0.60

TEDS-S = 0.60 (same, structure error persists)
```

### Example 4: Rowspan Difference

**Ground Truth:**
```html
<table>
  <tr>
    <td rowspan="2">Name</td>
    <td>Age</td>
  </tr>
  <tr>
    <td>30</td>
  </tr>
</table>
```

**Prediction:** (incorrect rowspan)
```html
<table>
  <tr>
    <td>Name</td>
    <td>Age</td>
  </tr>
  <tr>
    <td>Name</td>
    <td>30</td>
  </tr>
</table>
```

```python
Structural difference: rowspan=2 vs two separate cells

Edit operations:
- Remove rowspan attribute from first "Name" cell
- Insert new "Name" cell in second row

Significant structural penalty due to attribute and node differences
TEDS ≈ 0.70-0.75 depending on implementation
```

### Example 5: Complete Walkthrough

**Ground Truth:**
```html
<table>
  <tr>
    <th>Product</th>
    <th>Price</th>
  </tr>
  <tr>
    <td>Widget A</td>
    <td>$10</td>
  </tr>
  <tr>
    <td>Widget B</td>
    <td>$20</td>
  </tr>
</table>
```

**Prediction:** (th→td, OCR error in price)
```html
<table>
  <tr>
    <td>Product</td>
    <td>Price</td>
  </tr>
  <tr>
    <td>Widget A</td>
    <td>$1O</td>
  </tr>
  <tr>
    <td>Widget B</td>
    <td>$20</td>
  </tr>
</table>
```

```python
Differences:
1. th → td (2 substitutions)
2. "$10" → "$1O" (1 text substitution)

Ground truth tree size: 13 nodes
(1 table + 3 tr + 2 th + 6 td + text)

Edit Distance: 3
TEDS = 1 - (3 / 13) = 0.769

TEDS-S (structure only):
Only th → td difference remains
Edit Distance: 2
TEDS-S = 1 - (2 / 13) = 0.846
```

## Limitations

### Computationally Expensive

Tree edit distance has O(n³) time complexity for trees with n nodes. Large tables (50+ rows) can be slow to evaluate. Optimized algorithms like APTED reduce this but remain more expensive than flat metrics.

### HTML-Specific

TEDS assumes tables can be represented as HTML. This works well for born-digital documents but may not capture visual properties of hand-drawn or artistic tables.

### Sensitive to Representation Choices

How you encode the table in HTML affects TEDS scores:
- Should empty cells be explicit `<td></td>` or omitted?
- Should whitespace be normalized?
- Should CSS classes be included?

Different implementations may produce different scores.

### Rowspan/Colspan Complexity

Tables with merged cells are complex to evaluate. A small structural error in rowspan propagates to affect multiple cells, sometimes over-penalizing minor mistakes.

### No Spatial Information

TEDS doesn't consider the visual layout—only the logical structure. Two tables with identical HTML but very different visual appearances receive the same score.

### Text vs. Structure Trade-off

TEDS combines structure and content in a single score. A model with perfect structure but poor OCR scores the same as one with poor structure but good OCR. TEDS-S addresses this partially but requires reporting multiple metrics.

## Comparison with Similar Metrics

### TEDS vs. Cell-Level F1

**Cell-Level F1:** Treats each cell as a detection instance, computes precision/recall.

**TEDS:** Holistic structural similarity.

**Trade-off:** F1 easier to interpret per-cell; TEDS captures hierarchical relationships.

### TEDS vs. CER on Linearized Tables

**CER:** Flatten table to text sequence, compute character error rate.

**TEDS:** Preserve structure explicitly.

**Advantage:** TEDS understands row/column relationships; CER treats tables as text.

### TEDS vs. Exact Match

**Exact Match:** Binary (correct or incorrect table).

**TEDS:** Continuous score with partial credit.

**Use case:** Exact match for simple tables; TEDS for complex real-world scenarios.

### TEDS vs. GriTS (Graph-Based Metric)

**GriTS:** Models tables as graphs with adjacency relationships.

**TEDS:** Models tables as trees with hierarchical relationships.

**Comparison:** GriTS captures spatial adjacency; TEDS captures logical structure. Both are complementary.

## Best Practices

### Consistent HTML Normalization

Normalize HTML before computing TEDS:
```python
def normalize_table_html(html: str) -> str:
    """Normalize HTML for consistent TEDS computation."""
    from bs4 import BeautifulSoup
    soup = BeautifulSoup(html, 'html.parser')

    # Remove whitespace-only text nodes
    for text_node in soup.find_all(text=True):
        if not text_node.strip():
            text_node.extract()

    # Normalize cell text
    for cell in soup.find_all(['td', 'th']):
        if cell.string:
            cell.string = ' '.join(cell.string.split())

    # Sort attributes for consistency
    for tag in soup.find_all():
        tag.attrs = dict(sorted(tag.attrs.items()))

    return str(soup)
```

### Report Both TEDS and TEDS-S

Always report both to separate structure and content:
```python
results = {
    'TEDS': compute_teds(pred, gt, structure_only=False),
    'TEDS-S': compute_teds(pred, gt, structure_only=True)
}
```

### Handle Edge Cases

```python
def safe_teds(pred_html: str, gt_html: str) -> float:
    """TEDS computation with error handling."""
    try:
        return compute_teds(pred_html, gt_html)
    except Exception as e:
        print(f"TEDS computation failed: {e}")
        return 0.0  # Or handle differently based on use case
```

### Use Efficient Libraries

For large-scale evaluation, use optimized libraries:
```python
# APTED for tree edit distance
from apted import APTED, Config
from apted.helpers import Tree

# Or zss library
from zss import simple_distance, Node
```

## Implementation in Popular Libraries

### TableRecognitionMetric Library

```python
# Install: pip install table-recognition-metric
from table_recognition_metric import TEDS

teds_metric = TEDS()
score = teds_metric.compute(pred_html, gt_html)
```

### MMOCR (OpenMMLab)

```python
from mmocr.evaluation.metrics import TEDSMetric

teds_metric = TEDSMetric()
results = teds_metric.compute(predictions=pred_list, references=gt_list)
```

## Historical Context

**2019:** TEDS introduced by Zhong et al. in "Image-based table recognition: data, model, and evaluation" for TableBank benchmark.

**2020:** Adopted by PubTabNet and FinTabNet benchmarks as primary evaluation metric.

**2021:** ICDAR 2021 competitions use TEDS for table structure recognition tasks.

**2023-2024:** Extended variants (GriTS, TEDS-S) proposed to address limitations and capture different aspects of table understanding.

**2025:** Standard metric for document parsing benchmarks evaluating table extraction capabilities.

## See Also

- [ANLS](anls.md) — Metric for document VQA with OCR errors
- [Edit Distance](edit-distance.md) — String-based edit distance foundation
- [F1, Precision, Recall](f1-precision-recall.md) — Cell-level table evaluation
- [Document Benchmarks Overview](../document-benchmarks/overview.md) — Datasets using TEDS
- [Document OCR Leaderboard](../leaderboards/document-ocr.md) — Models ranked by TEDS scores
- [CER and WER](cer-wer.md) — Alternative text-based metrics
