**IMPORTANT** To use accelerometer in your game, you must include `input` plugin into `non.cfg`.

An accelerometer measures the acceleration of a device on three axes (at least on Android). From this acceleration one can derive the tilt or orientation of the device.

Acceleration is measured in meters per second per second (m/s²). If an axis is pointing straight towards the center of the earth, its acceleration will be roughly -10 m/s². If it is pointing in the opposite direction, the acceleration will be 10 m/s².

## Querying Current/Native Orientation ##
If your game needs to know the current orientation of the device, the following method can be used:

```javascript
// JavaScript
var orientation = input.accelerometer.getRotation();
```

```lua
-- Lua
local orientation = input.accelerometer:getRotation()
```

This will return a value of 0, 90, 180 or 270, giving you the angular difference between the current orientation and the native orientation.

## Acceleration Readings ##

Accelerometer readings can only be accessed via polling in libgdx:

```javascript
// JavaScript
var accelX = input.accelerometer.getX();
var accelY = input.accelerometer.getY();
var accelZ = input.accelerometer.getZ();
```

```lua
-- Lua
local accelX = input.accelerometer:getX()
local accelY = input.accelerometer:getY()
local accelZ = input.accelerometer:getZ()
```

Platforms or devices that don't have accelerometer support will return zero.