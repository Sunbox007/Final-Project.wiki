
Name : Qin Huai Instructor : Peter Jamison Section : ECE 387 Date : 5.9.2022

# Welcome to my project

Hi everyone, I plan to make a ping pong game by using arduino uno, and lcd, and several buttons. 

As a catalog, my final report will start with a goal first, and then give a specific introduction about materials.

After finishing the introduction part, I plan to do the wiring step by step and show a picture about how to wire this project.

Next is the coding part. Since I refer to the code online, I will explain specifically about how this code does the work.

As a conclusion, I will go over all of the information, and paste the demo and reference.

# Introduction

As a general conclusion, this toy game is a video game. 

We can use the arduino and lcd print words, count the numbers, and move the stuff we print.

These functions consist of three parts of this game.

On the first part, lcd prints a signal to ask users if they want to start the game.

After users ensure they want to start the video game, we print paddles, and ball.

The hardest part is to use 4 buttons to control the paddles to do actions of up and down.

Also, the ball should set a normal speed and reflection rule for its movement.

When we finish coding the movement of the paddles and ball, we can do the third part.

Count the scores when the player does not catch the ball, and showing the counting on the screen is the main function of the third part.

After we repeat these actions until one user gets 7 points first, we print the message of the winner.

# Materials

An LCD screen-This is the main stuff to print the whole game. When we want to use it in our game, we need to prepare the LiquidCrystal library.
 
![](https://github.com/Sunbox007/Final-Project/blob/main/Arduino-Tutorial-for-Interfacing-I2C-LCD.webp)

An Arduino uno-Arduino is an open-source microcontroller board based on the Microchip ATmega328P microcontroller and developed by Arduino.cc

![](https://github.com/Sunbox007/Final-Project/blob/main/Introduction-to-Arduino-UNO.png)

4 buttons-Any buttons are ok, but for easy users to click, I use big buttons.

![](https://github.com/Sunbox007/Final-Project/blob/main/COM-10302.webp)

4 resistors-This function is to connect buttons with negative power.

![](https://github.com/Sunbox007/Final-Project/blob/main/Best-Price-Of-High-Current-CR-CRS-336x252.jpg)

22 wires-Connect devices, and let electricity go through.

![](https://github.com/Sunbox007/Final-Project/blob/main/81lyrrBqMIL._AC_SX679_PIbundle-120%2CTopRight%2C0%2C0_SH20_.jpg)

# Connection

This picture shows us the wiring of the lcd to the arduino.

From the picture, we can see the vss, vo, Rw, and K should connect to the ground. - This connect the ground poart

For the 5v voltage, the A, and vcc should connect to. - Set about the positive port.

The other remain ports from D4-D7 can connect to port 6 to port 9 on the arduino uno.- This step is the necessary connection for arduino to print pictures

Rs and E are connected to the 12 and 11 ports. - The LiquidCrystal lcd(RS, EN, D4, D5, D6, D7) makes the library to give the rule of what lcd screen should print, by using these ports

![](https://github.com/Sunbox007/Final-Project/blob/main/IMG_0825.JPG)

Next we can see, we use port 10, and port 5 to control the player 1's button. - port 10 connects to the down button, and port 5 connects to the up button.

The player 2 uses port 2, and 3. - The port connects with the down button, and port 3 connects with the up button.

We also make a wire to connect all of their negative ports to the ground, and the positive can be connected to 3.3v. - If we disconnect with one button, the other buttons' action will not be canceled. The outcome is the paddle will go to the top or bottom.
![](https://github.com/Sunbox007/Final-Project/blob/main/IMG_0824.JPG)

# Coding
For the coding part, the code makes a lot of parts like making a ball, making paddles, printing the game background......

I will introduce all of the important points of the code.

**Paddle:**

First is the paddle. To make a paddle, we need to make an array to store the value of each row of the Character Column for the Player's Paddle.

Then we can set the possible movement of the paddle, by adding or minutes the value of the array. 

To use it, we also need to print it on the lcd screen.

In this situation, we can use the variables of players' names like , we put the first player's paddle on the 1, and the second player on the 14.

**Print game:**

This method is the main rule of the game.

It prints the start game with a click of a button first, and then defines the scores for players. -We set the buttons as an input, if it is clicked, it shows it is high, and start the game. Print-score method also sets the place for printing the values.

If the game is over, it also prints a message with which player wins.- This method also set the player's name and where the message should be printed.

**Ball:**

This class prints the ball using the same way as paddle, but the difficult part is to set the position of the ball.- The size of the array of the ball is only half of the paddle since the ball is in the middle.

Since the ball should has a position to send at the beginning to the players, and when it touch the player's paddle, it should change the direction of the movement.- This is set in the update_ball method, it update the position of the ball, and if the ball's x-ray is 7, then means it reach one of the player.(8 is a half of 2x16 lcd)

It is also the same as the wall, the ball should change the direction when it touches the wall.- Set success at controlling the y direction of the ball. If the ball is hit the button or top, the code asks the coefficient of direction to be -1, which means opposite the direction.

After the ball over the paddle, the score should plus one to the opposite player.- This is set in the award_point method, when the x-ray of the ball is over 8. Ball starts at the middle, so if the store value is over 8, then it means it reaches one side.

**Set_up:**

Now we go to the set up part, we define the users' paddles, and all input variables, and print the start game method and ball object first.

Then we set the player 2 through the interrupt, and get the value of input for player 2' buttons' position.

For player 1, we only need to change the pin interrupt service routines.

After that, we use a loop to update the position of the ball, and the paddles of 2 players.

# Demo

Here is the link for a YouTube video. I try to control two paddles, and play one game.
https://youtu.be/0vT_sP0ZHBk

In the video, we can see the red buttons can move the paddle of player 1 up, and the blue one can move the paddle down.

Green button will control the second player's up, and yellow one is down.

At first, I click a random button to start the game, and player 2 win the game finally.

# Reference

AeroArduino,Arduino hobbyist, https://aeroarduino.com/arduino-hobbyist/tinkercad/arduino-ping-pong-lcd/

This website does the coding, and tries it one the online arduino for this game.
