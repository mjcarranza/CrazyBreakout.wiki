Breakout is a video game developed by Steve Wozniak in 1976 which consists of a paddle placed in the on the bottom of the window, and is controlled by the player who can move it to the left or to the right trying not to let the ball get out the playing area. When the ball touches the paddle, it bounces with a diferent angle and speed.
The idea is that the ball makes contact and destroys the blocks that are in the upper part of the screen. As more blocks are destroyed, more points are added. The color of the block determines the obtained score.

A very similar game will be developed, with the following characteristics:

➔ Instance: a game instance is conformaed by the player (client) and the blocks that are placed in the upper half of the playing area.

➔ Blocks: the blocks will have a 5 px side square shape, they will be different types of blocks:

    ◆ Common: they give 10 points, these are broken with a single touch of the ball.

    ◆ Double: they give 15 points but needs 2 hits of the ball.

    ◆ Triple: they give 20 points but needs 3 hits of the ball.

    ◆ Internal: they give 30 points as long as it is destroyed with the white ball in depth mode.

    ◆ Deep: they do not score points and are not destroyed. When the ball with hits these blocks you get a depth level, if you hit them with 
      a depth level, you get 2 more additional depth levels and so on.

    ◆ Surprise: The mandatory surprises are:

        ● Increase the speed of the ball.

        ● Slow down the ball.

        ● Increase the size of the paddle.

        ● Decrease the size of the paddle.

➔ Game start: Client-server communication must be stablished through sockets. The connection of the client with the server must be done indicating the IP and port of the server and also must enter a name. All the logic of the game must be on the server and the client is for deployment, so that the user can interact with the server.

➔ Game Bar: When a player enters, the instance is created. The player will start with a determined paddle size. During the running time, the bar may increase or decrease through surprises and may decrease if the balls are lost (come out from the bottom of the screen). The paddle will be able to rotate on its axis so that a ball can be shot in any direction with more power.

➔ White Balls: As time passes the white balls become faster and appear more, if the player loses white balls, the size of his paddle will decrease.

➔ Game End: The game ends when all the white balls are lost or when they are lost enough for the bar to disappear.