---
year: 2026
day: 6
draft: false
pubDate: 2026-12-06
---

## Initial Thoughts

- rather than parsing a grid this one is about creating a grid!
- I don't think we need to create the whole grid though
- my plan is to try to walk in from a corner node to find the centre
- a corner node is any node with exactly 2 edges
- then we can walk in like so
  - find the 2 nodes adjacent to the corner node
  - find the only other node that's adjacent to both of these. This is now the new "corner"
  - do the same again, find the only 2 nodes that are adjacent (being careful to ignore the nodes you came from)
  - repeat until you've reached the centre. The size of the grid can be used to deduce how many steps of the above are needed
- so in this way I don't actually need to map out the entire graph thankfully
- it makes some pretty heavy assumptions about how well formed the input is, so I'll maybe sense check the input by counting nodes and edges
- for an `n * n` square we should have
  - `n * n` nodes
  - `2 * n * (n - 1)` edges
  - and for this puzzle to work `n` should be odd
  - exactly 4 nodes that have only 2 neighbours
- I actually drew a diagram for this before writing any of the above so I'll paste the diagram below, maybe I should have started with the diagram in this blog post, oops!

<figure>
  <img src="/images/aoc/2026/day6/part1_diagram.png"/>
</figure>

## Code for Part 1

```haskell
module Day6 where

import Data.List.Extra (nub)
import qualified Data.Map as M
import qualified Data.Set as S
import Text.Parsec as P (char, digit, many1, sepBy)
import Text.ParserCombinators.Parsec (Parser, parse)
import Utils.Grouping (groupMap)

-- so _current is like the "corner" that we're at
-- and _prev is the previous nodes we visited, should only need 2 at a time (zero for the starting corner)
data WalkState = WS {_current :: Int, _prev :: S.Set Int} deriving (Show)

part1 :: IO Int
part1 = do
  edges <- toEdgeList <$> getInput
  let neighbourMap = M.map S.fromList . groupMap fst snd $ edges
  let nodeCount = length . nub . concatMap (\(x, y) -> [x, y]) $ edges
  let squareSize = sqrt' nodeCount
  let corner = fst . head . filter ((== 2) . length . snd) . M.toList $ neighbourMap
  return . _current . findCentre squareSize corner $ neighbourMap

findCentre :: Int -> Int -> M.Map Int (S.Set Int) -> WalkState
findCentre squareSize startingCorner neighbourMap =
  (!! stepsNeeded)
    . iterate (step neighbourMap)
    $ WS startingCorner S.empty
  where
    stepsNeeded = (squareSize - 1) `div` 2

-- the way I get `nextSingleton` is kinda janky tbh but should work
step :: M.Map Int (S.Set Int) -> WalkState -> WalkState
step neighbourMap (WS current prev) = WS nextSingleton nextPair
  where
    nextPair = S.difference (neighbourMap M.! current) prev
    nextSingleton = S.findMin . (S.delete current) . foldr1 S.intersection . S.map (neighbourMap M.!) $ nextPair

sqrt' :: Int -> Int
sqrt' = round . sqrt . fromIntegral

-- could maybe do a list comp or something instead?
-- oh and I include both directions to make downstream stuff a bit easier
toEdgeList :: [(Int, [Int])] -> [(Int, Int)]
toEdgeList = concatMap (\(x, ys) -> concatMap (\y -> [(x, y), (y, x)]) ys)

getInput :: IO [(Int, [Int])]
getInput = unsafeParse inputParser <$> readFile "./fixtures/input6.txt"

unsafeParse :: Parser a -> String -> a
unsafeParse p s = case parse p "" s of
  Left res -> error . show $ res
  Right res -> res

inputParser :: Parser [(Int, [Int])]
inputParser = lineParser `P.sepBy` P.char '\n'
  where
    -- "5-7,6,2" -> (5, [7,6,2])
    lineParser = (,) <$> intParser <* P.char '-' <*> intParser `P.sepBy` P.char ','

    -- "57" -> 57
    intParser = read <$> P.many1 P.digit
```

where I've used my `groupMap` helper from a previous year.
It's based on Scala's `.groupMap` function.
This is what it looks like:

```haskell
-- inspired by scala function of the same name
groupMap :: (Ord k) => (a -> k) -> (a -> v) -> [a] -> Map k [v]
groupMap keyBy mapBy =
  fromList
    . map (\xs -> (keyBy . head $ xs, map mapBy xs))
    . groupBy ((==) `on` keyBy)
    . sortOn keyBy
```

## Reflections on Part 1

