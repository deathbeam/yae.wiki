**IMPORTANT** To use mouse and touch in your game, you must include `input` plugin into `non.cfg`.

Mouse and touch input allow the user to point at things on the screen. Both input mechanisms report the location of interaction as 2D coordinates relative to the upper left corner of the screen, with the positive x-axis pointing to the right and the y-axis pointing downward.

Mouse input comes with additional information, namely which button was pressed. Most mice feature a left and a right mouse button as well as a middle mouse button. In addition, there's often a scroll wheel which can be used for zooming or scrolling in many applications.

Touch input does not have the notion of buttons and is complicated by the fact that multiple fingers might be tracked depending on the hardware. First generation Android phones only supported single-touch. Starting with phones like the Motorola Droid, multi-touch became a standard feature on most Android phones.

Note that touch can be implemented quite differently on different devices. This can affect how pointer indexes are specified and released and when touch events are fired. Be sure to test your control scheme on as many devices as possible. There are also many input test apps available in the market which can help determine how a particular device reports touch and aid in designing a control scheme that works best across a range of devices.

## Polling the Touch Screen ##

There are a number of methods concerning polling the touch screen. To check whether one or more fingers are currently on the screen you can do the following:

```javascript
// JavaScript
var isTouched = input.touch.isDown();
```

```lua
-- Lua
local isTouched = input.touch:isDown()
```

For multi-touch input you might be interested whether a specific finger (pointer) is currently on the screen:

```javascript
// JavaScript
var firstFingerTouching = input.touch.isDown(0);
var secondFingerTouching = input.touch.isDown(1);
var thirdFingerTouching = input.touch.isDown(2);
```

```lua
-- Lua
local firstFingerTouching = input.touch:isDown(0)
local secondFingerTouching = input.touch:isDown(1)
local thirdFingerTouching = input.touch:isDown(2)
```

Each finger that goes down on the screen gets a so called pointer index. The first finger to go down gets the index 0, the next one gets the index 1 and so on. If a finger is lifted off the screen and touched down again, while other fingers are still on the screen, the finger will get the first free index. An example:


1. first finger goes down -> 0
2. second finger goes down -> 1
3. third finger goes down -> 2
4. second finger goes up -> 1 becomes free
5. first finger goes up -> 0 becomes free, at this point only 2 is used
6. another finger goes down -> 0, as it is the first free index

## Polling the Mouse ##

To check whether one of mouse buttons is clicked you can do the following:

```javascript
// JavaScript
var isClicked = input.mouse.isDown();
```

```lua
-- Lua
local isClicked = input.mouse:isDown()
```

And you can do following to check for different mouse buttons:

```javascript
// JavaScript
var leftButtonClicked = input.mouse.isDown("left");
```

```lua
-- Lua
local leftButtonClicked = input.mouse:isDown("left")
```

Names of buttons that you can check for:

  * left
  * right
  * middle
  * back
  * forward
  
### Showing/hiding cursor ###

To show or hide mouse cursor, you can do following

To hide cursor:

```javascript
// JavaScript
input.mouse.hide();
```

```lua
-- Lua
input.mouse:hide()
```

and to show it again:

```javascript
// JavaScript
input.mouse.show();
```

```lua
-- Lua
input.mouse:show()
```