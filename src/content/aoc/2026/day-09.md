---
year: 2026
day: 9
# Only needed if you want a title other than "Advent of Code YYYY Day N"
# title: "Advent of Code YYYY Day N (practice before AoC 2026 happens)"
# Only needed if the solution isn't at src/YYYY/DayN.hs in the advent-of-code repo for whatever reason
# code: src/YYYY/DayNPart2.hs
draft: true
# To publish: set draft to false and uncomment pubDate.
# pubDate: YYYY-MM-DD
---

## Initial Thoughts

<!-- Before writing any code, what should my approach be? Is this gonna be brute-forcable? -->

## Code for Part 1

```haskell
-- paste from src/YYYY/DayN.hs
```

## Reflections on Part 1

<!-- Now that part 1 works, how did it go? Any silly mistakes or slow bits? -->

## Initial Thoughts on Part 2

- there is a unique solution to this problem
- we need to make a mega loop
- so we need to NOT make little loops
- I can _maybe_ recycle my `UnionFind` from previous years to help check if we're making a loop
  - if an addition of a tile causes no cluster merge AND really does link two other tiles then that's caused a small loop
  - so we should only ever place a tile if it does not form a loop (unless it's the last tile obvs)
- even with the above I may still need backtracking
  - might be the case that there isn't a unique choice to make, in which case we'd grow trees of solutions until we hit a contradiction (a bit like how you'd solve a sudoku)
  - butttttt if nothing else this should help reduce the trees
  - I suppose I could just yolo it and see what happens if I assume backtracking won't be needed

## Code for Part 2

```haskell
-- paste from src/YYYY/DayN.hs
```

## Final Thoughts

<!-- Now that I have a correct solution how can I improve it for readability and/or speed? Also do I have any other random thoughts about the problem -->

## Final Full Solution

<!-- The tidied-up version, after getting the answer. -->

```haskell

```
