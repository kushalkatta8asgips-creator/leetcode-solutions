# LeetCode Progress Tracker

**Student:** Kushal Katta (`R25EI024`)  
**Language:** C  
**Completed:** 8 / 8 problems (100%)

## Topic Checklist

- [x] **Arrays** (2 / 2)
- [x] **Strings** (2 / 2)
- [x] **Linked List** (2 / 2)
- [x] **Stacks and Queues** (2 / 2)

## Submission Log

| # | Problem | Folder | Approach | Testcases | Runtime | Memory | Time / Space | Date |
| :---: | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| 1 | Two Sum (#1) | `arrays/` | Nested loop pair search | Cases 1–3 passed | 0 ms (sample) | — | O(n²) / O(1) | Dec 18, 2026 |
| 2 | Contains Duplicate (#217) | `arrays/` | In-place `qsort` + adjacent check | 80 / 80 | 60 ms (24.22%) | 18.98 MB (80.09%) | O(n log n) / O(1) | Dec 18, 2026 |
| 3 | Valid Anagram (#242) | `strings/` | 26-letter frequency difference array | 56 / 56 | 0 ms (100.00%) | 8.60 MB (94.90%) | O(n) / O(1) | Dec 18, 2026 |
| 4 | Valid Palindrome (#125) | `strings/` | Two pointers skipping non-alphanumeric | 494 / 494 | 1 ms (43.95%) | 9.06 MB (57.01%) | O(n) / O(1) | Dec 18, 2026 |
| 5 | Reverse Linked List (#206) | `linked-list/` | Iterative `prev`/`curr`/`next` reversal | 28 / 28 | 0 ms (100.00%) | 11.12 MB (40.26%) | O(n) / O(1) | Dec 18, 2026 |
| 6 | Merge Two Sorted Lists (#21) | `linked-list/` | Dummy head in-place merge | 208 / 208 | 0 ms (100.00%) | 11.40 MB (16.22%) | O(n+m) / O(1) | Dec 18, 2026 |
| 7 | Valid Parentheses (#20) | `stacks and queues/` | Dynamic char stack bracket match | 103 / 103 | 0 ms (100.00%) | 8.64 MB (56.39%) | O(n) / O(n) | Dec 18, 2026 |
| 8 | Min Stack (#155) | `stacks and queues/` | Dual-array stack tracking minimums | 46 / 46 | 227 ms (41.24%) | 112.97 MB (52.93%) | O(1)/op / O(n) | Dec 18, 2026 |

## Key Takeaways

- Practiced manual memory management (`malloc` / `free`) and pointer safety in C.
- Used `qsort` comparators carefully to avoid integer overflow (`(x > y) - (x < y)`).
- Achieved **0 ms (Beats 100.00%)** on 4 out of 8 problems with clean iterative solutions.
