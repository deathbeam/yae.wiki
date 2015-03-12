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
platform = NON.platform
```

This can return (according to device on what are you running your game)

  * `ios`
  * `android`
  * `desktop`
  * `applet`
  * `web`

Yes, as you can notice, NON module is able to also check for GWT(web) and Applet platform even when NÖN currently do not supports them.

### OS Version ###

To get current operating system version, you can use this:

```ruby
os_version = NON.version
```

This works only on Android and iOS, on desktop it will return 0.

### Informations about graphics ###

You can also poll `NON` module for getting actual window size:

```ruby
window_width = NON.width
window_height = NON.height
```

And you can also get current delta (time elapsed since last frame, optimally this should return 16ms) and FPS (number of frames per second, optimally this should return 60):

```ruby
frames_per_second = NON.fps
delta_time = NON.delta
```
  
## Logging ##

`NON` also provides simple logging facilities that give granular control.

A message can be a normal info message, an error message with an optional exception or a debug message:

```ruby
NON.log 'my_tag', 'my informative message'
NON.error 'my_tag', 'my error message'
NON.debug 'my_tag', 'my debug message'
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

To get contents of clipboard, you can simply poll NON module like this:

```ruby
clipboard_content = NON.clipboard
```

This works on all platforms.

## Exit from application ##

To force quit application (for example if you made "QUIT" button or when handling some sort of exception) you can use NON module like this:

```ruby
if button_pressed
  NON.quit
end
```