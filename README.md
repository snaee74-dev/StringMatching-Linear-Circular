# StringMatching-Linear-Circular
# DNA Pattern Matching (Linear & Circular) using KMP

**Course:** CSE 208 – Algorithm Lab | **Section:** 250_D2
**Lab Report No:** 04 – String Matching
**Name:** Sumaiya Akter Naeema | **ID:** 250002048

## Description
This project finds all occurrences of a pattern in a DNA sequence (characters `A`, `C`, `G`, `T`) using the **Knuth–Morris–Pratt (KMP)** algorithm. It supports both **linear** and **circular** matching. In a circular sequence, the last character is connected to the first character, so a match can wrap around the end.

Example: the pattern `TAC` is found in the circular sequence `ACGT` at index `3`, but not in the linear sequence.

## Features
- Linear pattern matching using KMP
- Circular pattern matching using an extended text
- Finds overlapping occurrences
- Prints 0-based indices in ascending order
- Prints `Not Found` if there is no match
- Reads input from a file

## Input Format
The file `input.txt` contains two lines:
```
<DNA sequence>
<pattern>
```
The pattern length does not exceed the sequence length.

## Sample Input / Output

**Case 1**
```
Input:
ATATAT
ATA

Output:
Linear Matching: 0 2
Circular Matching: 0 2 4
```

**Case 2**
```
Input:
ACGT
TAC

Output:
Linear Matching: Not Found
Circular Matching: 3
```

## How It Works
1. **LPS Array:** `computeLPS()` builds the Longest Prefix Suffix table of the pattern.
2. **Linear Matching:** `KMP()` scans the text once and never moves backward. After a full match, `j = lps[j-1]` is used so overlapping matches are also found.
3. **Circular Matching:** The text is extended as `C = T + first (m-1) characters of T`. KMP runs on `C`, and only indices less than `n` are accepted, so each circular position is reported once.

## Time and Space Complexity
Let `n` = length of the sequence and `m` = length of the pattern.

| Part | Time Complexity | Space Complexity |
|---|---|---|
| LPS array construction (`computeLPS`) | O(m) | O(m) |
| Linear matching (KMP) | O(n) | O(1) extra |
| Extended text construction (`strcpy` + `strncat`) | O(n + m) | O(n + m) |
| Circular matching (KMP on n + m − 1 characters) | O(n + m) | O(1) extra |
| **Overall** | **O(n + m)** | **O(n + m)** |

## KMP vs Rabin–Karp

| Feature | KMP | Rabin–Karp |
|---|---|---|
| Matching Technique | Uses the LPS table to skip comparisons | Compares rolling hash values of windows |
| Time (Best/Average) | O(n + m) | O(n + m) |
| Time (Worst) | O(n + m) | O(n × m) |
| Space | O(m) | O(1) extra |
| Collision Problem | None | Possible, needs verification |

## How to Compile and Run
```bash
gcc main.c -o dna_match
./dna_match
```
Make sure `input.txt` is in the same folder as the program.

## Project Structure
```
├── main.c        # KMP linear and circular matching
├── input.txt     # Input file (sequence and pattern)
└── README.md     # Project description
```

