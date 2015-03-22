Mouse and touch input allow the user to point at things on the screen. Both input mechanisms report the location of interaction as 2D coordinates relative to the upper left corner of the screen, with the positive x-axis pointing to the right and the y-axis pointing downward.

Mouse input comes with additional information, namely which button was pressed. Most mice feature a left and a right mouse button as well as a middle mouse button. In addition, there's often a scroll wheel which can be used for zooming or scrolling in many applications.

## Polling the Mouse ##

To check whether one of mouse buttons is clicked you can do the following:

```ruby
# ruby
clicked = NON.mouse.down "Left"
```

```lua
-- lua
clicked = NON.mouse.down("Left")
```

Names of buttons that you can check for:

  * Left
  * Right
  * Middle
  * Back
  * Forward
  
### Mouse position ###

To get current cursor position, you can do following

```ruby
# ruby
x = NON.mouse.x
y = NON.mouse.y
```

```lua
-- lua
x = NON.mouse.x()
y = NON.mouse.y()
```
  
### Showing/hiding cursor ###

To show or hide mouse cursor, you can do following

To hide cursor:

```ruby
# ruby
NON.mouse.hide
```

```lua
-- lua
NON.mouse.hide()
```

and to show it again:

```ruby
# ruby
NON.mouse.show
```

```lua
-- lua
NON.mouse.show()
```