---
year: 2026
day: 10
# Only needed if you want a title other than "Advent of Code YYYY Day N"
# title: "Advent of Code YYYY Day N (practice before AoC 2026 happens)"
# Only needed if the solution isn't at src/YYYY/DayN.hs in the advent-of-code repo for whatever reason
# code: src/YYYY/DayNPart2.hs
draft: true
# To publish: set draft to false and uncomment pubDate.
# pubDate: YYYY-MM-DD
---

## Initial Thoughts

- could just use dijkstra
- but for this particular problem it might be simpler to just do a naive search
  - where for each robot you keep track of a "frontier" of all paths you're exploring
  - and just wait until you hit the `'S'` node
  - in fact I could do this for all robots simultaneously, or I could do it in sequence
  - also I could produce smaller
- then when I'm done I can just groupBy the y coord of the robots

## Code for Part 1

```haskell
-- paste from src/YYYY/DayN.hs
```

## Reflections on Part 1

<!-- Now that part 1 works, how did it go? Any silly mistakes or slow bits? -->

## Initial Thoughts on Part 2

<!-- Before writing any code for part 2, what should my approach be? Is this a simple generalisation or something much more disturbing and evil? -->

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
