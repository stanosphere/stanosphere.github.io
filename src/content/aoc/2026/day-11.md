---
year: 2026
day: 11
draft: false
pubDate: 2026-12-12
---

## Initial Thoughts

- this is screaming parser at me
- so I guess I can parse it into something like

  ```haskell
  data Cond
    = GT Int -- if acc > 4105
    | LT Int -- if acc < 9264

  data Expr
    = AccPlus Int (Maybe Cond) -- acc = acc + 524 | acc = acc + 52 if acc < 99
    | MinusAcc Int (Maybe Cond) -- acc = 87 - acc | acc = 87 - acc if acc < 78
  ```

- and then it's fairly obvious how to convert each `Expr` into a function
- I just dread to think what part 2 will be with a relatively straightforward-seeming part 1 on the penultimate day

## Code for Part 1

```haskell
module Day11 where

import Text.Parsec as P (char, choice, digit, many1, optionMaybe, sepBy, string, try)
import Text.ParserCombinators.Parsec (Parser, parse)
import Prelude hiding (GT, LT)

data Cond
  = GT Int -- if acc > 4105
  | LT Int -- if acc < 9264
  deriving (Show)

--
data Expr
  = AccPlus Int (Maybe Cond) -- acc = acc + 524 | acc = acc + 52 if acc < 99
  | MinusAcc Int (Maybe Cond) -- acc = 87 - acc | acc = 87 - acc if acc < 78
  deriving (Show)

part1 :: IO Int
part1 = foldl' applyExpr 2026 <$> getInput

applyExpr :: Int -> Expr -> Int
applyExpr acc (AccPlus x Nothing) = acc + x
applyExpr acc (AccPlus x (Just (GT p))) = if acc > p then acc + x else acc
applyExpr acc (AccPlus x (Just (LT p))) = if acc < p then acc + x else acc
applyExpr acc (MinusAcc x Nothing) = x - acc
applyExpr acc (MinusAcc x (Just (GT p))) = if acc > p then x - acc else acc
applyExpr acc (MinusAcc x (Just (LT p))) = if acc < p then x - acc else acc

getInput :: IO [Expr]
getInput = unsafeParse inputParser <$> readFile "./fixtures/input11.txt"

inputParser :: Parser [Expr]
inputParser = exprParser `P.sepBy` P.char '\n'
  where
    exprParser :: Parser Expr
    exprParser = P.choice . map P.try $ [accPlusParser, minusAccParser]

    accPlusParser = AccPlus <$ P.string "acc = acc + " <*> intParser <*> P.optionMaybe condParser

    minusAccParser = MinusAcc <$ P.string "acc = " <*> intParser <* P.string " - acc" <*> P.optionMaybe condParser

    condParser :: Parser Cond
    condParser = P.choice . map P.try $ [gtParser, ltParser]
      where
        gtParser = GT <$ P.string " if acc > " <*> intParser
        ltParser = LT <$ P.string " if acc < " <*> intParser

    -- needs to parse "78", "-5633", "+547" etc...
    intParser :: Parser Int
    intParser = P.choice [negIntParser, posIntParer, intParser']
      where
        negIntParser = negate <$ P.char '-' <*> intParser'
        posIntParer = P.char '+' *> intParser'
        intParser' = read <$> P.many1 P.digit

unsafeParse :: Parser a -> String -> a
unsafeParse p s = case parse p "" s of
  Left res -> error . show $ res
  Right res -> res
```

## Reflections on Part 1

As usual, maybe writing the parser is overkill, but I quite like it.
I was actually happy I could get it right first time for this particular problem.
I actually find it quite pleasing that the solution really is just a fold.

## Initial Thoughts on Part 2

Oh blimey, we have to kind of invert the functions.
The ones without conditions are easy to invert.
The ones with conditions are somewhat trickier.
Let's think about the example:

`acc = acc + -359` when inverted becomes `acc = acc + 359`.
The way to do this is to write

$$
y = x - 359
$$

then try to get $x$ in terms of $y$, which of course gives us

$$
x = y + 359
$$

so if we start with `2026`, applying the above inverted function of course gives `2385`.

Next we have to think about inverting `acc = 4769 - acc if acc < 2385`.
If I was a mathematician I'd write this as a piecewise function.
I suck at LaTeX, so I had Claude put the piecewise function into LaTeX for me!

$$
f(x) =
\begin{cases}
4769 - x & \text{if } x < 2385 \\
x & \text{otherwise}
\end{cases}
$$

It can be instructive to sketch functions like this (or to get Desmos to do it).

<figure>
  <img src="/images/aoc/2026/day11/desmos.png"/>
</figure>

The geometrical interpretation of an inverse of a function is reflecting it in the line $y = x$ (this effectively swaps the roles of $y$ and $x$).
If we invert the above function, we see that we get a multivalued function!
A little bit like a `sqrt` function, for some values of $x$ there are now two possible values of $y$.
Again, similar to square roots, there are some values of $x$ that don't actually get a $y$ value.
That inverted function is only valid for a particular range of $x$ values!

