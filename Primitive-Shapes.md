---

# Primitive Shapes:

The current version of SDLX (alpha1 / 0.0.1) offers functionnality to draw Rectangles and Lines:

## Rectangles:

To make a rectangle, we have to make an instance of the Rect class, like so:

```cpp
int main(int argc, char** argv) 
{

    Window win("WINDOW CAPTION", WINDOWWIDTH, WINDOWHEIGHT, RESIZABLE);    

    bool run = true;

    Event e;

    Rect rect(X, Y, WIDTH, HEIGHT, COLOR); //creating a rectangle

    while(run)
    {
        while (e.checkEvents())
        {
            if (e.quit())
            {
                run = false;
                break;
            }
        }
    }

    win.quit();
    return 0;
}
```

The rect class takes 4 arguments:

#### Rect Position:

Defined with 2 numbers, x and y (float or int or short or double)

### Rect Size:

Defined with 2 numbers (width and height) could be float or int or short or double

### Rect Color:

Defined with an array of 3 ints (rgb values) ranging from 0 to 255, you could also use getRGB() function wich takes a string and returns an array of 3 numbers, this function currently supports only the colors: "red", "lightRed", "green", "lightGreen", "blue", "lightBlue", "black", "white", "grey", "lightGrey", "yellow", "cyan", "purple"

### Drawing a Rect:

To draw a rect we need to call its __draw__ function inside the window __beginDrawing()__ and __endDrawing()__ functions, and pass it the screen renderer, like so:

```cpp
int main(int argc, char** argv) 
{

    Window win("WINDOW CAPTION", WINDOWWIDTH, WINDOWHEIGHT, RESIZABLE);    

    bool run = true;

    Event e;

    Rect rect(0, 0, 50, 50, getRGB("white")); //creating a rectangle on the top left of the screen

    while(run)
    {
        while (e.checkEvents())
        {
            if (e.quit())
            {
                run = false;
                break;
            }
        }

        win.beginDrawing();
            rect.draw(win.getRenderer());
        win.endDrawing();
    }

    win.quit();
    return 0;
}
```

### Some Rect Function and Attributs:

#### Functions:

| Function Name              | What it does                                                         |
|:--------------------------:|:--------------------------------------------------------------------:|
| getColor()                 | return an array with the RGB values of the rect color                |
| setColor(RGB VALUES)       | sets the rect to color to the RGB values that were passed            |
| moveBy(inX, inY)           | moves the rect by inX in the x axis and by inY in the y axis         |
| setPos(inX, inY)           | sets the rect position to inX in the x axis and by inY in the y axis |
| collideRect(a Rect object) | checks if the rect is colliding with the one passed to this function |

#### Attributs:

x: defines the position of the rect in the x axis

x: defines the position of the rect in the x axis