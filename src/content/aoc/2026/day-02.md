---
year: 2026
day: 2
draft: false
pubDate: 2026-12-02
---

## Initial Thoughts

- Feels like this could be blasted with modular arithmetic
- But it might be more fun/silly to use an infinite list like `cycle "roygbv"`
  - Then we can consider the robot's motion through this infinite list
  - We'd of course never actually traverse the entire infinite list
- Butttt modular arithmetic is easier for my brain to implement
  - So I'll store the robot's current state which will be current position and distance moved
  - I'll write some function to produce the new state from where the robot needs to move to and blast it with a `foldl`
  - And that should be it!
- It is noteworthy that indigo is missing from the rainbow

## Code for Part 1

```haskell
module Day2 where

import qualified Data.Map as M

-- so this is the robot's current position and the total distance it has moved
-- maybe I should use type aliases or new types or something
type RobotState = (Char, Int)

part1 :: IO Int
part1 = snd . foldl' moveRobot ('r', 0) <$> getInput

moveRobot :: RobotState -> Char -> RobotState
moveRobot (currentPosition, totalDistanceMoved) nextPosition =
  (nextPosition, totalDistanceMoved + distance currentPosition nextPosition)

-- this is horrible isn't it
-- I guess I could store distances in a map or something
distance :: Char -> Char -> Int
distance from to =
  if from == to
    then 6
    else (distanceIndices M.! to - distanceIndices M.! from) `mod` 6
  where
    distanceIndices :: M.Map Char Int
    distanceIndices = M.fromList (zip "roygbv" [0 ..])

getInput :: IO String
getInput = readFile "./fixtures/input2.txt"
```

## Reflections on Part 1

- probably could have done it with `foldMap`
  - could have put stuff into pairs of distances
  - for each pair just `foldMap` over a curried version of my `distance` function
  - Idk if this is better or worse than what I did
- I don't really like that I create a `Map` of indexes for the colours but couldn't see a better way, no doubt there'll be something nicer in other people's solutions!

## Initial Thoughts on Part 2

- I feel like we basically just need to sort the list
- Because it's _always_ going to be best to use up all your 'r's and then all your 'v's etc
- Oh actually I don't even need to sort it, I just need to count how many of each colour exist
- 'r' will be a special case where I have to add 1 so I'll maybe add in an artificial 'r' at the start
- then I guess I just count the number of leaps in each colour (which will be 1 less than the group size)
- then we have the leaps between colours, so there'll be one leap like 'r' -> 'o'
- I _assume_ in the real input all colours are present but it'd be good to solve this in general I guess
- I suppose this is quite unusual in the sense that it might be easier to write the solution for the real input than for the example input...

butttttt for all the above ideas it seems to me the quickest path to victory actually _is_ to sort the list and blast it with my part 1 solution lol

- so actually I just need to define some `Ord` instance
- so I guess the correct sort order would be r -> v -> b -> g -> y -> o
- I guess I can automagically do it if I define a suitable sum type for the colours
- I think I can just use the `deriving` key word like this `data Colour = R | V | B | G | Y | O deriving (Eq, Ord)`
- But again quickest path to victory is gonna be to use something similar to that distance map thingy but for sort order because I don't know a simple way to define a function like `Char -> Colour` without doing it case by case!
- So yeah `part2` really is identical to `part1` but with an extra little sort

## Code for Part 2

```haskell
part2 :: IO Int
part2 = snd . foldl' moveRobot ('r', 0) . sortOn (sortIndices M.!) <$> getInput
  where
    sortIndices = M.fromList (zip "rvbgyo" [0 ..])
```

## Final Thoughts

- it's nice how closely related my `part1` and `part2` are
- it was fun to think of different approaches for `part2` but at this stage in AoC you can definitely get away with doing things like sorts that are technically unnecessary
- so I just write what requires the least actual effort from me!!
- I feel like there should be a way to implement something like `Char -> Colour` without going through all the cases by hand...
- And indeed if I'd have done that I could have had it derive suitable typeclass instances so that I wouldn't need stuff like my weird index maps

## Final Full Solution

```haskell
module Day2 where

import Data.List (sortOn)
import qualified Data.Map as M

-- so this is the robot's current position and the total distance it has moved
-- maybe I should use type aliases or new types or something
type RobotState = (Char, Int)

part1 :: IO Int
part1 = snd . foldl' moveRobot ('r', 0) <$> getInput

part2 :: IO Int
part2 = snd . foldl' moveRobot ('r', 0) . sortOn (sortIndices M.!) <$> getInput
  where
    sortIndices = M.fromList (zip "rvbgyo" [0 ..])

moveRobot :: RobotState -> Char -> RobotState
moveRobot (currentPosition, totalDistanceMoved) nextPosition =
  (nextPosition, totalDistanceMoved + distance currentPosition nextPosition)

-- this is horrible isn't it
-- I guess I could store distances in a map or something
distance :: Char -> Char -> Int
distance from to =
  if from == to
    then 6
    else (distanceIndices M.! to - distanceIndices M.! from) `mod` 6
  where
    distanceIndices :: M.Map Char Int
    distanceIndices = M.fromList (zip "roygbv" [0 ..])

getInput :: IO String
getInput = readFile "./fixtures/input2.txt"
```
