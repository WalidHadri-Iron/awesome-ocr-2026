# Edit Distance

> Levenshtein distance: the fundamental string similarity metric measuring minimum single-character edits to transform one string into another.

## Definition

**Edit distance** (Levenshtein distance) is the minimum number of single-character operations—insertions, deletions, and substitutions—required to transform one string into another. Introduced by Vladimir Levenshtein in 1965, it's the foundational metric underlying CER, WER, ANLS, and many other text comparison measures. Edit distance quantifies string dissimilarity: distance 0 means identical strings, larger distances indicate greater differences.

The algorithm computes optimal alignment between two strings using dynamic programming, finding the cheapest sequence of operations where each insertion, deletion, or substitution costs 1. Unlike simple character-by-character comparison, edit distance accounts for misalignments: if one string has extra characters, insertions/deletions adjust the alignment to minimize total cost.

## Formula

### Recursive Definition

```
Let edit_dist(i, j) be the edit distance between the first i characters
of string A and the first j characters of string B.

Base cases:
edit_dist(0, j) = j  (j insertions to create B from empty string)
edit_dist(i, 0) = i  (i deletions to make A empty)

Recursive case (i > 0, j > 0):
If A[i] == B[j]:
    edit_dist(i, j) = edit_dist(i-1, j-1)  # Match, no operation needed
Else:
    edit_dist(i, j) = 1 + min(
        edit_dist(i-1, j),     # Deletion from A
        edit_dist(i, j-1),     # Insertion into A
        edit_dist(i-1, j-1)    # Substitution
    )
```

### Dynamic Programming Matrix

For strings A (length m) and B (length n), create (m+1) × (n+1) matrix where entry (i, j) stores edit distance between A[0..i) and B[0..j).

**Example:**
```
A = "kitten"
B = "sitting"

    ""  s  i  t  t  i  n  g
""   0  1  2  3  4  5  6  7
k    1  1  2  3  4  5  6  7
i    2  2  1  2  3  4  5  6
t    3  3  2  1  2  3  4  5
t    4  4  3  2  1  2  3  4
e    5  5  4  3  2  2  3  4
n    6  6  5  4  3  3  2  3

Edit distance = 3 (bottom-right cell)
Operations: substitute k→s, substitute e→i, insert g
```

## Python Implementation

### Basic Implementation

```python
def edit_distance(s1, s2):
    """
    Compute Levenshtein distance between two strings.
    """
    m, n = len(s1), len(s2)
    
    # Create DP table
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    
    # Initialize base cases
    for i in range(m + 1):
        dp[i][0] = i
    for j in range(n + 1):
        dp[0][j] = j
    
    # Fill DP table
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if s1[i-1] == s2[j-1]:
                dp[i][j] = dp[i-1][j-1]  # Match
            else:
                dp[i][j] = 1 + min(
                    dp[i-1][j],     # Deletion
                    dp[i][j-1],     # Insertion
                    dp[i-1][j-1]    # Substitution
                )
    
    return dp[m][n]

# Example
s1 = "kitten"
s2 = "sitting"
print(edit_distance(s1, s2))  # Output: 3
```

### Space-Optimized Implementation

```python
def edit_distance_optimized(s1, s2):
    """
    Space-optimized version using O(min(m,n)) space.
    """
    # Ensure s1 is the shorter string
    if len(s1) > len(s2):
        s1, s2 = s2, s1
    
    m, n = len(s1), len(s2)
    prev_row = list(range(n + 1))
    
    for i in range(1, m + 1):
        curr_row = [i]
        for j in range(1, n + 1):
            if s1[i-1] == s2[j-1]:
                curr_row.append(prev_row[j-1])
            else:
                curr_row.append(1 + min(
                    prev_row[j],      # Deletion
                    curr_row[j-1],    # Insertion
                    prev_row[j-1]     # Substitution
                ))
        prev_row = curr_row
    
    return prev_row[n]
```

### Using editdistance Library (Fastest)

```python
import editdistance

s1 = "kitten"
s2 = "sitting"
distance = editdistance.eval(s1, s2)
print(distance)  # Output: 3
```

### With Operation Backtrace

```python
def edit_distance_with_ops(s1, s2):
    """
    Return distance and sequence of operations.
    """
    m, n = len(s1), len(s2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    
    # Build DP table
    for i in range(m + 1):
        dp[i][0] = i
    for j in range(n + 1):
        dp[0][j] = j
    
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if s1[i-1] == s2[j-1]:
                dp[i][j] = dp[i-1][j-1]
            else:
                dp[i][j] = 1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])
    
    # Backtrace to find operations
    ops = []
    i, j = m, n
    while i > 0 or j > 0:
        if i == 0:
            ops.append(f"Insert '{s2[j-1]}'")
            j -= 1
        elif j == 0:
            ops.append(f"Delete '{s1[i-1]}'")
            i -= 1
        elif s1[i-1] == s2[j-1]:
            i -= 1
            j -= 1
        else:
            if dp[i][j] == dp[i-1][j-1] + 1:
                ops.append(f"Substitute '{s1[i-1]}' → '{s2[j-1]}'")
                i -= 1
                j -= 1
            elif dp[i][j] == dp[i-1][j] + 1:
                ops.append(f"Delete '{s1[i-1]}'")
                i -= 1
            else:
                ops.append(f"Insert '{s2[j-1]}'")
                j -= 1
    
    ops.reverse()
    return dp[m][n], ops

# Example
distance, operations = edit_distance_with_ops("kitten", "sitting")
print(f"Distance: {distance}")
print("Operations:")
for op in operations:
    print(f"  {op}")
```

