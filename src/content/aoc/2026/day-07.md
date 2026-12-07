---
year: 2026
day: 7
draft: false
pubDate: 2026-12-07
---

## Initial Thoughts

So this is giving topological sort.
I have already used a topological sort for [2018 day 7](https://github.com/stanosphere/advent-of-code/blob/main/src/2018/Day7.hs).
So it might be quite jokes to try and write out a general topological sort function kind of similar to my (slightly cursed) [Dijkstra implementation](https://github.com/stanosphere/advent-of-code/blob/main/src/Utils/Dijkstra.hs).

For the example it's easy enough to draw the graph by hand (see below).

<figure>
  <img src="/images/aoc/2026/day7/part1_graph.png"/>
</figure>

But, as the question explicitly warns, I should probably prune the graph to work out which nodes the shovel depends on first.
Indeed, in the above, nodes G and H are not shown because they do not contribute to the shovel's location.

In fact drawing out the above has given me a slightly different idea.
This reminds me a little of an expression like what you'd see in reverse polish notation or something.
So if I create a nice data type for this and parse the graph into it starting from the shovel and then write an evaluator for the expression it'll just sort itself out.
It's not a million miles away from the `SetExpression` data type I mention in one of my [talks](https://stanosphere.github.io/talks/sketching-audience-insights/#/23/0/1).

Ok so we can parse the instructions into some ADT:

```haskell
type NodeId = String

type Coords = (Int, Int)

data NodeDescription
  = KnownPositionDesc Coords -- e.g. A is at 10606,13707
  | RelativeToDesc Coords NodeId -- e.g. B is +17,-161 from A
  | BetweenDesc NodeId NodeId -- e.g. D is between E and B
```

and then we can use a very similar recursive ADT to actually build up the full structure:

```haskell
data Node
  = KnownPosition Coords
  | RelativeTo Coords Node
  | Between Node Node
```

Once I've built up that structure using a function a bit like

```haskell
buildAdt :: NodeId -> M.Map NodeId NodeDescription -> Node
```

I just need to write some sort of interpreter to compute the position of the shovel node using something like

```haskell
getPosition :: Node -> Coords
```

Indeed if I run my `buildAdt` function over the input then I get this (I've formatted it a bit more nicely than what I actually see in `ghci`):

```
Between
  (KnownPosition (9960,13817))
  (RelativeTo (-91,60) (
    Between
      (KnownPosition (10379,13888))
      (RelativeTo (17,-161) (KnownPosition (10606,13707)))
    )
  )
```

And if I run my `getPosition` function over it then it indeed reduces to what's needed.

So I think I can now show the whole code.

## Code for Part 1

```haskell
module Day7 where

import qualified Data.Map as M
import Text.Parsec as P (char, choice, digit, many1, sepBy, string, try, upper)
import Text.ParserCombinators.Parsec (Parser, parse)

type NodeId = String

type Coords = (Int, Int)

data NodeDescription
  = KnownPositionDesc Coords -- e.g. A is at 10606,13707
  | RelativeToDesc Coords NodeId -- e.g. B is +17,-161 from A
  | BetweenDesc NodeId NodeId -- e.g. D is between E and B
  deriving (Show)

data Node
  = KnownPosition Coords
  | RelativeTo Coords Node
  | Between Node Node
  deriving (Show)

part1 :: IO Coords
part1 = getPosition . buildAdt "SHOVEL" <$> getInput

buildAdt :: NodeId -> M.Map NodeId NodeDescription -> Node
buildAdt nodeId nodeDescriptions = buildAdt' f (f nodeId)
  where
    f = (nodeDescriptions M.!)

-- probably some l33t combinator stuff I can do here instead
buildAdt' :: (NodeId -> NodeDescription) -> NodeDescription -> Node
buildAdt' _ (KnownPositionDesc coords) = KnownPosition coords
buildAdt' f (RelativeToDesc coords n) = RelativeTo coords (buildAdt' f (f n))
buildAdt' f (BetweenDesc n1 n2) = Between (buildAdt' f (f n1)) (buildAdt' f (f n2))

-- structurally very very similar to buildAdt'
getPosition :: Node -> Coords
getPosition (KnownPosition coords) = coords
getPosition (RelativeTo coords n) = coords `add` getPosition n
getPosition (Between n1 n2) = avg (getPosition n1) (getPosition n2)

add :: Coords -> Coords -> Coords
add (x1, y1) (x2, y2) = (x1 + x2, y1 + y2)

avg :: Coords -> Coords -> Coords
avg (x1, y1) (x2, y2) = ((x1 + x2) `div` 2, (y1 + y2) `div` 2)

getInput :: IO (M.Map NodeId NodeDescription)
getInput = M.fromList . unsafeParse inputParser <$> readFile "./fixtures/input7.txt"

-- could defo do a better job of writing these parsers...
inputParser :: Parser [(NodeId, NodeDescription)]
inputParser = nodeDescriptionParser `P.sepBy` P.char '\n'
  where
    nodeDescriptionParser :: Parser (NodeId, NodeDescription)
    nodeDescriptionParser = P.choice . map P.try $ [knownPositionParser, relativeToParser, betweenParser]

    -- "A is at 10606,13707" -> ("A", KnownPositionDesc (10606, 13707))
    knownPositionParser = (,) <$> nodeIdParser <* P.string " is at " <*> (KnownPositionDesc <$> coordsParser)

    -- "B is +17,-161 from A" -> ("B", RelativeToDesc (+17,-161) "A")
    relativeToParser = (,) <$> nodeIdParser <* P.string " is " <*> (RelativeToDesc <$> coordsParser <* P.string " from " <*> nodeIdParser)

    -- "D is between E and B" -> ("D", BetweenDesc "E" "B")
    betweenParser = (,) <$> nodeIdParser <* P.string " is between " <*> (BetweenDesc <$> nodeIdParser <* P.string " and " <*> nodeIdParser)

    nodeIdParser :: Parser NodeId
    nodeIdParser = P.many1 P.upper

    coordsParser :: Parser Coords
    coordsParser = (,) <$> intParser <* P.char ',' <*> intParser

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

- this time I tried to think things through a bit more carefully than I did yesterday with my crazy "jigsaw" approach
- and as such I am actually quite happy with my solution to part 1 (apart from my disgusting parsers)
- I think my `buildAdt'` and `getPosition` functions are both examples of folds?
  - Well, one of them is actually an `unfold` because it _creates_ the data type
  - so I bet there's a much l33ter way to write them
  - maybe using recursion schemes? (which is something I've only heard tell of and never been brave enough to try using)
- This is a great example of TDD (that's **type**-driven development). Once I wrote down my `Node` data type, the functions themselves were extremely obvious and easy to write

## Initial Thoughts on Part 2

So obviously I tried:

```haskell
part2 :: IO Coords
part2 = getPosition . buildAdt "X" <$> getInput
```

but it doesn't work!

And that's because the nodes that `"X"` depends on are never mentioned on the LHS of the input!!

Soooo I'm going to have to think of some way to deduce those nodes' positions from the facts.

I think some of the facts are kind of "invertible", right?
So, for example:

`"C is -91,+60 from D"` <-> `"D is +91,-60 from C"`

And then the `"is between"` ones are kind of "equations" with 3 coords, whereas the above is an "equation" with 2 coords.

In fact they really are normal equations, I don't need the quotes lol, they are literally equations about coordinates that I need to weaponise.

The trouble is inverting `"C is -91,+60 from D"` will surely lead to an infinite cycle.
You know, if I ask where `"C"` is, the first one says "look for `"D"`", and then if I try and find out where `"D"` is that'll be in terms of `"C"`.
So I must be very very careful.

The naive thing to do is to start from `KnownPosition`s and work upwards, but this may involve chasing paths that are not strictly needed.
I also need to decide whether to try only inverting the facts like `"C is -91,+60 from D"` OR if I also need to turn the `"is between"` facts into trios (basically choose which coord gets to live on the LHS...)

A fact like `"D is between E and B"` means

$$
(x_d, y_d) = \left(\frac{x_e + x_b}{2}, \frac{y_e + y_b}{2}\right)
$$

which we can of course rearrange for `"E"` or `"B"` should we wish.

Mind you, this means these facts really are just all equations...
And I can solve equations more easily than I can do some bonkers cycle detection or whatever.
In fact day 10 of last year was largely solved with Z3 by a lot of people (myself included).
But I'm kind of out of time so I think I might call it a day and return to this later...

## Code for Part 2

I've not implemented this yet but might come back to it later!

```haskell
-- paste from src/YYYY/DayN.hs
```
