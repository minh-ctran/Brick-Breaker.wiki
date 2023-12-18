This Brick Breaker game is divided into 7 Verilog files, each containing one module that makes up the game: brick_breaker.v, ball.v, brick.v, clk_convert.v, draw.v, paddle.v, and vga_driver.v. The module brick_breaker.v is the top-level module that calls the other modules to run the game. Comments are added to the code to make it easier to follow. 

## brick_breaker.v

This is the top-level module for the game. This module instantiates and connects all the other modules to enable different game data to flow between each other and the game to run. In addition, this module also determines the overall logic for the flow of the game, implemented as a Finite State Machine (FSM). This FSM includes 5 states: **START, PLAY, CHECK_STATUS, WIN, and LOSE**.

**START** is the state every game object is static as the game is idle, waiting for the 'launch' to go high. The 'launch' signal will go high when the 'start' signal, which is pinned to KEY1 on the DE2-115 board, goes low (due to the active low input of the key). Once the 'launch' goes high, the FSM will transition to state PLAY.

**PLAY** is the state where most of the game features take place. It is where the bricks descend towards the bottom of the game screen, the ball bounces around the game environment, and the player can move the paddle left or right using 2 buttons on the board, with KEY3 being the left input and KEY2 the right input. 

After PLAY, the FSM transitions to the **CHECK_STATUS** state, where the game will check whether the game has been won or lost. If the winning condition is fulfilled (all the bricks are destroyed), the FSM will transition to the **WIN** state, and the 'victory' signal will go high, indicated by LEDG6 being lit up on the board. On the other hand, if any of the losing conditions are met, the FSM will transition to the **LOSE** state, where the 'game_over' signal will go high, indicated by LEDG5 being lit up on the board. 

## ball.v

This module controls the movement and collision of the ball. It takes in as inputs the x and y coordinates of every other game object, including the paddle and the 6 bricks. When 'rst' goes low, the x and y positions of the ball are initialized at roughly the middle of the paddle. The FSM for this module includes 5 states: START, MOVE, COLLIDE, BOUNCE, DONE, and ERROR.

**START** initializes the speed of the ball, 'dx' and 'dy', along with the various collision flags, including the paddle, the bricks, and the special flags that determine which direction the ball will bounce. START also initializes the 'delay' signal that counts the number of clock cycles and the 'destroyed' signal, will indicate whether the ball has touched the "death zone". 

**MOVE** is the state that moves the ball across the game area and resets 'delay' to 0 after 'delay' has reached 25,000,000 clock cycles. Otherwise, 'delay' will simply be incremented by 1. 

**COLLIDE** is the state that detects the collision between the ball and the other objects. Depending on the object and the position that the ball hits, there are several different ways that the movement of the ball changes. If the ball hits either side of an object or either of the side walls, the 'dy' speed will change its sign; if the ball hits the top or bottom of the game object, the 'dx' will switch signs. The paddle is divided into 4 areas and the linear movement of the ball will change its slope depending on which region is hit. 

The **BOUNCE** state will change the movement of the ball according to the flags set during the COLLIDE state.

The **DESTROYED** marks the ball as destroyed and this will set off the 'game_over' flag in the brick_breaker.v module.

Finally, the **ERROR** state is an error state in case the state is not one of the "legal" ones. 

## brick.v

This module controls the movement and collision of the bricks. It takes in as inputs the x and y coordinates of the ball. When 'rst' goes low, the x and y positions of the ball are initialized at the specified inputs 'init_x' and 'init_y', and the various flags are initialized at 0. The FSM for this module includes 4 states: EXIST, NOT_EXIST, COLLIDE, and MOVE.

At **EXIST**, the flags 'exist', indicating whether the brick has been destroyed, and 'game_over' are updated depending on the position of the brick relative to the ball and the "death zone". 

**MOVE** controls the downward movement of the brick at a speed of 1 pixel every 50,000,000 clock cycles, which is 1 second when using the 50MHz internal clock of the board. This state checks the condition of 'delay' to determine whether to move the brick; after the brick is moved, 'delay' is set back to 0. 

**NOT_EXIST** is the state that indicates that the brick is destroyed. At this state, the 'exist' signal goes low, and 'delay' is set at 0, as there is now no need to keep track of the clock cycles.

Finally, **COLLIDE** determines whether to transition to **MOVE** or **NOT_EXIST**, depending on whether the brick has been destroyed by the ball.

## clk_convert.v

This module converts the 50MHz internal clock to the 25MHz clock for the VGA. The code is borrowed from Syd Marino and Gavin Meeker's project. 

## draw.v

This module draws the game object on the VGA screen. The basic structure of this module is borrowed from Syd Marino and Gavin Meeker's project, with major changes to fit the logic of this game. The ball is colored red while the paddle and the bricks are colored white. The ball and paddle are always visible on the screen, while the bricks will disappear once they've been destroyed by the ball. If the winning condition is fulfilled, the game screen will turn white; if a losing condition is fulfilled, the game screen will turn red.

## paddle.v

This module controls the movement of the paddle. It takes 2 inputs, 'left' and 'right', that allow player to move the paddle horizontally, while its vertical position remains fixed near the bottom of the game area. 

## vga_driver.v

This module controls the VGA signals for the monitor. The code is borrowed entirely from Syd Marino and Gavin Meeker's project. 