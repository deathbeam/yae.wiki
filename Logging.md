The `non` plugin provides simple logging facilities that give granular control.

A message can be a normal info message, an error message with an optional exception or a debug message:

```javascript
// JavaScript
non.log("MyTag", "my informative message");
non.error("MyTag", "my error message");
non.debug("MyTag", "my debug message");
```

```lua
-- Lua
non:log("MyTag", "my informative message")
non:error("MyTag", "my error message")
non:debug("MyTag", "my debug message")
```

Depending on the platform, the messages are logged to the console (desktop) or LogCat (Android).

Logging can be limited to a specific logging level set in `non.cfg`:

```json
{
    "name": "Hello World",
    "package": "non.examples.helloworld",
    "version": "1.0.0",
    "language": "javascript",
    
    "logging": "level"
}
```

where `level` can be one of the following values:

  * `none`: mutes all logging.
  * `debug`: logs all messages.
  * `error`: logs only error messages.
  * `info`: logs error and normal messages.