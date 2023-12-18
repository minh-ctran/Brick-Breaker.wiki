Welcome to the Brick-Breaker wiki!

This project was created by Minh Tran for the course ECE287: Digital Systems Design at Miami University, Ohio. 

The goal of this project was to create a simplified version of the classic game Brick Breaker. The essential features of all iterations of this game include a paddle, a ball that moves around the game environment, and a number of bricks. The goal is to slide the paddle horizontally to try to control the movement of the ball, which bounces off the paddle, the "walls" of the game environment, and the bricks. If a brick is hit by a ball, it is destroyed. The game is won if all the bricks are destroyed. 

This version of the game, designed to be played on an Altera DE2-115 FPGA board, includes a ball, a paddle, and a row of 6 bricks that slowly descend toward the bottom of the game screen, which is displayed on a 640x480 VGA screen. The game is won when all 6 bricks are destroyed. The game is lost when the ball or any of the bricks hits the bottom of the game screen, dubbed "the death zone" or when any brick touches the paddle. 

Due to significant time constraints, loss of access to the university-provided FPGA board, and complications during the development process, the full intended game couldn't be successfully implemented. This report details the full vision for this game and the development process as a reference to anyone interested in using this project for their own work. 
