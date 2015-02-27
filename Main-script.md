A non project has a well defined life-cycle, governing the states of an application, like creating, pausing and resuming, rendering and disposing the application.

## Events and overloading ##
An application developer hooks into these life-cycle events by overloading specific NÖN function in main script:

```ruby
def init(assets)

end

def ready

end

def render(dt)

end

def resize(w, h)

end

def pause

end

def resume

end

def close

end
```

Once overloaded, the methods will be called as follows:

| Method signature | Description |
| ---------------- | ----------- |
| `init(assets)` | Method called once when the application is created.|
| `ready` | Method called once when the application is created after `load`.|
| `resize(w, h)` | This method is called every time the game screen is re-sized and the game is not in the paused state. It is also called once just after the `ready()` method.<br/> The parameters are the new width and height the screen has been resized to in pixels.|
| `render(deltaTime)` | Method called by the game loop from the application every time update should be performed. Game logic updates and rendering are usually performed in this method.|
| `pause` | On Android this method is called when the Home button is pressed or an incoming call is received. On desktop this is called just before `dispose()` when exiting the application.<br/> A good place to save the game state.|
| `resume` | This method is only called on Android, when the application resumes from a paused state.|
| `close` | Called when the application is destroyed. It is preceded by a call to `pause()`.|