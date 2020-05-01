There are currently 5 steps in world generation. These are listed in the command output window.

# 1. Load the World

Exactly what it says on the tin.

# 2. "Stonification"

We fill the area that we want to place caves with with stone. If the size parameter is N, the cube of stone is NxNxN, with origin at (0,0,0). (This will likely change in the future to be more modular)

# 3. "Oreification"

We place ore veins throughout our new stone cube. [The process](Ore) has the effect of making ores more common the lower they are, to differing degrees

# 4. "Cavification"

We make caves throughout the stone cube. [The cave creation process is pretty simple.](Caves)

# 5. Cave Decoration

This is the real meat and potatoes of the world generation. We check every edge, [and run a few checks to see if we need to make any alterations.](https://github.com/architectdrone/DwarfCraft/wiki/Cave-Decoration)

