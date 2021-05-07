# Game.py

Description:
Game is a class that represents the singular game instance object that the user can instantiate and get
access to the game and board state. It represents a single instance of a game.

Instance variables:
* board: the 8 x 8 x 8 board
* white\_pieces: a set that hashes white Piece objects
* black\_pieces: a set that hashes black Piece objects

Static variables:
* is\_white\_turn: tells us whose turn it is.

Functions:
* init(): get a board, initialize the board, populate pieces dict with pieces
* initialize(): setup default start to game
* make\_move(x, y, z, x', y', z'): moves a piece. 
