# Files
Our Minesweeper was written primarily in the top level module "minesweeper.v", with instantiated modules for the VGA display. We designed it in this fashion so we didn't need to have multiple FSMs interacting with each other.

## minesweeper.v
***
This module displays the 9X9 default grid, and then waits for further input from the user. This module edits the grid according to instruction from the user, and displays the updated board before allowing another input. The reset procedure is also handled by this module, setting each element of the board to 0 before displaying again.

### ezboard
***


### pixel_files
***
These