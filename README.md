# Moglix_Assessment
# Longest Valid Parentheses
## Problem
Given a string containing only `'('` and `')'`, return the length of the longest valid (well-formed) parentheses substring.

### Example
**Input:** `")()())"`  
**Output:** `4`

## Approach
- Use a **Stack** to store indices.
- Push `-1` initially as a base index.
- For `'('`, push its index.
- For `')'`, pop the stack.
  - If the stack becomes empty, push the current index.
  - Otherwise, calculate the valid length as:
    ```
    length = currentIndex - stack.peek()
    ```
- Keep track of the maximum length.
---

## Dry Run
Input:
```
")()())"
```
Stack = [-1]

) → [0]
( → [0,1]
) → length = 2
( → [0,3]
) → length = 4
) → [5]

Maximum Length = 4

**Output:** `4`
---

## Complexity
- **Time:** O(n)
- **Space:** O(n)

  
