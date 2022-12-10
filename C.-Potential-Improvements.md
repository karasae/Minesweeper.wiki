The largest improvement we would make is to allow for a second user to play a game of minesweeper with a hidden version of the board created via the current method by a different user. This could be achieved with a second board in memory that would update its contents to reveal the element at the corresponding coordinates in the original board when the user revealed it.

The next improvement would be to allow for the board to be randomly generated. However, to allow this there are some more kinks in the logic that need to be worked out before the randomized board could be generated.

Lastly, after randomized boards, we would implement a difficulty select.