And it's a similar story with other functions: the inverses can be multivalued.
This "multivaluedness" compounds when we have a big list of functions.
At worst we'll get two new functions for every conditional function.
My input has 90 conditional functions, so if I had to branch each time, that's $2^{90}$ functions, which is an absurd number to keep track of.
So I think the name of the game here is going to be to keep track of ranges of values rather than individual values.
And consider how the inverse of a function acts on a range of values.

So to work out the way the inverse of a function works on a range of values, all we do is split the range in half as per the conditional in the function.
And then we intersect the inverse of the pure function on the range with the relevant part of the domain.
For example:

```haskell
applyInvertedExp (Interval lo hi) (AccPlus c (Just (GT a))) =
  catMaybes
    [ -- x > a regime
      intersect
        (Interval (lo - c) (hi - c))
        (Interval (a + 1) maxBound),
      -- x <= a regime
      intersect
        (Interval lo hi)
        (Interval minBound a)
    ]
```

We can write something similar for the rest.
Combining this with my interval merging function from last year kind of just works!

## Code for Part 2

```haskell
data Interval = Interval {_start :: Int, _end :: Int} deriving (Show)

intervalSize :: Interval -> Int
intervalSize (Interval lo hi) = hi - lo + 1

intersect :: Interval -> Interval -> Maybe Interval
intersect (Interval lo1 hi1) (Interval lo2 hi2) =
  if lo <= hi
    then Just (Interval lo hi)
    else Nothing
  where
    lo = max lo1 lo2
    hi = min hi1 hi2

part2 :: IO (Sum Int)
part2 =
  foldMap (Sum . intervalSize)
    . foldr (\expr -> mergeIntervals . concatMap (`applyInvertedExp` expr)) [Interval 2026 2026]
    <$> getInput

applyInvertedExp :: Interval -> Expr -> [Interval]
applyInvertedExp (Interval lo hi) (AccPlus c Nothing) = [Interval (lo - c) (hi - c)]
applyInvertedExp (Interval lo hi) (AccPlus c (Just (GT a))) =
  catMaybes
    [ -- x > a regime
      intersect
        (Interval (lo - c) (hi - c))
        (Interval (a + 1) maxBound),
      -- x <= a regime
      intersect
        (Interval lo hi)
        (Interval minBound a)
    ]
applyInvertedExp (Interval lo hi) (AccPlus c (Just (LT a))) =
  catMaybes
    [ -- x < a regime
      intersect
        (Interval (lo - c) (hi - c))
        (Interval minBound (a - 1)),
      -- x >= a regime
      intersect
        (Interval lo hi)
        (Interval a maxBound)
    ]
applyInvertedExp (Interval lo hi) (MinusAcc c Nothing) = [Interval (c - hi) (c - lo)]
applyInvertedExp (Interval lo hi) (MinusAcc c (Just (GT a))) =
  catMaybes
    [ -- x > a regime
      intersect
        (Interval (c - hi) (c - lo))
        (Interval (a + 1) maxBound),
      -- x <= a regime
      intersect
        (Interval lo hi)
        (Interval minBound a)
    ]
applyInvertedExp (Interval lo hi) (MinusAcc c (Just (LT a))) =
  catMaybes
    [ -- x < a regime
      intersect
        (Interval (c - hi) (c - lo))
        (Interval minBound (a - 1)),
      -- x >= a regime
      intersect
        (Interval lo hi)
        (Interval a maxBound)
    ]

-- this is a standard algorithm for merging intervals
-- e.g. [3-5, 10-14, 16-20, 12-18] -> [3-5, 10-20]
mergeIntervals :: [Interval] -> [Interval]
mergeIntervals = mergeIntervals' . sortOn _start
  where
    mergeIntervals' :: [Interval] -> [Interval]
    mergeIntervals' (Interval lo1 hi1 : Interval lo2 hi2 : rest)
      | hi1 >= lo2 - 1 =
          mergeIntervals' (Interval (min lo1 lo2) (max hi1 hi2) : rest)
    mergeIntervals' (interval : rest) = interval : mergeIntervals' rest
    mergeIntervals' [] = []
```

## Final Thoughts

- there's an awful lot of repetition in my part 2 code which I can maybe deal with
- this might have been difficult if I hadn't done similar problems with intervals in the past
- when I was writing out function inverses by hand I kept getting confused!

## Final Full Solution

<!-- The tidied-up version, after getting the answer. -->

