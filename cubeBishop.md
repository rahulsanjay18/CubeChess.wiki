# Bishop
## Movements and Captures
The bishop behaves similarly to that of the equivalent in 2D. Every bishop takes as many vertex steps in one direction.
### Relative Movements from 0
(1, 1, 1) (1, 1, -1) (1, -1, 1) (1, -1, -1) multiplied by any scalar C such that C is between -8 and 8.
### Captures
Captures where it moves.
### Piece Reach
This piece can only reach 1/4 of the entire board. We can see this by looking at the possible single step moves that the bishop can do and where those can reach within a slice of 2 xy planes.  
o := place that the first layer of the two layer slice that a Bishop can reach  
x := place that the second layer of the two layer slice that a Bishop can reach  
| - | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| 1 | o |   | o |   | o |   | o |   |
| 2 |   | x |   | x |   | x |   | x |
| 3 | o |   | o |   | o |   | o |   |
| 4 |   | x |   | x |   | x |   | x |
| 5 | o |   | o |   | o |   | o |   |
| 6 |   | x |   | x |   | x |   | x |
| 7 | o |   | o |   | o |   | o |   |
| 8 |   | x |   | x |   | x |   | x |
 
Describing this numerically, we can say that, for some given position (here called (0, 0, 0)), for an odd slice number n, we can reach (2a+1, 2b+1, n) for any a, b from 0 to 3. Likewise, for the same ranges for a and b, for even slices, it can reach (2a, 2b, n).
## Starting Position
Pending further evaluation, but the current idea is to place two bishops on (2, 1, 1) and (6, 1, 1) for white and (2, 8, 8) and (6, 8, 8) for black. This ensures that the bishops can altogether cover half of the board. This is in contrast with 2D chess, where both bishops combined can cover all of the board. The reason why we're doing this is because we will have 5 "minor" piece types (bishop, knight, paladin, and priest) instead of 2. The  bishop and the warrior cover 1/4 of the
cubes, the priest and the knight cover 1/2 of the cubes, and the paladin covers all of the cubes. We may want to move paladin over to the  major pieces category, but further analysis needs to be done because I really don't know. The point is, we want the most cover without giving the player too many pieces. 
## Analysis of the Piece
(pending writing the program to figure out stuff)
