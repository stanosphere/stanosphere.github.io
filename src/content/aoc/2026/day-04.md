---
year: 2026
day: 4
draft: false
pubDate: 2026-12-04
---

## Initial Thoughts

- so I think I can use `chunksOf` to split each input list into chunks of 1,2,3,...
- then I find the first chunk which has no wildcards in it, or at least the one that has the fewest wildcards (perhaps excluding the final chunk which might be smaller than the others)
- and then
  - if there are no wildcards I can try building up a repeating list from one of the chunks and so if it matches
  - if there are wild cards I guess i just build a load of candidates and see if any of them produce full matches
- and I think that's kind of it???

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
