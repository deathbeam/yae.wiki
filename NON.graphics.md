## Image ##

The `image` method decodes an image file and loads it into GPU memory. The image's dimensions must be a power of two (16x16, 64x256, etc).

```lua
-- lua
image = non.graphics.image("image.png")
...
non.graphics.draw(image, {x=10, y=10})
```

```moonscript
-- moonscript
image = non.graphics.image "image.png"
...
non.graphics.draw image, x: 10, y: 10
```

Here an image is created and passed to a `graphics` to be drawn. The image will be drawn in a rectangle positioned at 10,10 with a width and height equal to the size of the image. `draw(object)` has many methods for drawing an image:

| *Method signature* | *Description* |
| :------------------ | :-------------: |
| `image` | Image to be drawn |
| `width` | Scales to image to specified width |
| `height` | Scales to image to specified height |
| `x` | The x position of image |
| `y` | The y position of image |
| `rotation` | Rotation (in degrees) of image |
| `scale` | The scale of image |
| `origin[x, y]` | Around what point will be image rotated and scaled |
| `source[x, y, width, height]` | Portion of the image |


## Text ##

Drawing text is super simple and looks like this:

```lua
-- lua
non.graphics.print("Hi!", {x=10, y=10})
```

```moonscript
-- moonscript
non.graphics.print "Hi!", x: 10, y: 10
```

Here a text is loaded and passed to a `graphics` to be printed. The text will be drawn in a rectangle positioned at 10,10. `print(object)` has many methods for printing a text:

| *Method signature* | *Description* |
| :------------------ | :-------------: |
| `text` | Text to be printed |
| `align` | How text will be aligned after wrapping it to multiple lines (can be "left", "center" or "right" |
| `wrap` | After how pixels will be text automatically wrapped to next line |
| `x` | The x position of text |
| `y` | The y position of text |
| `scale` | The scale of text |

## Tinting ##

When a texture or text is drawn, it can be tinted a color (in this example we will use red color):

```lua
-- lua
non.graphics.setColor(255, 0, 0, 255)
non.graphics.print("Hi!", {x=10, y=10})
non.graphics.draw(image, {x=10, y=20})
```

```moonscript
-- moonscript
non.graphics.setColor 255, 0, 0, 255
non.graphics.print "Hi!", x: 10, y: 10
non.graphics.draw image, x: 10, y: 20
```

This shows how to draw an image or a text with a tint color. The color values here are described using RGBA values between 1 and 0. Alpha is ignored if blending is disabled.