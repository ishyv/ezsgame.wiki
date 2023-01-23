# Bouncing Ball Game

```py
from ezsgame import *
from random import choice

# Create a window with a title
window = Window(title="Bouncing Ball - (Code Sample)")

# Create a white ball in the center of the window
ball = Circle(
    pos=Pos("center", "center"),
    radius=30,
    color="white"
)

# Set the ball's initial speed to a random value
speed: List[int] = [choice((-5, 5)), choice((-5, 5))]

# Main game loop
while True:
    # Check for any events (like closing the window)
    window.check_events()

    # Clear the window to black
    window.fill("black")

    # ---------- Game Logic -------------
    # Check if the ball has hit the top or bottom of the window
    if (ball.pos.y - ball.radius) <= 0 or (ball.pos.y + ball.radius) >= window.size.height:
        # If it has, invert the y-speed
        speed[1] *= -1

    # Check if the ball has hit the left or right of the window
    if (ball.pos.x - ball.radius) <= 0 or (ball.pos.x + ball.radius) >= window.size.width:
        # If it has, invert the x-speed
        speed[0] *= -1

    # Add the current speed to the ball's position
    ball.pos += speed

    # --------- Drawing -----------
    # Draw the ball on the screen
    ball.draw()

    # Update the window
    window.update()
```
