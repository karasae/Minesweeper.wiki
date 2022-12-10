# Files
Our Minesweeper was written primarily in the top level module "minesweeper.v", with instantiated modules for the VGA display. We designed it in this fashion so we didn't need to have multiple FSMs interacting with each other.

## minesweeper.v
This module displays the 9X9 default grid, and then waits for further input from the user. This module edits the grid according to instruction from the user, and displays the updated board before allowing another input. The reset procedure is also handled by this module, setting each element of the board to 0 before displaying again.

## minesweeper.c
This is not a functional part of our project, it was an exercise to prove this implementation of "Minesweeper" was functional. This C program generates a randomized minesweeper board and guarantees the first reveal is not a mine.

## ezboard.v
This module is onboard RAM that represents the 9X9 game board. Each of the 81 4-bit words represent an element state from the game "Minesweeper": Blank, 1-8, "mine", and "flag". This is achieved by the decimal representation of 0-10 in the previously listed order. e.g. "flag" is represented as 10.

## pixel_files
There are 11 mif files that each hold 81 3-bit RGB values in decimal. Each representing a different element of the game "Minesweeper", 1-8, flag and a mine. For example, with the zero/blank pixel, the border value represented for that color is 7. While the background value represented for that color is 1. Each pixel has our own art/design. 

## vga_adapter.v
## vga_address_translator.v
## vga_controller.v
## vga_pll.p
these modules handle the output through the VGA cable to the display