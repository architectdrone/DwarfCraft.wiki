# Location

Ore veins are distributed randomly throughout the world. Their density does _not_ increase as depth increases. Instead, the size of ore deposits increases.

# Ore Type

Ore type is also completely random. A diamond ore vein is no more or less common anywhere in the world than a coal ore vein. (Even though a diamond vein might have a size of zero at low enough depths)

# Size

The only thing that increases as depth increases is size.  As a general rule, ore veins for a particular ore increase in size as depth increases. More specifically, every ore has a depth that is defined as where it becomes "common". At this depth, the size of an ore vein is equal to ORE_POCKET_SIZE. Below this depth, veins are of a size greater than ORE_POCKET_SIZE, above, less.

# Shape

I couldn't figure out a good way to make a shape that is both irregular, contains the number of ores that is specified by size, and is computationally cheap, so I randomized the shape. 