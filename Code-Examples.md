# Controllable Player
```py
from ezsgame import *
from ezsgame.futures.controller import Controller

# Initialize window
window = Window(title="Controllable Player Game", show_fps=True)

# Initialize player
player_speed = 25
player_controller = Controller(keys=["a", "d", "w", "s"], speed=[-player_speed,player_speed,-player_speed,player_speed])
player = Rect(pos=("center", "center"), size=(50, 50), color="blue")

# Main loop
while True:
    window.check_events()

    # Move player based on user input
    player.pos += player_controller.get_speed("simple")

    # Keep player within window bounds
    player.pos.x = clamp(player.pos.x, player.size.width/2, window.size.width - player.size.width/2)
    player.pos.y = clamp(player.pos.y, player.size.height/2, window.size.height - player.size.height/2)

    # Clear screen
    window.fill("black")

    # Draw player
    player.draw()

    # Update window
    window.update()
```

# Bouncing Ball Game

```py
from ezsgame import *
from random import choice

# Create the main window for the game
window = Window(title="Bouncing Ball - (Code Sample)", show_fps=True)

# Create the ball object
ball = Circle(
    pos=Pos("center", "center"), # position the ball in the center of the window
    radius=30,
    color="white" # set the color of the ball to white
) 

# Create variables to store the ball's speed
speed: List[int] = [choice((-5, 5)), choice((-5, 5))] # start with random speed

# Main game loop
while True:
    window.check_events()
    window.fill("black")

    # Game logic

    # Check if the ball hits the top or bottom of the window
    if (ball.pos.y - ball.radius) <= 0 or (ball.pos.y + ball.radius) >= window.size.height:
        # Invert the y-speed to make the ball bounce
        speed[1] *= -1

    # Check if the ball hits the left or right of the window
    if (ball.pos.x - ball.radius) <= 0 or (ball.pos.x + ball.radius) >= window.size.width:
        # Invert the x-speed to make the ball bounce
        speed[0] *= -1

    # Add the speed to the ball's position
    ball.pos += speed 

    # Drawing
    ball.draw() # Draw the ball on the screen

    window.update() # Update the screen
```
