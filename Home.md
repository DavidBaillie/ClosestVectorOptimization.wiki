Welcome to the Wiki!

This is a simple program I made to improve the speed at which you can find the closest point to a predetermined position in 3-space. Standard method uses Pythagorean Theorem to find the closest point by checking all others in a set, this solution works by culling the larger set to a smaller one using a threshold value calculated through the sum of differences in a position.

From personal testing I noted a time reduction by a factor of 7 on various pool sizes. The more clustered a various sets are, the faster the solution will run.
