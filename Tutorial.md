# Basics
## Make a Position instance
~~~python
import minishogilib

position = minishogilib.Position()
~~~

## Set the position to the starting position
~~~python
position.set_start_position();
~~~

## Generate all possible moves
~~~python
moves = position.generate_moves()
~~~

## Get the next position for a given move
~~~python
position.do_move(move)
~~~

# Others
Under construction.

