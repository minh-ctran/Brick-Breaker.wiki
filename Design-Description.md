This Brick Breaker game is divided into 7 Verilog files, each containing one module that makes up the game: brick_breaker.v, ball.v, brick.v, clk_convert.v, draw.v, paddle.v, and vga_driver.v. The module brick_breaker.v is the top-level module that calls the other modules to run the game. Comments are added to the code to make it easier to follow. 

## brick_breaker.v

This is the top-level module for the game. This module instantiates and connects all the other modules to enable different game data to flow between each other and the game to run. In addition, this module also determines the overall logic for the flow of the game, implemented as a Finite State Machine (FSM). This FSM includes 5 states: START, PLAY, CHECK_STATUS, WIN, and LOSE.

START is the state every game object is static as the game is idle, waiting for the 'launch' to go high. The 'launch' signal will go high when the 'start' signal, which is pinned to KEY1 on the DE2-115 board, goes low (due to the active low input of the key). Once the 'launch' goes high, the FSM will transition to state PLAY.

PLAY is the state where most of the game features take place. It is where the bricks descend towards the bottom of the game screen, the ball bounces around the game environment, and the player can move the paddle left or right using 2 buttons on the board, with KEY3 being the left input and KEY2 the right input. 

After PLAY, the FSM transitions to the CHECK_STATUS state, where the game will check whether the game has been won or lost. If the winning condition is fulfilled (all the bricks are destroyed), the FSM will transition to the WIN state, and the 'victory' signal will go high, indicated by LEDG6 being lit up on the board. On the other hand, if any of the losing conditions are met, the 'game_over' signal will go high, indicated by LEDG5 being lit up on the board. 