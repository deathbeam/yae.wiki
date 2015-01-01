## Drawing images ##

An image that has been decoded from its original format (e.g., PNG) and uploaded to the GPU is called a texture. To draw a texture, geometry is described and the texture is applied by specifying where each vertex in the geometry corresponds on the texture. For example, the geometry could be a rectangle and the texture could be applied so that each corner of the rectangle corresponds to a corner of the texture. A rectangle that is a subset of a texture is called a texture region.

To do the actual drawing, first the texture is bound (i.e., made the current texture), then the geometry is given to OpenGL to draw. The size and position on the screen that the texture is drawn is determined by both the geometry and how the [OpenGL viewport](http://www.badlogicgames.com/wordpress/?p=1550) is configured. Many 2D games configure the viewport to match the screen resolution. This means that the geometry is specified in pixels, which makes it easy to draw textures in the appropriate size and position on the screen.

It is very common to draw a texture mapped to rectangular geometry. It is also very common to draw the same texture or various regions of that texture many times. It would be inefficient to send each rectangle one at a time to the GPU to be drawn. Instead, many rectangles for the same texture can be described and sent to the GPU all at once. This is what the `graphics` plugin does.

`graphics` is given a texture and coordinates for each rectangle to be drawn. It collects the geometry without submitting it to the GPU. If it is given a texture different than the last texture, then it binds the last texture, submits the collected geometry to be drawn, and begins collecting geometry for the new texture.

Changing textures every few rectangles that are drawn prevents `graphics` from batching much geometry. Also, binding a texture is a somewhat expensive operation. For these reasons, it is common to store many smaller images in a larger image and then draw regions of the larger image to both maximize geometry batching and avoid texture changes.

## Usage ##

Using `graphics` for drawing in an application looks like this:

```javascript
//J avaScript
non.draw = function() {
    graphics.begin();
    // Drawing goes here!
    graphics.end();
}
```

```lua
-- Lua
non.draw = function()
    graphics:begin()
    -- Drawing goes here!
    graphics:end()
end
```

All `graphics` drawing calls must be made between the `begin` and `end` methods.

## Texture ##

The `Texture` class decodes an image file and loads it into GPU memory. The image's dimensions must be a power of two (16x16, 64x256, etc).

```javascript
// JavaScript
texture = graphics.newTexture("image.png", true);
...
graphics.begin();
graphics.draw(texture, 10, 10);
graphics.end();
```

```lua
-- Lua
texture = graphics:newTexture("image.png", true)
...
graphics:begin()
graphics:draw(texture, 10, 10)
graphics:end()
```

Here a texture is created and passed to a `graphics` to be drawn. The texture will be drawn in a rectangle positioned at 10,10 with a width and height equal to the size of the texture. `graphics` has many methods for drawing a texture:

| *Method signature* | *Description* |
| :------------------ | :-------------: |
| `draw(texture, x, y)` | Draws the texture using the texture's width and height |
| `draw(texture, x, y, srcX, srcY, srcWidth, srcHeight)` | Draws a portion of the texture. |
| `draw(texture, x, y, width, height, srcX, srcY, srcWidth, srcHeight)` | Draws a portion of a texture, stretched to the `width` and `height`, and optionally flipped. |
| `draw(texture, x, y, originX, originY, width, height, scaleX, scaleY, rotation,`<br/>`srcX, srcY, srcWidth, srcHeight)` | This monster method draws a portion of a texture, stretched to the `width` and `height`, scaled and rotated around an origin, and optionally flipped. |

## Sprite ##

The Sprite class describes both a texture region, the geometry where it will be drawn, and the color it will be drawn.

```javascript
// JavaScript
var texture = graphics.newTexture("image.png");
sprite = graphics.newSprite(texture, 20, 20, 50, 50);
sprite.setPosition(10, 10);
sprite.setRotation(45);
...
graphics.begin();
graphics.draw(sprite);
graphics.end();
```

```lua
-- Lua
local texture = graphics:newTexture("image.png")
sprite = graphics:newSprite(texture, 20, 20, 50, 50)
sprite:setPosition(10, 10)
sprite:setRotation(45)
...
graphics:begin()
graphics:draw(sprite)
graphics:end()
```

Here the `20, 20, 50, 50` describes the portion of the texture, which is rotated 45 degrees and then drawn at 10,10. The same can be achieved by passing the `Texture` and other parameters to `graphics`, but `Sprite` makes it convenient to have a single object that describes everything. Also, because `Sprite` stores the geometry and only recomputes it when necessary, it is slightly more efficient if the scale, rotation, or other properties are unchanged between frames.

Note that `Sprite` mixes model information (position, rotation, etc) with view information (the texture being drawn). This makes `Sprite` inappropriate when applying a design pattern that wishes to strictly separate the model from the view. In that case, using `Texture` may make more sense.

## Tinting ##

When a texture is drawn, it can be tinted a color:

```javascript
// JavaScript
texture = graphics.newTexture("image.png", true);
sprite = graphics.newSprite(texture, 20, 20, 50, 50);
sprite.setPosition(100, 10);
sprite.setColor(0, 0, 1, 1);
...
graphics.begin();
graphics.setColor(1, 0, 0, 1);
graphics.draw(texture, 10, 10);
graphics.draw(sprite);
graphics.end();
```

```lua
-- Lua
texture = graphics:newTexture("image.png", true)
sprite = graphics:newSprite(texture, 20, 20, 50, 50)
sprite:setPosition(100, 10)
sprite:setColor(0, 0, 1, 1)
...
graphics:begin()
graphics:setColor(1, 0, 0, 1)
graphics:draw(texture, 10, 10)
graphics:draw(sprite)
graphics:end()
```

This shows how to draw a texture and sprite with a tint color. The color values here are described using RGBA values between 1 and 0. Alpha is ignored if blending is disabled.