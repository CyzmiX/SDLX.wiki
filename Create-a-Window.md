
---
# Creating a window:

To create a window in SDLX you need to make an instance of the class __Window__, like so:

```cpp
int main(int argc, char** argv) 
{

    Window win("WINDOW CAPTION", WINDOWWIDTH, WINDOWHEIGHT, RESIZABLE);    

    return 0;
}
```

### Window Caption:

 Its a string that will be displayed at the top of the window

### Window Width/Height:

Two ints defining the window resolution

### Resizable:

a bool that will make the window resizable

### Results:

This object can now be used to draw sprites, rects, lines, text etc...

If everything went well then you should a window appearing for aroud half a second and then disapering

---

# Main Loop:

Now that we got a window how about we make it stay on screen!

To do that we are going to use a __while loop__ like so:

```cpp
int main(int argc, char** argv) 
{

    Window win("WINDOW CAPTION", WINDOWWIDTH, WINDOWHEIGHT, RESIZABLE);    

    bool run = true;

    while(run)
    {

    }

    win.quit();
    return 0;
}
```

we are also calling the function __quit__ inside the win object, that allow us to properly destroy the window so that we wont get __memory leaks__!

---

# Window Events:

I think you noticed that our window crashed after we try to close it, thats because the win object needs a way to now when to terminate, and to make it terminate when click the __X__ button we are going to use an event, like so:

```cpp
int main(int argc, char** argv) 
{

    Window win("WINDOW CAPTION", WINDOWWIDTH, WINDOWHEIGHT, RESIZABLE);    

    bool run = true;

    Event e;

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

## Event Object:

We made an instence of the class Event and named it **e**, this object is going to help us check all kinds of event like window quiting, mouse presses, keyboard presses and so on

### Checking Events:

With out **e** object we can use the **checkEvents()** function wich will return **true** if an event has been detected, so we can make a while loop inside our game loop which will be trigered indefinitly until no events are detected, which is useful to get all events

### Checking For Window Closing Event:

Now that we can get all events inside our second while loop, we can check if the **X** button has been pressed using the **quit()** funtion, if that returns true we set our run variable to **flase** and we **break** out of the **checkEvents()** loop
