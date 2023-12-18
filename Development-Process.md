## Overview

The original idea for this game was suggested by Dr. Peter Jamieson, the course instructor. The design process started with the game logic. With inputs from Dr. Jamieson, Minh Tran formulated the math behind the game that controls how the game objects move, how the bricks will be destroyed, and how the balls will bounce as it hits an object. The process took around a week in total, from scratch work on paper and implementation in Verilog. After the game logic comes the implementation of the display of the game, which took around 2 days. Unfortunately, due to several setbacks and complications throughout the development process, the game couldn't be fully implemented with all the planned features. 

## Setbacks and problems

### Display

Even though the implementation of the code only took around 2 days, the process of building the visual modules for the game took around a week, due to the initial difficulties with understanding how VGA signals work. In the end, the vga_driver.v and draw.v modules were successfully implemented, thanks to the help of Syd Marino and Gavin Meeker. 

### Game Logic

There are a few significant problems with the game logic. Firstly, the ball doesn't move as intended. When the 'launch' signal goes high, the ball doesn't move upward at a 45-degree angle as implemented, instead just staying stationary for a few seconds before moving straight down and hitting the bottom, where it is stuck at the DESTROYED state. Furthermore, the paddle doesn't move 1 pixel at a time with every push of the buttons as intended, instead of switching between either end of the game area. This problem could be due to the internal clock of the board and the lack of a debouncer module to eliminate the noises after pushing the buttons. Furthermore, the bricks don't move at all, only staying at their initial positions. This is due to the 'exist' signal for all of them going low the moment the 'rst' signal goes high. So far, there are still no explanations for why this is the case. All of the bricks being marked as non-existent lead to the 'victory' signal going high before the game even starts.

### Testing and demonstration

Towards the end of the development process, as Minh Tran attempted to fix the problems with the game logic, he couldn't test his new code due to the sudden loss of access to the DE2-115 board used for the course. This was because, at the end of the semester, access to the electronics lab that houses the board was locked for all students. Due to oversight on Minh's part, there are no video recordings of the game being played, save for one image of the screen that shows the game area. 

![291244108-f26dc4b6-9e9e-4a49-b1e3-87fbcd888f77](https://github.com/minh-ctran/Brick-Breaker/assets/113205948/16a3d0b9-a84e-4b4c-af3b-663c7e762a64)
