Using `graphics` for drawing in an application looks like this:

```javascript
//JavaScript
non.draw = function() {
    graphics.begin();
    // Drawing goes here!
    graphics.display();
}
```

```lua
-- Lua
non.draw = function()
    graphics:begin()
    -- Drawing goes here!
    graphics:display()
end
```

All `graphics` drawing calls must be made between the `begin` and `display` methods.

## Texture ##

The `Texture` class decodes an image file and loads it into GPU memory. The image's dimensions must be a power of two (16x16, 64x256, etc).

```javascript
// JavaScript
texture = graphics.newTexture("image.png", true);
...
graphics.begin();
graphics.draw(texture, 10, 10);
graphics.display();
```

```lua
-- Lua
texture = graphics:newTexture("image.png", true)
...
graphics:begin()
graphics:draw(texture, 10, 10)
graphics:display()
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
graphics.display();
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
graphics:display()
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
sprite.setColor(graphics.newColor("yellow"));
...
graphics.begin();
graphics.setColor(graphics.newColor("red"));
graphics.draw(texture, 10, 10);
graphics.draw(sprite);
graphics.display();
```

```lua
-- Lua
texture = graphics:newTexture("image.png", true)
sprite = graphics:newSprite(texture, 20, 20, 50, 50)
sprite:setPosition(100, 10)
sprite:setColor(graphics:newColor("yellow"))
...
graphics:begin()
graphics:setColor(graphics:newColor("red"))
graphics:draw(texture, 10, 10)
graphics:draw(sprite)
graphics:display()
```

This shows how to draw a texture and sprite with a tint color. The color values here are described using RGBA values between 1 and 0. Alpha is ignored if blending is disabled.