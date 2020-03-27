# axoltol.Window

## Description

The window is like a canvas where you paint all your images. You need a window to create a renderer, which is like the brush that paints images and shapes onto the window.

## Source

The C++ SDL wrapper of the window is found in the [window.h](https://github.com/MisterMjir/Axoltol/blob/master/axoltol/sdl/window.h) and [window.cpp](https://github.com/MisterMjir/Axoltol/blob/master/axoltol/sdl/window.cpp) files. The python wrapper for the C++ window is found in the [py_window.h](https://github.com/MisterMjir/Axoltol/blob/master/axoltol/py_sdl/py_window.h) and [py_window.cpp](https://github.com/MisterMjir/Axoltol/blob/master/axoltol/py_sdl/py_window.cpp) files.

## Data Members

There are no data members in the axoltol.Window object.

## Member Functions

### __init__
Initializes the axoltol.Window object

#### Parameters
- str **title** *optional* | The title of the window                    | Defaults to ```Axoltol Window```
- int **x**     *optional* | The x position of the window upon creation | Defaults to ```0```
- int **y**     *optional* | The y position of the window upon creation | Defaults to ```0```
- int **w**     *optional* | The width of the window upon creation      | Defaults to ```480```
- int **h**     *optional* | The height of the window upon creation     | Defaults to ```320```