## When to Use

### Direct Applications

**1. Spell Checking**
Find closest dictionary word to misspelled input using minimum edit distance.

**2. DNA Sequence Alignment**
Measure similarity between genetic sequences (bioinformatics).

**3. Plagiarism Detection**
Identify similar text passages despite minor modifications.

**4. OCR Evaluation**
Foundation for CER and WER metrics (see [CER-WER page](cer-wer.md)).

### As Building Block

**ANLS (Document VQA)**
Normalized edit distance with threshold (see [ANLS page](anls.md)).

**Fuzzy String Matching**
Libraries like fuzzywuzzy use edit distance for similarity scoring.

**Record Linkage**
Match database records despite typos or formatting differences.

## Example Walkthrough

**String 1:** "Saturday"
**String 2:** "Sunday"

**Step-by-Step DP Table:**

```
      ""  S  u  n  d  a  y
""     0  1  2  3  4  5  6
S      1  0  1  2  3  4  5
a      2  1  1  2  3  3  4
t      3  2  2  2  3  4  4
u      4  3  2  3  3  4  5
r      5  4  3  3  4  4  5
d      6  5  4  4  3  4  5
a      7  6  5  5  4  3  4
y      8  7  6  6  5  4  3
```

**Edit Distance:** 3

**Operations:**
1. Delete 'a' (position 2): "Saturday" → "Sturday"
2. Delete 't' (position 3): "Sturday" → "Surday"
3. Delete 'r' (position 4): "Surday" → "Sunday"

Alternative sequence (same cost):
1. Substitute 'a' → 'u': "Saturday" → "Stturday"
2. Delete 't': "Stturday" → "Sturday"  
3. Delete 'r': "Sturday" → "Sunday"

## Limitations

**1. Equal Operation Costs**
Standard edit distance assigns cost 1 to all operations. Real-world scenarios may need weighted costs:
- Keyboard proximity: 'e' → 'r' (adjacent keys) should cost less than 'e' → 'z'
- OCR confusions: 'o' → '0' common, should cost less

**2. No Transposition Support**
"abc" → "acb" requires 2 operations (substitute + substitute), but it's just one transposition.

**Damerau-Levenshtein distance** adds transposition as single operation.

**3. Ordering Sensitivity**
"abc" vs "cba" has edit distance 2, even though they're anagrams with same character counts.

**4. Context Ignorance**
"I saw a saw" → "I see a saw": edit distance same for both "saw" → "see" changes, but semantically one is verb, one is noun.

**5. Computational Cost**
O(m×n) time and space. For long strings (documents), can be expensive.

## Variants

### Damerau-Levenshtein Distance

Adds transpositions as single operation:
- "abc" → "acb": distance 1 (transposition) vs. 2 (standard Levenshtein)

```python
def damerau_levenshtein(s1, s2):
    """Damerau-Levenshtein distance with transpositions."""
    # Implementation omitted for brevity
    # Available in libraries like pyxdameraulevenshtein
    pass
```

### Weighted Edit Distance

Different costs for different operations:
```python
def weighted_edit_distance(s1, s2, insert_cost=1, delete_cost=1, sub_cost=1):
    """Edit distance with customizable operation costs."""
    m, n = len(s1), len(s2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    
    for i in range(m + 1):
        dp[i][0] = i * delete_cost
    for j in range(n + 1):
        dp[0][j] = j * insert_cost
    
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if s1[i-1] == s2[j-1]:
                dp[i][j] = dp[i-1][j-1]
            else:
                dp[i][j] = min(
                    dp[i-1][j] + delete_cost,
                    dp[i][j-1] + insert_cost,
                    dp[i-1][j-1] + sub_cost
                )
    
    return dp[m][n]
```

### Hamming Distance

Special case for equal-length strings, only substitutions:
```python
def hamming_distance(s1, s2):
    """Count differing positions (equal-length strings only)."""
    if len(s1) != len(s2):
        raise ValueError("Strings must have equal length")
    return sum(c1 != c2 for c1, c2 in zip(s1, s2))
```

## See Also

- [CER and WER](cer-wer.md) — Metrics built on edit distance
- [ANLS](anls.md) — Normalized edit distance for document VQA
- [Metrics Overview](overview.md) — Complete metrics landscape
- [Scene Text Recognition](../scene-text-benchmarks/overview.md) — Benchmarks using edit distance
