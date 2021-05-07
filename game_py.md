# Game.py

Description:
Game is a class that represents the singular game instance object that the user can instantiate and get
access to the game and board state. It represents a single instance of a game.

Instance variables:
* board: the 8 x 8 x 8 board
* pieces: a dictionary that hashes a Piece object via an ID.

Static variables:
* is_white_turn: tells us whose turn it is.

Functions:
* init(): get a board, initialize the board, populate pieces dict with pieces
* initialize(): setup default start to game
* make_move(x, y, z, x', y', z'): moves a piece. 
