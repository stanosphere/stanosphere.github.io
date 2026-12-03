---
year: 2026
day: 3
draft: false
pubDate: 2026-12-03
---

## Initial Thoughts

- so we have our first grid puzzle!
- all we really care about is the positions of the trees, so I can maybe build a `Set Coord` for the positions
- for each tree I can iterate out to the right and down and check if the `Set` of trees I have contains the other 3 coords that would constitute a square
- this will avoid over counting the squares too, so I think I won't need to do any fancy deduplication (not that deduping would be that hard if I stored sufficient info about each square I found which I guess would be top left corner and size)
- oh and to figure out how far left and right we can go I can just take the maximal tree position I guess, there will surely be other ways to cut down this search
- my input has ~1500 trees which isn't too bad
- I sure hope part 2 doesn't make me like expand the grid to be 1000x bigger or something lol

## Code for Part 1

```haskell
module Day3 where

import Data.Monoid (Sum (..))
import qualified Data.Set as S

type Coord = (Int, Int)

type MaxTreeCoord = Int

part1 :: IO (Sum Int)
part1 = do
  allTrees <- getInput
  let allTreesSet = S.fromList allTrees
  -- there is surely some l33t way for me to avoid the lambda here...
  let (maxTreeX, maxTreeY) = foldl' (\(x1, y1) -> \(x2, y2) -> (max x1 x2, max y1 y2)) (0, 0) allTrees
  let maxTreeCoord = min maxTreeX maxTreeY
  return (foldMap (Sum . countSquares maxTreeCoord allTreesSet) allTrees)

-- in this function I could filter `otherTrees` to only include those trees that actually are to the right of or below the current tree...
countSquares :: MaxTreeCoord -> S.Set Coord -> Coord -> Int
countSquares m otherTrees (x, y) = length . filter (doesFormSquare (x, y) otherTrees) $ [1 .. maxStep]
  where
    maxStep = min (m - x) (m - y)

doesFormSquare :: Coord -> S.Set Coord -> Int -> Bool
doesFormSquare (x, y) otherTrees n = (== 3) . S.size . (S.intersection cornerCandidates) $ otherTrees
  where
    cornerCandidates = S.fromList [(x, y + n), (x + n, y), (x + n, y + n)]

getInput :: IO [Coord]
getInput = getTreePositions . lines <$> readFile "./fixtures/input3.txt"
  where
    getTreePositions :: [[Char]] -> [Coord]
    getTreePositions input = [(x, y) | (y, xs) <- zip [0 ..] input, (x, c) <- zip [0 ..] xs, c == '#']

```

## Reflections on Part 1

- so I just ran the above on the real input without checking the examples and it worked!!
- I think yesterday I mentioned but did not use `foldMap` so I thought I'd have a go at using it
- As I say in the code comments I could perhaps have cut down the search a little by passing in smaller tree candidate `Set`s
- I wasn't too sure if it was best to check membership 3 times or use `intersect`, but `intersect` felt more natural to me

## Initial Thoughts on Part 2

- ohhhhh this is a classic way you can construct a square with irrational side length!
- it kind of adds an extra dimension of complexity to my approach
- so is this brute-forcible?
  - how many combinations of 4 points are there?
  - well I have about 1500 trees so I need to work out `1500 choose 4`
  - that's apparently `210,094,780,875` and checking 200 billion combos isn't really feasible is it lol
  - so as with part1 I'll need something slightly cleverer
- I need to do some drawings...
- ok so in part 1 all I did was consider where the other 3 corners could live
  - I did this by adding `n` to my coordinates
  - so I got `[(x, y + n), (x + n, y), (x + n, y + n)]` to check
  - I can do something similar here but there are 2 things that can vary, I'll call them `a` and `b`
  - Let's say the original corner I have is at `(x, y)` and the next corner I want to check is at `(x + a, y + b)`
  - Well then the other two corners are fixed!
    - One is at `(x + a + b, y + b - a)`
    - The other will be at `(x + b, y - a)`
  - So I think I can maybe do something similar to part 1 but I vary `a` and `b` rather than just `n`
  - Similar to how I forced `n` to be positive earlier I shall force `a` and `b` to be positive too
  - I guess my part 1 solution was just this concept but with `a = 0` and `b = n`
  - This is now the point where I find it easier to explore this in Haskell rather than in my head

## Code for Part 2

```haskell
part2 :: IO Int
part2 = do
  allTrees <- getInput
  let allTreesSet = S.fromList allTrees
  -- there is surely some l33t way for me to avoid the lambda here...
  let (maxTreeX, maxTreeY) = foldl' (\(x1, y1) -> \(x2, y2) -> (max x1 x2, max y1 y2)) (0, 0) allTrees
  return . length . nub . concatMap (getSquaresFormed (maxTreeX, maxTreeY) allTreesSet) $ allTrees

getSquaresFormed :: (MaxTreeCoord, MaxTreeCoord) -> S.Set Coord -> Coord -> [S.Set Coord]
getSquaresFormed (maxX, maxY) otherTrees (x, y) = catMaybes [(getSquareIfExists (x, y) otherTrees a b) | a <- [0 .. maxX], b <- [0 .. maxY]]

getSquareIfExists :: Coord -> S.Set Coord -> Int -> Int -> Maybe (S.Set Coord)
getSquareIfExists (x, y) otherTrees a b =
  if ((== 3) . S.size . (S.intersection cornerCandidates) $ otherTrees) then Just (S.insert (x, y) cornerCandidates) else Nothing
  where
    cornerCandidates = S.fromList [(x + a, y + b), (x + a + b, y + b - a), (x + b, y - a)]
```

