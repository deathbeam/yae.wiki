To use logging, we need to load App module:

```ruby
require 'non/app'
```

The `App` module provides simple logging facilities that give granular control.

A message can be a normal info message, an error message with an optional exception or a debug message:

```ruby
App.log 'MyTag', 'my informative message'
App.error 'MyTag', 'my error message'
App.debug 'MyTag', 'my debug message'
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