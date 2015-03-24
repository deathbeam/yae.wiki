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

```lua
-- lua
platform = non.platform()
```

```moonscript
-- moonscript
platform = non.platform!
```

This can return (according to device on what are you running your game)

  * `ios`
  * `android`
  * `desktop`
  * `unknown`

### OS Version ###

To get current operating system version, you can use this:

```lua
-- lua
version = non.version()
```

```moonscript
-- moonscript
version = non.version!
```

This works only on Android and iOS, on desktop it will return 0.

### Informations about graphics ###

You can also poll `NON` module for getting actual window size:

```lua
-- lua
width = non.width()
height = non.height()
```

```moonscript
-- moonscript
width = non.width!
height = non.height!
```

And you can also get current delta (time elapsed since last frame, optimally this should return 16ms) and FPS (number of frames per second, optimally this should return 60):

```lua
-- lua
fps = non.fps()
delta = non.delta()
```

```moonscript
-- moonscript
fps = non.fps!
delta = non.delta!
```
  
## Logging ##

`NON` also provides simple logging facilities that give granular control.

A message can be a normal info message, an error message with an optional exception or a debug message:

```lua
-- lua
non.log("my_tag", "my informative message")
non.error("my_tag", "my error message")
non.debug("my_tag", "my debug message")
```

```moonscript
-- moonscript
non.log "my_tag", "my informative message"
non.error "my_tag", "my error message"
non.debug "my_tag", "my debug message"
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

```lua
-- lua
content = non.getClipboard()
non.setClipboard("my clipboard content")
```

```moonscript
-- moonscript
content = non.getClipboard!
non.setClipboard "my clipboard content"
```

## Exit from application ##

To force quit application (for example if you made "QUIT" button or when handling some sort of exception) you can use NON module like this:

```lua
-- lua
if something then
  non.quit()
end
```

```moonscript
-- moonscript
if something
  non.quit!
end
```