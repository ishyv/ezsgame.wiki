# Object Class

The Object class in ezsgame is the base class for all game objects. It provides a convenient way to handle the position, size, and styles of objects on the screen.

When creating an object, you can specify several optional parameters, such as the position, size, and styles of the object. You can also specify a parent object for the object, which will determine its position and size relative to the parent.

Additionally, the Object class has a components attribute, which is a list of components that can be added to the object to provide additional functionality. A component is a class that defines a specific behavior or functionality for an object, such as handling user input or animation.

You can also handle events with the object by using the add_event decorator. This decorator allows you to specify a function that will be called when a specific event occurs on the object.

In the game loop, the update method is used to update the object and display it on the screen. The draw method is used to draw the object on the screen.

Additionally, the Object class has a on_draw method that allows you to specify a function that will be called after the object is drawn. This can be useful for adding additional visual effects or for displaying debugging information.

Overall, the Object class in ezsgame provides a simple and intuitive way to handle game objects and their properties, making it easy to create games and interactive applications with Pygame.

# Example Usage

```py
# Initialize a new object
# NOTE: you most likely shouldn't initialize an object thought the `Object` class.
my_object = Object(
    pos=(100, 100),
    size=(50, 50),
    color="red",
    parent=window
)
```
# Object class (Glosary)

## Attributes

- `pos`: A tuple representing the position of the object, relative to its parent object.
- `size`: A tuple representing the size of the object.
- `window`: A reference to the Window object that the object is drawn on.
- `id`: A unique identifier for the object.
- `components`: A list of Component objects that are attached to the object.
- `behavior`: A dictionary of the object's behavior, such as whether its position is dynamic or static.
- `parent`: The parent object that the object is nested within.

## Methods

- `add_child`: Adds a child object to the object.
- `on_draw`: Adds a function to be called after the object is drawn.
- `remove_on_draw`: Removes a function from being called after the object is drawn.
- `_get_collision_box`: Returns a list of points representing the object's collision box.