- I'm glad this worked!
- I'm happy with the procedure I came up with of coming in from some corner
- But my code, especially the `step` function, is a bit of a disgrace. I also think my `part1` function def is a bit messy
- And once again I've maybe overkilled on the whole parser thing
- But I can maybe tidy up later

## Initial Thoughts on Part 2

- hmm ok so I probably am going to essentially have to unfold the whole grid
- and as the puzzle says there's some ambiguity as to what orientation to use
- I guess there's 8 different orientations if we take into account reflections and rotations (this is the $D_4$ symmetry group)

Some approaches that come to mind:

- just grow out the grid as best I can and then fix the orientation at the end
- start from the ids that the puzzle gives you and try growing out the grid from there

I think growing it "naturally" makes the most sense to me.
Kind of like a jigsaw, I can maybe start by arranging the corners and edges.
And then rinse and repeat for each layer.
In fact I bet that's how some people might have solved part 1, the final layer in this approach would be the centre!
I can actually use this to sense check my approach, building the grid in this way should give me the same centre as before.
Although I suppose in theory I could stop this procedure early, I only need to assign coords to ids `1`, `2`, `3` and `2026`.

Here's the diagram I have for the "jigsaw" style approach:

<figure>
  <img src="/images/aoc/2026/day6/part2_diagram.png"/>
</figure>

I already have my `neighbourMap` thing to start from and that'll let me grab the corners and edges easily.
Then I just need to walk around them to assign coords.
After that I can maybe reconstruct the `neighbourMap` to remove them and do this whole thing again. I'd just need to make sure each layer lines up correctly with the previous somehow.

Mind you, if I turn the square by 45 degrees I can start with a corner and place the 2 neighbours wherever. It doesn't actually matter.
And then I _think_ the positions of the next 3 actually are fixed, and I think all positions are fixed after this.
This also kind of maps to the 8 orientations I noted before. The choices correspond to the 4 choices of corner and then for each corner we choose how to arrange the two immediate neighbours.
So if I was feeling lazy about doing rotations and reflections and stuff I could actually try all 8 "seed" choices and one of them should match the coords specified in the question up to translation.

Anywayyyyyyy it's probably time for me to actually start putting some of this into code...

Actually I've decided my "jigsaw" approach is easier to think about.
And assuming I pick 1 of 4 corners to go at (0,0) and then one of its 2 neighbours to go at (1,0) that gives me the same 8 different orientations as before.

Goodness my code is a mess.
I've decided I'll just define some simple transformation functions to apply to my coordinates (`rotate90` and `reflect`).
The 8 possible transformations are then

```haskell
transformations =
    [ id,
        -- rotations
        rotate90,
        rotate90 . rotate90,
        rotate90 . rotate90 . rotate90,
        -- reflections
        reflect,
        rotate90 . reflect,
        rotate90 . rotate90 . reflect,
        rotate90 . rotate90 . rotate90 . reflect
    ]
```

And now that I have my mega-grid I can apply them and see when we get a match up to translation.
Tbh this was always the better approach anyway because applying simple vector transformations 8 times is always going to be better than running my bonkers coordinate assignment thing at most 8 times (I mean maybe I would have got lucky on the first run or something).

I am going to post my full solution below but it is really quite ugly so my apologies to anyone whose eyes hurt after looking at it.

## Code for Part 2

