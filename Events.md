# Events:

| Event Name                         | Function To Check For It |
|:----------------------------------:|:------------------------:|
| quiting the game                   | quit()                   |
| check for key press                | keyPressed(KEY)          |
| check for key realese              | keyUp(KEY)               |
| check if the mouse have been moved | mouseMoved()             |
| check for mouse click              | mousePressed(BUTTON)     |
| check for mouse realese             | mouseUp(BUTTON)          |

## Events Arguments:

### KeyPressed/Up:

for KEY pass in K_yourkey, Example

```cpp
if (keyPressed(K_SPACE))
{
    //do something
}
if (keyUp(K_SPACE))
{
    //do some thing else
}
```

other key examples: K_w, K_a, K_s, K_d, K_1, K_2, K_3 etc ...

### MousePressed/Up:

fot BUTTON pass a char either 'L' for left mouse button or 'R' for right mouse button

Example:

```cpp
if (mousePressed('L')
{
    //do something
}
if (mouseUp('L'))
{
    //do something else
}
```
### MouseMoved:

returns true when the player moves the mouse

### Quit:

returns true when the player quits the game


