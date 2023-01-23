# Style Object

The Style class in ezsgame is responsible for handling the styles of the objects. It provides a convenient way to handle the visual aspect of the objects.

When creating an object, you can specify several optional parameters, such as the color, margins, border radius and visibility of the object.

You can also set the color of the object by passing a string or tuple of RGB values. The margins and border radius can be set by passing an iterable of Measure.

The styles class also has a resolve method that makes sure that the styles are in the right format before being applied to the object.

Overall, the Styles class in ezsgame provides a simple and intuitive way to handle the visual aspect of the objects, making it easy to create games and interactive applications with Pygame.

# Example Usage

```py
from ezsgame import *

# Initialize an object
some_rect = Rect(
    pos=(100,100), # Position of the object
    size=(50,50), # Size of the object
    styles={
        "color":"red", # Color of the object
        "margins":"10px", # Margins of the object
        "border_radius":"50%", # Border radius of the object
        "visible":True # Visibility of the object
    }
)
```

# Styles Class (Glosary)

## Attributes

- `color`: It sets the color of the object. It can be specified as a string (e.g. "white"), a tuple of RGB values (e.g. (255, 255, 255)), or an instance of the Color class.
- `margins`: It sets the margins of the object, specified as an iterable of Measure (e.g. [10px, 5%, 2/3])
- `border_radius`: It sets the border radius of the object, specified as an iterable of Measure (e.g. [10px, 5%, 2/3])
- `stroke`: It sets the stroke width of the object.
- `visible` : It determines whether the object is visible or not.

## Methods
- `resolve` : It resolves the styles to pixels and calculates the final values of the attributes.

##  Types
- `Measure` : It is a union of Percent, Pixels, and Fraction.
- `percent` : It is a pattern that matches the Percent type.
- `pixels` : It is a pattern that matches the Pixels type.
- `fraction` : It is a pattern that matches the Fraction type.
