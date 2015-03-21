## Table of Contents ##

  * [Usefull informations about device](#usefull-informations-about-device)
    * [Platform](#platform)
    * [OS Version](#os-version)
    * [Informations about graphics](#informations-about-graphics)
    * [Stepping the simulation](#stepping-the-simulation)
  * [Logging](#logging)
  * [Clipboard](#clipboard)
  * [Exit from application](#quit-application)

## Usefull informations about device ##

`NON` provides many usefull methods for getting informations about current device.

### Platform ###

To get current platform:

```ruby
# ruby
platform = NON.platform
```

```lua
-- lua
platform = NON.platform()
```

This can return (according to device on what are you running your game)

  * `ios`
  * `android`
  * `desktop`
  * `unknown`

### OS Version ###

To get current operating system version, you can use this:

```ruby
# ruby
version = NON.version
```

```lua
-- lua
version = NON.version()
```

This works only on Android and iOS, on desktop it will return 0.

### Informations about graphics ###

You can also poll `NON` module for getting actual window size:

```ruby
# ruby
width = NON.width
height = NON.height
```

```lua
-- lua
width = NON.width()
height = NON.height()
```

And you can also get current delta (time elapsed since last frame, optimally this should return 16ms) and FPS (number of frames per second, optimally this should return 60):

```ruby
# ruby
fps = NON.fps
delta = NON.delta
```

```lua
-- lua
fps = NON.fps()
delta = NON.delta()
```
  
## Logging ##

`NON` also provides simple logging facilities that give granular control.

A message can be a normal info message, an error message with an optional exception or a debug message:

```ruby
# ruby
NON.log "my_tag", "my informative message"
NON.error "my_tag", "my error message"
NON.debug "my_tag", "my debug message"
```

```lua
-- lua
NON.log("my_tag", "my informative message")
NON.error("my_tag", "my error message")
NON.debug("my_tag", "my debug message")
```

Depending on the platform, the messages are logged to the console (desktop) or LogCat (Android).

Logging can be limited to a specific logging level set in `config.yml`:

```yaml
  logging: "level"
```

where `level` can be one of the following values:

  * `none`: mutes all logging.
  * `debug`: logs all messages.
  * `error`: logs only error messages.
  * `info`: logs error and normal messages.

## Clipboard ##

To change contents of clipboard, you can simply poll NON module like this:

```ruby
# ruby
content = NON.get_clipboard
NON.set_clipboard "my clipboard content"
```

```lua
-- lua
content = NON.getClipboard()
NON.setClipboard("my clipboard content")
```

## Exit from application ##

To force quit application (for example if you made "QUIT" button or when handling some sort of exception) you can use NON module like this:

```ruby
# ruby
if something
  NON.quit
end
```

```lua
-- lua
if something then
  NON.quit()
end
```