## Final Thoughts

- I focussed on just solving this rather than finding a clever/optimal solution
- I didn't try to figure out why I'm over counting so I decided to just grab the raw coords and deduplicate them at the end with `nub`
  - but after having a look the reason for over counting was actually fairly obvious
  - from experimentation I can see that it's only "straight" squares that'll be double counted
  - skewed squares never have `a` and `b` both `0`
  - therefore I can just start one of them from `1`!
- This was the most fun puzzle for me so far this year!
- I also didn't try to find sensible bounds for the max values of `a` and `b`
  - but I can just use my diagrams and similar logic to part 1 to deduce better bounds
  - recall where the corners of the square are and that `a >= 1`, `b >= 0`
    - `(x + a + b, y + b - a)`
    - `(x, y)`
    - `(x + a, y + b)`
    - `(x + b, y - a)`
  - we can use these to construct inequalities
    - furthest right: `x + a + b <= maxX`
    - furthest left: `x >= 0`
    - furthest down: `y + b <= maxY`
    - furthest up: `y - a >= 0`
  - three of those inequalities can be rearranged to be in terms of `a` or `b`
    - a: `a <= maxX - x - b`, `a <= y` (since `a` is mentioned before `b` in the comp we actually have to use `a <= maxX - x`, which is fine because we know `b >= 0`)
    - b: `b <= maxX - x - a`, `b <= maxY - y`
  - making this change took the execution time from 11.97 secs to 2.16 secs, which is pretty good!
- I've also done some general tidying up (use `hlint` and `Max` monoid etc)

## Final Full Solution

```haskell
module Day3 where

import Data.Bifunctor (bimap)
import Data.Monoid (Sum (..))
import Data.Semigroup (Max (..))
import qualified Data.Set as S

type Coord = (Int, Int)

type MaxTreeCoord = Int

part1 :: IO (Sum Int)
part1 = do
  allTrees <- getInput
  let allTreesSet = S.fromList allTrees
  let (Max maxTreeX, Max maxTreeY) = foldMap (bimap Max Max) allTrees
  let maxTreeCoord = min maxTreeX maxTreeY
  return . foldMap (Sum . countSquares maxTreeCoord allTreesSet) $ allTrees

part2 :: IO (Sum Int)
part2 = do
  allTrees <- getInput
  let allTreesSet = S.fromList allTrees
  let (Max maxTreeX, Max maxTreeY) = foldMap (bimap Max Max) allTrees
  return . foldMap (Sum . countSquares' (maxTreeX, maxTreeY) allTreesSet) $ allTrees

-- in this function I could filter `otherTrees` to only include those trees that actually are to the right of or below the current tree...
countSquares :: MaxTreeCoord -> S.Set Coord -> Coord -> Int
countSquares m otherTrees (x, y) = length . filter (doesFormSquare (x, y) otherTrees) $ [1 .. maxStep]
  where
    maxStep = min (m - x) (m - y)

doesFormSquare :: Coord -> S.Set Coord -> Int -> Bool
doesFormSquare (x, y) otherTrees n = (== 3) . S.size . S.intersection cornerCandidates $ otherTrees
  where
    cornerCandidates = S.fromList [(x, y + n), (x + n, y), (x + n, y + n)]

countSquares' :: (MaxTreeCoord, MaxTreeCoord) -> S.Set Coord -> Coord -> Int
countSquares' (maxX, maxY) otherTrees (x, y) =
  length
    [ ()
    | a <- [1 .. min (maxX - x) y],
      b <- [0 .. min (maxX - x - a) (maxY - y)],
      doesFormSquare' (x, y) otherTrees a b
    ]

doesFormSquare' :: Coord -> S.Set Coord -> Int -> Int -> Bool
doesFormSquare' (x, y) otherTrees a b = (== 3) . S.size . S.intersection cornerCandidates $ otherTrees
  where
    cornerCandidates = S.fromList [(x + a, y + b), (x + a + b, y + b - a), (x + b, y - a)]

getInput :: IO [Coord]
getInput = getTreePositions . lines <$> readFile "./fixtures/input3.txt"
  where
    getTreePositions :: [[Char]] -> [Coord]
    getTreePositions input = [(x, y) | (y, xs) <- zip [0 ..] input, (x, c) <- zip [0 ..] xs, c == '#']

```

## Final Final Thoughts

After inspecting some of the other solutions it is now clear to me that the real trick to this was actually to consider all pairs of trees.
For each pair of threes there are only 2 options for where the other trees can go to form a square.
So if I create a big list of all pairs of trees I could define a simple check function!
Whereas what I did was go through the trees one by one and kind of "grow out" squares from each tree which is much more conceptually and computationally complicated.
