---
year: 2026
day: 4
draft: false
pubDate: 2026-12-05
---

## Initial Thoughts

- so I think I can use `chunksOf` to split each input list into chunks of size 1, 2, 3, ...
- then I find the first chunk which has no wildcards in it, or at least the one that has the fewest wildcards (perhaps excluding the final chunk which might be smaller than the others)
- and then
  - if there are no wildcards I can try building up a repeating list from one of the chunks and see if it matches everything. If it does, we win
  - if there are wildcards I guess I just build a load of candidates and see if any of them produce full matches
- and I think that's kind of it???

## Code for Part 1

```haskell
module Day4 where

import Data.Foldable (find)
import Data.List.Extra (chunksOf, minimumOn)
import Data.Maybe (fromMaybe)
import Data.Monoid (Sum (..))

part1 :: IO (Sum Int)
part1 = foldMap (Sum . getShortestSeq) <$> getInput

getInput :: IO [String]
getInput = lines <$> readFile "./fixtures/input4.txt"

getShortestSeq :: [Char] -> Int
getShortestSeq xs = fromMaybe len . find (allChunksMatch . (`chunksOf` xs)) $ [1 .. len]
  where
    len = length xs

getMostConstrainedChunk :: Int -> [[Char]] -> [Char]
getMostConstrainedChunk n = minimumOn (length . filter (== '?')) . filter ((== n) . length)

-- is there any candidate repeat unit which matches all chunks?
allChunksMatch :: [[Char]] -> Bool
allChunksMatch xs = any (\c -> all (chunksMatch c) xs) candidateRepeatUnits
  where
    mostConstrained = getMostConstrainedChunk (length . head $ xs) xs
    candidateRepeatUnits = mkCandidateRepeatUnits mostConstrained

chunksMatch :: [Char] -> [Char] -> Bool
chunksMatch xs ys = and . zipWith charsMatch xs $ ys
  where
    charsMatch :: Char -> Char -> Bool
    charsMatch '?' _ = True
    charsMatch _ '?' = True
    charsMatch x y = x == y

mkCandidateRepeatUnits :: [Char] -> [[Char]]
mkCandidateRepeatUnits ('?' : xs) = [x : ys | x <- "roygbv", ys <- mkCandidateRepeatUnits xs]
mkCandidateRepeatUnits (x : xs) = [x : ys | ys <- mkCandidateRepeatUnits xs]
mkCandidateRepeatUnits [] = [[]]
```

## Reflections on Part 1

- yeah I mean that really was it
- I'm slightly amazed that I got `mkCandidateRepeatUnits` correct so quickly, again `ghci` helped me a lot because I could experiment with it
- seems like a lot of code to do something fairly simple though
- I wonder if I could have gotten away with a simpler but less efficient strategy where I just run my `chunksMatch` over all pairs of chunks
- but you could end up with a huge list of pairs I guess

## Initial Thoughts on Part 2

- haha so yeah my point about "that's a lot of pairs" very much applies to this part 2!
- I actually think this is a very very straightforward change for me. I hope that my "find most constrained" reasoning will ensure that we never make a massive candidate list or anything
- let's see how this goes!
- ok that did NOT go well, my `mostConstrained` thing doesn't seem to help enough

So a different approach is needed:

- I think I can fold over my chunks
- So if the chunks match, then great, and if we combine a `'?'` with a real char, we return the real char to make matching harder as we go
- So I need a function like
  ```haskell
  mergeChunks :: [Char] -> [Char] -> Maybe [Char]
  ```
  where if we don't match we return `Nothing`
- then I just blast this function through an appropriate fold and all should be well

## Code for Part 2

```haskell
module Day4 where

import Control.Monad (foldM)
import Data.Foldable (find)
import Data.List.Extra (chunksOf)
import Data.Maybe (fromMaybe, isJust)
import Data.Monoid (Sum (..))

part1 :: IO (Sum Int)
part1 = foldMap (Sum . getShortestSeq) <$> getInput

part2 :: IO Int
part2 = getShortestSeq . concat <$> getInput

getShortestSeq :: [Char] -> Int
getShortestSeq xs = fromMaybe len . find (isJust . mergeAllChunks . (`chunksOf` xs)) $ [1 .. len]
  where
    len = length xs

-- there's surely a version of foldM that I can just use on a list without feeding in an initial value
mergeAllChunks :: [[Char]] -> Maybe [Char]
mergeAllChunks [] = Nothing
mergeAllChunks (x : xs) = foldM mergeChunks x xs

mergeChunks :: [Char] -> [Char] -> Maybe [Char]
mergeChunks xs ys = sequence . zipWith mergeChars xs $ ys

mergeChars :: Char -> Char -> Maybe Char
mergeChars '?' y = Just y
mergeChars x '?' = Just x
mergeChars x y | x == y = Just x
mergeChars _ _ = Nothing

getInput :: IO [String]
getInput = lines <$> readFile "./fixtures/input4.txt"
```

## Final Thoughts

- my idea for part 1 was one that doesn't scale well at all lol
- indeed anything that generates a load of combinations is usually a bad idea
- but for whatever reason it's what felt most natural to me at the time
- until I realised that I could just merge all my chunks together!
- I likely could have defined some `Monoid` instance for my chunk merging but didn't for whatever reason
  - neutral element would be `repeat '?'`, which I've used as the initial value for my fold below
- from day 5 I realise I can use `until` rather than `find` for this sort of thing, and I do prefer it

## Final Full Solution

```haskell
module Day4 where

import Control.Monad (foldM)
import Data.List.Extra (chunksOf)
import Data.Maybe (isJust)
import Data.Monoid (Sum (..))

part1 :: IO (Sum Int)
part1 = foldMap (Sum . getShortestSeq) <$> getInput

part2 :: IO Int
part2 = getShortestSeq . concat <$> getInput

getShortestSeq :: [Char] -> Int
getShortestSeq xs = until (isJust . mergeAllChunks . (`chunksOf` xs)) (+ 1) (1)

mergeAllChunks :: [[Char]] -> Maybe [Char]
mergeAllChunks [] = Nothing
mergeAllChunks xs = foldM mergeChunks (repeat '?') xs

mergeChunks :: [Char] -> [Char] -> Maybe [Char]
mergeChunks xs = sequence . zipWith mergeChars xs

mergeChars :: Char -> Char -> Maybe Char
mergeChars '?' y = Just y
mergeChars x '?' = Just x
mergeChars x y | x == y = Just x
mergeChars _ _ = Nothing

getInput :: IO [String]
getInput = lines <$> readFile "./fixtures/input4.txt"
```
