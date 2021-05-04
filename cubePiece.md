# Piece Movement Notation

Since the pieces in this arrangement move in a 3-plane, this means that we need to use notation that is a little more complicated than the algebraic notation of the regular 2D version of chess. For ease of usage, we will use the xyz coordinate system as our way to designate movements. Movements and absolute coordinates, but context will differentiate them. For example, if a coordinate has a negative number in it, then it is obviously a movement because the bounds of our board are 0-7 for all coordinates. 

The cube, as everyone is aware, is a 3-D object with 8 verticies, 12 edges, and 6 faces. We will be moving between all combinations of verticies, edges, and faces. So,

Face move: (+-1, 0, 0), (0, +-1, 0) (0, 0, +-1)
Edge move: (+-1, +-1, 0), (0, +-1, +-1) (+-1, 0, +-1)
Vertex move: (+-1, +-1, +-1)

To denote moves on the board,  we just use the same type of notation as in chess. 
P - Pawn
N - Knight
L - Paladin
B - Bishop
T - Priest
R - Rook
Q - Queen
K - King

The format would be something like P002:

  P      0       0       2
  ^      ^       ^       ^
piece x-coord y-coord z-coord

So something like P002 means to move the first pawn to (0, 0, 2)

Maybe this is too hard to write down.
