Psuedo code here...
What functions, variables, situations are we handling?

## Starting Conditions
### EggSeed
Egg is seeded at the start of the game (and each time it gets eaten). 
Egg will be placed at least 4 pixels from the edge of the screen
Egg is animated with a EggSeedAnimation that shows pixels spreading outwards
When an egg is eaten by worm head touching it, the EggEatenAnimation plays displaying another effect TBD, the score goes up by 1 and the worm length goes up by 1 unit

### Score
Score starts at 0 and goes up by 1 for each eaten egg

### WormStart
Worm is spawned randomly within the middle 60% of the matrix with a length of 3 units (if head is 1 pixel, worm is 3 pixels long. if head is 2x2 pixels, worm would be 2x6 pixels, etc.)
Worm is spawned with a head location, starting speed,and starting direction and begins to move after 2 seconds...
Worm can only move left or right compared to current direction. Pushing forward or backward doesn't do anything. Worm continues moving in current direction at its current speed unless it hits a wall, eats an egg, or a key is pressed causing a left or right turn.
Worm grows by one unit for each egg eaten and speed increases by 5%.