```haskell
module Day11 where

import Data.List (sortOn)
import Data.Maybe (catMaybes)
import Data.Monoid (Sum (..))
import Text.Parsec as P (char, choice, digit, many1, optionMaybe, sepBy, string, try)
import Text.ParserCombinators.Parsec (Parser, parse)
import Prelude hiding (GT, LT)

data Cond
  = GT Int -- if acc > 4105
  | LT Int -- if acc < 9264
  deriving (Show)

--
data Expr
  = AccPlus Int (Maybe Cond) -- acc = acc + 524 | acc = acc + 52 if acc < 99
  | MinusAcc Int (Maybe Cond) -- acc = 87 - acc | acc = 87 - acc if acc < 78
  deriving (Show)

data Interval = Interval {_start :: Int, _end :: Int} deriving (Show)

intervalSize :: Interval -> Int
intervalSize (Interval lo hi) = hi - lo + 1

intersect :: Interval -> Interval -> Maybe Interval
intersect (Interval lo1 hi1) (Interval lo2 hi2) =
  if lo <= hi
    then Just (Interval lo hi)
    else Nothing
  where
    lo = max lo1 lo2
    hi = min hi1 hi2

part2 :: IO (Sum Int)
part2 =
  foldMap (Sum . intervalSize)
    . foldr (\expr -> mergeIntervals . concatMap (`applyInvertedExp` expr)) [Interval 2026 2026]
    <$> getInput

applyInvertedExp :: Interval -> Expr -> [Interval]
applyInvertedExp (Interval lo hi) (AccPlus c Nothing) = [Interval (lo - c) (hi - c)]
applyInvertedExp (Interval lo hi) (AccPlus c (Just (GT a))) =
  catMaybes
    [ -- x > a regime
      intersect
        (Interval (lo - c) (hi - c))
        (Interval (a + 1) maxBound),
      -- x <= a regime
      intersect
        (Interval lo hi)
        (Interval minBound a)
    ]
applyInvertedExp (Interval lo hi) (AccPlus c (Just (LT a))) =
  catMaybes
    [ -- x < a regime
      intersect
        (Interval (lo - c) (hi - c))
        (Interval minBound (a - 1)),
      -- x >= a regime
      intersect
        (Interval lo hi)
        (Interval a maxBound)
    ]
applyInvertedExp (Interval lo hi) (MinusAcc c Nothing) = [Interval (c - hi) (c - lo)]
applyInvertedExp (Interval lo hi) (MinusAcc c (Just (GT a))) =
  catMaybes
    [ -- x > a regime
      intersect
        (Interval (c - hi) (c - lo))
        (Interval (a + 1) maxBound),
      -- x <= a regime
      intersect
        (Interval lo hi)
        (Interval minBound a)
    ]
applyInvertedExp (Interval lo hi) (MinusAcc c (Just (LT a))) =
  catMaybes
    [ -- x < a regime
      intersect
        (Interval (c - hi) (c - lo))
        (Interval minBound (a - 1)),
      -- x >= a regime
      intersect
        (Interval lo hi)
        (Interval a maxBound)
    ]

-- this is a standard algorithm for merging intervals
-- e.g. [3-5, 10-14, 16-20, 12-18] -> [3-5, 10-20]
mergeIntervals :: [Interval] -> [Interval]
mergeIntervals = mergeIntervals' . sortOn _start
  where
    mergeIntervals' :: [Interval] -> [Interval]
    mergeIntervals' (Interval lo1 hi1 : Interval lo2 hi2 : rest)
      | hi1 >= lo2 - 1 =
          mergeIntervals' (Interval (min lo1 lo2) (max hi1 hi2) : rest)
    mergeIntervals' (interval : rest) = interval : mergeIntervals' rest
    mergeIntervals' [] = []

part1 :: IO Int
part1 = foldl' applyExpr 2026 <$> getInput

applyExpr :: Int -> Expr -> Int
applyExpr acc (AccPlus x Nothing) = acc + x
applyExpr acc (AccPlus x (Just (GT p))) = if acc > p then acc + x else acc
applyExpr acc (AccPlus x (Just (LT p))) = if acc < p then acc + x else acc
applyExpr acc (MinusAcc x Nothing) = x - acc
applyExpr acc (MinusAcc x (Just (GT p))) = if acc > p then x - acc else acc
applyExpr acc (MinusAcc x (Just (LT p))) = if acc < p then x - acc else acc

getInput :: IO [Expr]
getInput = unsafeParse inputParser <$> readFile "./fixtures/input11.txt"

inputParser :: Parser [Expr]
inputParser = exprParser `P.sepBy` P.char '\n'
  where
    exprParser :: Parser Expr
    exprParser = P.choice . map P.try $ [accPlusParser, minusAccParser]

    accPlusParser = AccPlus <$ P.string "acc = acc + " <*> intParser <*> P.optionMaybe condParser

    minusAccParser = MinusAcc <$ P.string "acc = " <*> intParser <* P.string " - acc" <*> P.optionMaybe condParser

    condParser :: Parser Cond
    condParser = P.choice . map P.try $ [gtParser, ltParser]
      where
        gtParser = GT <$ P.string " if acc > " <*> intParser
        ltParser = LT <$ P.string " if acc < " <*> intParser

    -- needs to parse "78", "-5633", "+547" etc...
    intParser :: Parser Int
    intParser = P.choice [negIntParser, posIntParer, intParser']
      where
        negIntParser = negate <$ P.char '-' <*> intParser'
        posIntParer = P.char '+' *> intParser'
        intParser' = read <$> P.many1 P.digit

unsafeParse :: Parser a -> String -> a
unsafeParse p s = case parse p "" s of
  Left res -> error . show $ res
  Right res -> res
```
