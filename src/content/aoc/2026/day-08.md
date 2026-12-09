---
year: 2026
day: 8
draft: false
pubDate: 2026-12-08
---

## Initial Thoughts

I'm fairly sure for part 1 my input is small enough that I can just naively implement the procedure outlined in the question.
So I suppose I'll have a string that I'm manipulating and I'll be slowly taking away from the front of it and adding to the end of it.
I think for this one part 2 is going to be horrifying!

I think the input is small enough for this to be naively solvable using Haskell's regular lists, but it might be a nice opportunity for me to try out using [sequences](https://hackage.haskell.org/package/containers/docs/Data-Sequence.html) which are less bad at concatenation than lists are.

## Code for Part 1

```haskell
module Day8 where

import Data.Foldable (toList)
import Data.Sequence (Seq, (><))
import qualified Data.Sequence as S
import Text.Parsec as P (char, digit, lower, many1, string)
import Text.ParserCombinators.Parsec (Parser, parse)

data PuzzleInput = PI
  { _seed :: String,
    _pwdStart :: Int,
    _pwdLength :: Int
  }
  deriving (Show)

part1 :: IO String
part1 = do
  (PI seed pwdStart pwdLength) <- getInput
  return
    . take pwdLength
    . drop (pwdStart - 1)
    . toList
    . snd
    . until ((>= (pwdLength + pwdStart)) . S.length . snd) step
    $ (1, S.fromList seed)

step :: (Int, Seq a) -> (Int, Seq a)
step (n, xs) = (n + 1, (xs ><) . S.reverse . S.take n . S.drop (n - 1) $ xs)

getInput :: IO PuzzleInput
getInput = unsafeParse inputParser <$> readFile "./fixtures/input8.txt"

-- probably overkill but they're kind of fun to write!
inputParser :: Parser PuzzleInput
inputParser =
  PI
    <$> (P.string "Seed: " *> P.many1 P.lower <* P.char '\n')
    <*> (P.string "Password start: " *> intParser <* P.char '\n')
    <*> (P.string "Password length: " *> intParser <* P.char '\n')
  where
    intParser = read <$> P.many1 P.digit

unsafeParse :: Parser a -> String -> a
unsafeParse p s = case parse p "" s of
  Left res -> error . show $ res
  Right res -> res
```

## Reflections on Part 1

That was rather compact: all I do is iterate a simple `step` function using `until`!

## Initial Thoughts on Part 2

Well, obviously if I reuse part 1, this'll never finish.

So I need to think about this mathematically.

```
[abcde](a)(cb)(edc)(caed)(ebcae)(cdebca)(accdebc)(deaccdeb)(bedeaccde)(acbedeaccd)(ceacbedeacc)
```

Ok, so if I can find a way to map some index back to the index it came from I think that'll help _a lot_.
I think I'd only have to do this procedure a handful of times actually...
So I just need some recursive function to find the "origin" index of each char, by which I mean the index that lives in the seed.

The question is which "block" does a given index belong to?
See the plaintext snippet above for what I mean by blocks.

Well, we'd have to chop off the seed length.
And then we know `sum [1 .. n] = n * (n + 1) / 2` from high school maths (or Gauss as a child).
So we can use this to deduce which iteration we are in.

At this point I stopped writing here, and after a couple of failed attempts, I managed to derive a formula to obtain the "source index" of a given index in the string.
And then all we have to do is recursively use this function until we get an index that actually lives in the seed.
I potentially could write up my maths a bit nicer but I'll just show the rough version below!

<figure>
  <img src="/images/aoc/2026/day8/part2_formula.png"/>
</figure>

## Code for Part 2

```haskell
part2 :: IO [Char]
part2 = do
  (PI seed pwdStart pwdLength) <- getInput
  let pwdStart' = pwdStart + 100000000000000
  let seedLength = length seed
  return
    . map ((seed !!) . getIndexInSeed seedLength)
    . take pwdLength
    $ [pwdStart' - 1 ..]

getIndexInSeed :: Int -> Int -> Int
getIndexInSeed seedLength i =
  if i < seedLength
    then i
    else getIndexInSeed seedLength . getSourceIndex $ (i - seedLength)

-- I'll put the derivation of this in the accompanying blog post
-- I got SO confused with indexes
getSourceIndex :: Int -> Int
getSourceIndex j = b * (b + 5) `div` 2 - j
  where
    b = floor (((sqrt . fromIntegral $ (8 * j + 1)) - 1) / 2)
```

## Final Thoughts

I did struggle with indexes and stuff when doing the maths, but it was pretty fun. I hope it makes enough sense!
I definitely introduced too many letters lol.
And I did derive the inverted triangular number formula but it's on an even messier page!
Turns out the formula is just on [Wikipedia](https://en.wikipedia.org/wiki/Triangular_number#Triangular_roots_and_tests_for_triangular_numbers) lol.

## Final Full Solution

```haskell
module Day8 where

import Data.Foldable (toList)
import Data.Sequence (Seq, (><))
import qualified Data.Sequence as S
import Text.Parsec as P (char, digit, lower, many1, string)
import Text.ParserCombinators.Parsec (Parser, parse)

data PuzzleInput = PI
  { _seed :: String,
    _pwdStart :: Int,
    _pwdLength :: Int
  }
  deriving (Show)

part1 :: IO String
part1 = do
  (PI seed pwdStart pwdLength) <- getInput
  return
    . take pwdLength
    . drop (pwdStart - 1)
    . toList
    . snd
    . until ((>= (pwdLength + pwdStart)) . S.length . snd) step
    $ (1, S.fromList seed)

part2 :: IO [Char]
part2 = do
  (PI seed pwdStart pwdLength) <- getInput
  let pwdStart' = pwdStart + 100000000000000
  let seedLength = length seed
  return
    . map ((seed !!) . getIndexInSeed seedLength)
    . take pwdLength
    $ [pwdStart' - 1 ..]

getIndexInSeed :: Int -> Int -> Int
getIndexInSeed seedLength i =
  if i < seedLength
    then i
    else getIndexInSeed seedLength . getSourceIndex $ (i - seedLength)

-- I'll put the derivation of this in the accompanying blog post
-- I got SO confused with indexes
getSourceIndex :: Int -> Int
getSourceIndex j = b * (b + 5) `div` 2 - j
  where
    b = floor (((sqrt . fromIntegral $ (8 * j + 1)) - 1) / 2)

step :: (Int, Seq a) -> (Int, Seq a)
step (n, xs) = (n + 1, (xs ><) . S.reverse . S.take n . S.drop (n - 1) $ xs)

getInput :: IO PuzzleInput
getInput = unsafeParse inputParser <$> readFile "./fixtures/input8.txt"

-- probably overkill but they're kind of fun to write!
inputParser :: Parser PuzzleInput
inputParser =
  PI
    <$> (P.string "Seed: " *> P.many1 P.lower <* P.char '\n')
    <*> (P.string "Password start: " *> intParser <* P.char '\n')
    <*> (P.string "Password length: " *> intParser <* P.char '\n')
  where
    intParser = read <$> P.many1 P.digit

unsafeParse :: Parser a -> String -> a
unsafeParse p s = case parse p "" s of
  Left res -> error . show $ res
  Right res -> res
```
