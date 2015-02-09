## Graphics module ##
To load graphics module, we need to add this to top of main script:

```javascript
var graphics = require('non.graphics');
```

Using `graphics` for drawing in an application looks like this:

```javascript
non.draw = function() {
    // We need to clear the screen before each call.
    // Here we decided to clear the screen with black color.
    graphics.clear 'black' 
    // Drawing goes here
}
```

## Image ##

The `image` method decodes an image file and loads it into GPU memory. The image's dimensions must be a power of two (16x16, 64x256, etc).

```javascript
var image = graphics.image('image.png');
...
graphics.draw(image, 10, 10);
```

Here an image is created and passed to a `graphics` to be drawn. The image will be drawn in a rectangle positioned at 10,10 with a width and height equal to the size of the image. `graphics` has many methods for drawing an image:

| *Method signature* | *Description* |
| :------------------ | :-------------: |
| `draw(image, x, y)` | Draws the image on specified position. |
| `draw(image, x, y, rotation)` | Draws rotated image. |
| `draw(image, x, y, rotation, scaleX, scaleY)` | Draws rotated and scaled image. |
| `draw(image, x, y, rotation, scaleX, scaleY, originX, originY)` | Draws the image, rotated and scaled around an origin. |
| `drawq(image, quad, x, y)` | Draws portion of the image on specified position. |
| `drawq(image, quad, x, y, rotation)` | Draws rotated portion of the image. |
| `drawq(image, quad, x, y, rotation, scaleX, scaleY)` | Draws rotated and scaled portion of the image. |
| `drawq(image, quad, x, y, rotation, scaleX, scaleY, originX, originY)` | Draws portion of thethe image, rotated and scaled around an origin. |

## Text ##

Drawing text is super simple and looks like this:

```javascript
graphics.print('Hi!', 10, 10);
```

Here a text is loaded and passed to a `graphics` to be printed. The text will be drawn in a rectangle positioned at 10,10. `graphics` has many methods for printing a text:

| *Method signature* | *Description* |
| :------------------ | :-------------: |
| `print(text, x, y)` | Prints the text on specified position with default scale |
| `print(text, x, y, scale)` | Prints the text on specified position with specified scale. |
| `print(text, x, y, scalex, scaley)` | Prints the text on specified position with specified scale on both x and y axis. |
| `printf(text, x, y, limit)` | Prints formated text on specified position wrapped after specified lenght. |
| `printf(text, x, y, limit, align)` | Prints formated text as above but with specified align("left", "right", "center"). |

## Tinting ##

When a texture or text is drawn, it can be tinted a color (in this example we will use red color):

```javascript
var image = graphics.image('image.png');
...
graphics.tint(1, 0, 0, 1);
graphics.print('Hi!', 10, 10);
graphics.draw(image, 10, 20);
```

This shows how to draw an image or a text with a tint color. The color values here are described using RGBA values between 1 and 0. Alpha is ignored if blending is disabled.

## Colors and color formats ##

When creating an instance of color, we can use various methods to do it:

```javascript
// black color
var colorByRGB = graphics.color(0, 0, 0);
var colorByRGBA = graphics.color(0, 0, 0, 1);
var colorByName = graphics.color('black');
var colorByHex = graphics.color('#000000');
```

And now we can tint or clear screen with them:

```javascript
graphics.clear(colorByRGB);
graphics.tint(colorByHex);
```

But we do not need to even create instances of color to tint or clear the screen, we can write there color directly:

```javascript
// again, we will use black color as example
graphics.clear('black');
graphics.tint(0, 0, 0, 1);
```