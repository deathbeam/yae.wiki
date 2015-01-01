A non project has a well defined life-cycle, governing the states of an application, like creating, pausing and resuming, rendering and disposing the application.

## Events and overloading ##
An application developer hooks into these life-cycle events by overloading specific Non function in main script:

```javascript
// JavaScript

non.load = function(assets) {
}

non.ready = function() {
}

non.update = function(deltaTime) {
}

non.draw = function() {
}

non.resize = function(width, height) {
}

non.pause = function() {
}

non.resume = function() {
}

non.close = function() {
}

non.keydown = function(key) {
}

non.keyup = function(key) {
}

non.keytyped = function(key) {
}

non.touchdown = function(x, y, button) {
}

non.touchup = function(x, y, button) {
}

non.touchdragged = function(x, y) {
}

non.mousemoved = function(x, y) {
}

non.scrolled = function(amount) {
}
```

```lua
-- Lua

non.load = function(assets)
end

non.ready = function()
end

non.update = function(deltaTime)
end

non.draw = function()
end

non.resize = function(width, height)
end

non.pause = function()
end

non.resume = function()
end

non.close = function()
end

non.keydown = function(key)
end

non.keyup = function(key)
end

non.keytyped = function(key)
end

non.touchdown = function(x, y, button)
end

non.touchup = function(x, y, button)
end

non.touchdragged = function(x, y)
end

non.mousemoved = function(x, y)
end

non.scrolled = function(amount)
end
```

Once overloaded, the methods will be called as follows:

| Method signature | Description |
| ---------------- | ----------- |
| `load(assets)` | Method called once when the application is created.|
| `ready()` | Method called once when the application is created after `load`.|
| `resize(width, height)` | This method is called every time the game screen is re-sized and the game is not in the paused state. It is also called once just after the `ready()` method.<br/> The parameters are the new width and height the screen has been resized to in pixels.|
| `update(deltaTime)` | Method called by the game loop from the application every time update should be performed. Game logic updates are usually performed in this method.|
| `draw()` | Method called by the game loop from the application every time rendering should be performed. Called right after `update(deltaTime)` .|
| `pause()` | On Android this method is called when the Home button is pressed or an incoming call is received. On desktop this is called just before `dispose()` when exiting the application.<br/> A good place to save the game state.|
| `resume()` | This method is only called on Android, when the application resumes from a paused state.|
| `close()` | Called when the application is destroyed. It is preceded by a call to `pause()`.|