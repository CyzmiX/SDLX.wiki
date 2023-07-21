
### Creating A Sprite:

Creating a sprite is as easy as it gets with SDLX! You just need to make a Sprite object like so

```cpp
#include <SDLX/SDLX.hpp>

int main(int argc, char** argv) 
{

    Window win("WINDOW CAPTION", WINDOWWIDTH, WINDOWHEIGHT, RESIZABLE);    

    bool run = true;

    Event e;
    
    Sprite spr("src/player.png", win.getRenderer(), X, Y, WIDTH, HEIGHT)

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

This object takes few arguments:

#### Image File:

the path to the image (__including its extension! like .png__)

#### Renderer:

Just pass in the __getRenderer()__ function from you previously created window (in this case win.getRendere()

#### X, Y, Width, Height:

Pretty self explanatory, x and y are for the postion of the sprite and width and height are the scale of the sprite

### Drawing a Sprite:

To draw a sprite simply call the function __draw()__ on the sprite you want to draw __betwen the begin and end drawing statment__ like so

```cpp
#include <SDLX/SDLX.hpp>

int main(int argc, char** argv) 
{

    Window win("WINDOW CAPTION", WINDOWWIDTH, WINDOWHEIGHT, RESIZABLE);    

    bool run = true;

    Event e;
    
    Sprite spr("src/player.png", win.getRenderer(), X, Y, WIDTH, HEIGHT)

    while(run)
    {
        while (e.checkEvents())
        {
            if (e.quit())
            {
                run = false;
                break;
            }
            win.beginDrawing()

            spr.draw(win.getRenderer())

            win.endDrawing()
        }
    }

    win.quit();
    return 0;
}
```

This function take only one argument

#### Renderer:

which is the window renderer (in this case win.getRenderer()



### Other Sprite Functions

| function name                         | what it does                                                                                                                                                            |
|:-------------------------------------:|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| kill()                                | deletes the sprite from memory                                                                                                                                          |
| isKilled()                            | returns true if the sprite is killed                                                                                                                                    |
| setHitbox(X, Y, WIDTH, HEIGHT, COLOR) | makes a hitbox for the sprite the x and y acts as offsets and the width and height determines how big the hitbox is and lasty the color is used when drawing the hitbox |
| hitboxUpdate()                        | needs to be called on the game loop when using collision betwen sprites or betwen sprites and rects                                                                     |
| collideSprite(Sprite object)          | checks if the two sprites are colliding duh (__both sprites must have set hitboxs!!__)                                                                                  |
| collideRect(Rect object)              | checks if the rect is colliding with the sprite DUH (__the sprite must have a set hitbox!!__)                                                                           |
| setSource(X, Y, WIDTH, HEIGHT)        | it will cut the sprite to show only the specified coordinations (usefull for sprite sheet animations!!)                                                                 |
| setScale(SCALE)                       | changes the sprite's scale                                                                                                                                              |
| scaleBy(SCALE)                        | scales the sprite by the value passed                                                                                                                                   |
| setRotation(ROTATION)                 | changes the sprite's rotation                                                                                                                                           |
| rotateBy(ROTATION)                    | rotates the sprite by the value passed                                                                                                                                  |
| setRotationPoint(X, Y)                | sets the sprite's rotation point                                                                                                                                        |
| setRotationPointToCenter()            | sets the sprite's rotation point to the center of the sprite                                                                                                            |
| getRotation()                         | return the sprite rotation                                                                                                                                              |
| setPos(X, Y)                          | sets the sprite's position                                                                                                                                              |
| moveBy(X, Y)                          | moves the sprite by the value passed                                                                                                                                    |




z