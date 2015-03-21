A non project has a well defined life-cycle, governing the states of an application, like creating, pausing and resuming, rendering and disposing the application.

## Events and overloading ##
An application developer hooks into these life-cycle events by overloading specific NÖN function in main script:

| *Ruby* | *Lua* |
| :----- | :---- |
|```ruby
def ready

end

def update(dt)

end

def draw

end

def resize(w, h)

end

def pause

end

def resume

end

def quit

end
```|
|```lua
function ready()

end

function update(dt)

end

function draw()

end

function resize(w, h)

end

function pause()

end

function resume()

end

function quit()

end
```|

Once overloaded, the methods will be called as follows:

| Method signature | Description |
| ---------------- | ----------- |
| `ready` | Method called once when the application is created after evaluating top-level code.|
| `resize(w, h)` | This method is called every time the game screen is re-sized and the game is not in the paused state. It is also called once just after the `ready()` method.<br/> The parameters are the new width and height the screen has been resized to in pixels.|
| `update(dt)` | Method called by the game loop from the application every time update should be performed. Game logic updates are usually performed in this method.|
| `draw` | Method called by the game loop from the application every time after `update`. Rendering is usually performed in this method.|
| `pause` | On Android this method is called when the Home button is pressed or an incoming call is received. On desktop this is called just before `quit` when exiting the application.<br/> A good place to save the game state.|
| `resume` | This method is only called on Android, when the application resumes from a paused state.|
| `quit` | Called when the application is destroyed. It is preceded by a call to `pause()`.|