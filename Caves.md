The [cave generation algorithim](https://github.com/architectdrone/DwarfCraft/blob/9d3c5f0b7f63818351e743d09363083813f8b870/caves.py#L64) is pretty simple. 

1. We start with a vector, initialized to zero, and a position. 
2. The area surrounding the position is cleared out.
3. The vector is "mutated", so that it points one block away, in any of the 8 directions available.
4. Set the position to the sum of the position and the vector.
5. Go to 2. (Do this for the number of times specified with the ITERATIONS parameter)

The [populate](https://github.com/architectdrone/DwarfCraft/blob/9d3c5f0b7f63818351e743d09363083813f8b870/caves.py#L120) function handles placing more than one cave. Along with parameters that the cave generator needs, it also takes a parameter FILL_CUBE_SIZE. This parameter makes it so that one cave is each region of that size. So, if it was 16, we would place one cave is each 16x16x16 region.

We also return information about the shape of the cave. This is used by the [fast edge detection algorithm](https://github.com/architectdrone/DwarfCraft/wiki/Edge-Detection#get_edges_fast).