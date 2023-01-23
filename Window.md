# Window Object 
The Window class in ezsgame is responsible for creating and managing the game window. It provides a convenient way to handle the game loop, events, and the drawing of objects on the screen.

When creating a window, you can specify several optional parameters, such as the size, color, caption, and whether to show the FPS or not. You can also set a background image for the window by passing the path to an image file.

Once the window is created, you can add objects to it using the add_object method. This method takes an instance of the Object class or any of its subclasses as a parameter.

You can also handle events with the window by using the add_event decorator. This decorator allows you to specify a function that will be called when a specific event occurs on the window or on an object within the window.

In the game loop, the check_events method must be called to handle the events, and the fill method is used to clear the screen. The update method is used to update the window and display the objects on the screen.

Additionally, the window has a surface attribute, which is a Pygame surface representing the window. This attribute can be used to directly draw on the window using Pygame's drawing functions.

Overall, the Window class in ezsgame provides a simple and intuitive way to handle the game window and the objects within it, making it easy to create games and interactive applications with Pygame

# Example Usage

```py
from ezsgame import *

# Initialize a new window object
window = Window(
    title="My Game", # Title of the window
    size=(800, 600), # Size of the window (width, height)
    color="white", # Background color of the window
    show_fps=True, # Show the current fps in the window
    resizable=True # Allow the window to be resized
)

# Main game loop
while True:
    # Check for any events (such as mouse clicks or key presses)
    window.check_events()
    
    # Clear the window
    window.fill()
    
    # Draw any objects here
    
    # Update the window
    window.update()
```

### Explanation

In this code snippet, we first import the ezsgame library using the import * statement. Then, we create a new Window object by calling the Window() class. We pass several arguments to the class constructor:

title: The title of the window that will be displayed in the title bar.
size: The size of the window, specified as a tuple of width and height.
color: The background color of the window, which can be specified as a string (e.g. "white") or a tuple of RGB values (e.g. (255, 255, 255)).
show_fps: A boolean value that determines whether the current fps (frames per second) will be displayed in the window.
resizable: A boolean value that determines whether the window can be resized by the user.
Next, we have the main game loop, which is executed repeatedly while the game is running. Inside the loop, we first check for any events (such as mouse clicks or key presses) by calling window.check_events(). This allows us to respond to user input in our game.

We then clear the window by calling window.fill(), which fills the entire window with the specified background color. In this case, the window will be filled with white.

We can then add any objects to the window, for example, shapes, text and images, by calling their draw() method.

Finally, we update the window by

# Window Class (Glosary)

## Attributes

- `size`: It is a tuple that sets the size of the window.
- `title`: It sets the title of the window.
- `icon`: It sets the icon of the window.
- `depth`: It sets the color depth of the window.
- `vsync`: It enables or disables the VSync.
- `fullscreen`: It makes the window fullscreen.
- `resizable`: It enables or disables the resizing of the window.
- `color`: It sets the background color of the window.
- `fps`: It sets the fps of the window.
- `show_fps`: It enables or disables the disp> lay of the fps in the window.

## Methods

- `load_icon`: It loads an icon for the window.
- `shake`: It shakes the window.
- `get_fps`: It returns the current window fps.
- `check_events`: It checks and manages the events, should be called in the main loop.