```haskell
module Day6 where

import Data.List.Extra (nub)
import qualified Data.Map as M
import Data.Maybe (mapMaybe)
import qualified Data.Set as S
import Text.Parsec as P (char, digit, many1, sepBy)
import Text.ParserCombinators.Parsec (Parser, parse)
import Utils.Grouping (groupMap)

-- so _current is like the "corner" that we're at
-- and _prev is the previous nodes we visited, should only need 2 at a time (zero for the starting corner)
data WalkState = WS
  { _current :: Int,
    _prev :: S.Set Int
  }
  deriving (Show)

data Direction = U | D | L | R

type Coords = (Int, Int)

-- the corner a ring starts at, and the neighbour that gets placed to its right
type StartingNodeIds = (Int, Int)

-- state for when I'm walking around a ring
data BoundaryState = BS
  { _nodeId :: Int,
    _coords :: Coords,
    _direction :: Direction,
    _assigned :: M.Map Int Coords,
    _unassigned :: S.Set Int
  }

-- state between placing rings
data RingState = RS
  { _neighbourMap :: NeighbourMap, -- this gets reduced as we place nodes
    _assignedNodes :: M.Map Int Coords,
    _ringStartCoords :: Coords,
    _startingNodes :: StartingNodeIds -- where the ring we're about to place starts
  }

type NeighbourMap = M.Map Int (S.Set Int)

part1 :: IO Int
part1 = do
  edges <- toEdgeList <$> getInput
  let neighbourMap = mkNeighbourMap edges
  let nodeCount = length . nub . concatMap (\(x, y) -> [x, y]) $ edges
  let squareSize = sqrt' nodeCount
  let corner = head . getCorners $ neighbourMap
  return . _current . findCentre squareSize corner $ neighbourMap

part2 = do
  edges <- toEdgeList <$> getInput
  let allLights = assignAllNodes . mkNeighbourMap $ edges
  let relevantLights = M.fromList . map (\lightId -> (lightId, allLights M.! lightId)) $ [1, 2, 3, 2026]

  let transformations =
        [ id,
          -- rotations
          rotate90,
          rotate90 . rotate90,
          rotate90 . rotate90 . rotate90,
          -- reflections
          reflect,
          rotate90 . reflect,
          rotate90 . rotate90 . reflect,
          rotate90 . rotate90 . rotate90 . reflect
        ]

  return . mapMaybe (\t -> checkLights . M.map t $ relevantLights) $ transformations

-- places rings one by one
assignAllNodes :: NeighbourMap -> M.Map Int Coords
assignAllNodes neighbourMap =
  _assignedNodes
    . until
      ((<= 1) . M.size . _neighbourMap)
      placeRing
    $ RS neighbourMap M.empty (0, 0) (cornerId, firstNeighbourId)
  where
    -- choose some corner (will be 4 choices overall)
    cornerId = head . getCorners $ neighbourMap
    -- choose some first neighbour (will be 2 choices per corner)
    firstNeighbourId = S.findMin . (neighbourMap M.!) $ cornerId

-- place a single ring and work out the next starting node ids
placeRing :: RingState -> RingState
placeRing (RS neighbourMap assigned (x, y) startingNodeIds) =
  RS reducedNeighbourMap (M.union assigned assignedBoundary) (x + 1, y + 1) nextStartingNodeIds
  where
    assignedBoundary = assignNodesInRing startingNodeIds neighbourMap (x, y)
    reducedNeighbourMap =
      M.map (S.filter (`M.notMember` assignedBoundary))
        . foldl' (flip M.delete) neighbourMap
        . M.keys
        $ assignedBoundary
    nextStartingNodeIds = chooseStartingNodesForRing startingNodeIds neighbourMap reducedNeighbourMap

assignNodesInRing :: StartingNodeIds -> NeighbourMap -> Coords -> M.Map Int Coords
assignNodesInRing (cornerId, firstNeighbourId) neighbourMap (x, y) =
  _assigned
    . until (S.null . _unassigned) (placeNextNodeInRing neighbourMap)
    $ BS firstNeighbourId (x + 1, y) R assigned unassigned
  where
    boundaryNodeIds = getBoundaryNodes neighbourMap
    assigned = M.fromList [(cornerId, (x, y)), (firstNeighbourId, (x + 1, y))]
    unassigned = S.delete cornerId . S.delete firstNeighbourId $ boundaryNodeIds

-- this is a hot mess
chooseStartingNodesForRing :: StartingNodeIds -> NeighbourMap -> NeighbourMap -> StartingNodeIds
chooseStartingNodesForRing (prevStartingCorner, prevFirstNeighbour) neighbourMap reducedNeighbourMap =
  let cornerId =
        head
          . filter ((== 2) . S.size . S.intersection (neighbourMap M.! prevStartingCorner) . (neighbourMap M.!))
          . getCorners
          $ reducedNeighbourMap
      firstNeighbour =
        head
          . filter ((== 2) . S.size . S.intersection (neighbourMap M.! prevFirstNeighbour) . (neighbourMap M.!))
          . S.toList
          . getBoundaryNodes
          $ reducedNeighbourMap
   in (cornerId, firstNeighbour)

placeNextNodeInRing :: NeighbourMap -> BoundaryState -> BoundaryState
placeNextNodeInRing neighbourMap (BS nodeId coords direction assigned unassigned) =
  BS nodeId' coords' direction' assigned' unassigned'
  where
    neighbours = neighbourMap M.! nodeId
    nodeId' = S.findMin . S.intersection unassigned $ neighbours
    direction' = newDirection (S.size neighbours) direction
    coords' = newCoords direction' coords
    assigned' = M.insert nodeId' coords' assigned
    unassigned' = S.delete nodeId' unassigned

newDirection :: Int -> Direction -> Direction
newDirection 3 d = d
newDirection 2 R = U
newDirection 2 U = L
newDirection 2 L = D
newDirection 2 D = R
newDirection _ _ = error "who ordered that?!"

newCoords :: Direction -> Coords -> Coords
newCoords R (x, y) = (x + 1, y)
newCoords U (x, y) = (x, y + 1)
newCoords L (x, y) = (x - 1, y)
newCoords D (x, y) = (x, y - 1)

-- this'll reflect on the line x = 0 (better known as the y axis)
-- call this `s`
reflect :: Coords -> Coords
reflect (x, y) = (-x, y)

-- so the 90 degree rotation matrix is something like
-- 0 -1
-- 1 0
-- call this `r`
rotate90 :: Coords -> Coords
rotate90 (x, y) = (-y, x)

-- so the 8 transforms would be
-- e, r, r^2, r^3, s, sr, sr^2, sr^3
-- one of them should give us

-- and I need to now check if my grid matches the one in the question
-- so I'll figure out what translation to apply to one coord, and see if the same translation works for others

translate :: Coords -> Coords -> Coords
translate (dx, dy) (x, y) = (x + dx, y + dy)

-- must be a function like -- Bool -> a -> Maybe a
checkLights :: M.Map Int Coords -> Maybe Coords
checkLights lights =
  if (translate translationVector (lights M.! 2) == (29, 59))
    && (translate translationVector (lights M.! 3) == (56, 35))
    then Just (translate translationVector (lights M.! 2026))
    else Nothing
  where
    (l1x, l1y) = lights M.! 1
    translationVector = (47 - l1x, 30 - l1y)

getBoundaryNodes :: NeighbourMap -> S.Set Int
getBoundaryNodes = S.fromList . map fst . filter ((< 4) . length . snd) . M.toList

getCorners :: NeighbourMap -> [Int]
getCorners = map fst . filter ((== 2) . length . snd) . M.toList

findCentre :: Int -> Int -> NeighbourMap -> WalkState
findCentre squareSize startingCorner neighbourMap =
  (!! stepsNeeded)
    . iterate (step neighbourMap)
    $ WS startingCorner S.empty
  where
    stepsNeeded = (squareSize - 1) `div` 2

-- the way I get `nextSingleton` is kinda janky tbh but should work
step :: NeighbourMap -> WalkState -> WalkState
step neighbourMap (WS current prev) = WS nextSingleton nextPair
  where
    nextPair = S.difference (neighbourMap M.! current) prev
    nextSingleton = S.findMin . S.delete current . foldr1 S.intersection . S.map (neighbourMap M.!) $ nextPair

sqrt' :: Int -> Int
sqrt' = round . sqrt . fromIntegral

-- could maybe do a list comp or something instead?
-- oh and I include both directions to make downstream stuff a bit easier
toEdgeList :: [(Int, [Int])] -> [(Int, Int)]
toEdgeList = concatMap (\(x, ys) -> concatMap (\y -> [(x, y), (y, x)]) ys)

mkNeighbourMap :: [(Int, Int)] -> NeighbourMap
mkNeighbourMap = M.map S.fromList . groupMap fst snd

getInput :: IO [(Int, [Int])]
getInput = unsafeParse inputParser <$> readFile "./fixtures/input6.txt"

unsafeParse :: Parser a -> String -> a
unsafeParse p s = case parse p "" s of
  Left res -> error . show $ res
  Right res -> res

inputParser :: Parser [(Int, [Int])]
inputParser = lineParser `P.sepBy` P.char '\n'
  where
    -- "5-7,6,2" -> (5, [7,6,2])
    lineParser = (,) <$> intParser <* P.char '-' <*> intParser `P.sepBy` P.char ','

    -- "57" -> 57
    intParser = read <$> P.many1 P.digit
```

## Final Thoughts

- with part 2 I basically asked Claude to roast me because my solution is a hot mess
- its main point, which I agree with, is that I was "thinking in rings" when really I should have been thinking in rows
- like I could use a similar walking strat for rows to my rings and it would be **much** simpler, and I bet that's what a lot of people actually did
- I think I just stuck to rings because I was thinking about jigsaws, so it was a kind of self-imposed constraint
- I often find myself in a somewhat dangerous position where I'm competent enough to see any strategy I choose through but I'm perhaps not great at picking the simplest strategy

## Final Full Solution

I think a "fully tidied" solution would be to not use my ring technique and I'd rather play GTA VI than do that right now tbh.
