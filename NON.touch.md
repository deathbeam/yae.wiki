Touch input does not have the notion of buttons and is complicated by the fact that multiple fingers might be tracked depending on the hardware. First generation Android phones only supported single-touch. Starting with phones like the Motorola Droid, multi-touch became a standard feature on most Android phones.

Note that touch can be implemented quite differently on different devices. This can affect how pointer indexes are specified and released and when touch events are fired. Be sure to test your control scheme on as many devices as possible. There are also many input test apps available in the market which can help determine how a particular device reports touch and aid in designing a control scheme that works best across a range of devices.

## Polling the Touch Screen ##

There are a number of methods concerning polling the touch screen. To check whether one or more fingers are currently on the screen you can do the following:

```lua
-- lua
touched = non.touch.down()
```

```moonscript
-- moonscript
touched = non.touch.down!
```

For multi-touch input you might be interested whether a specific finger (pointer) is currently on the screen:

```lua
-- lua
firstFingerTouching = non.touch.down(0)
secondFingerTouching = non.touch.down(1)
thirdFingerTouching = non.touch.down(2)
```

```moonscript
-- moonscript
firstFingerTouching = non.touch.down 0
secondFingerTouching = non.touch.down 1
thirdFingerTouching = non.touch.down 2
```

Each finger that goes down on the screen gets a so called pointer index. The first finger to go down gets the index 0, the next one gets the index 1 and so on. If a finger is lifted off the screen and touched down again, while other fingers are still on the screen, the finger will get the first free index. An example:

1. first finger goes down -> 0
2. second finger goes down -> 1
3. third finger goes down -> 2
4. second finger goes up -> 1 becomes free
5. first finger goes up -> 0 becomes free, at this point only 2 is used
6. another finger goes down -> 0, as it is the first free index

### Finger position ###

To get current finger position, you can do following

```lua
-- lua
x = non.touch.x(0)
y = non.touch.y(1)
```

```moonscript
-- moonscript
x = non.touch.x 0
y = non.touch.y 1
```