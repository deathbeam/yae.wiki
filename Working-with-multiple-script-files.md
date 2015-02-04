In non 3.5.0 I added support for modules. Modules are great thing, it is something like packages in java or so.
Core of modules system is `require` method.

### Basic example ###

In this example we will create these two files:

*main.coffee*
```coffeescript
caveman = require 'caveman'

non.ready = ->
    caveman.say 'Chupakabra'
    return
```

*caveman.coffee*
```coffeescript
@say = (message) ->
    non.log 'Caveman says', message
    return
```

Your directory structure should now look like this:

- path/
    - .non/
    - project/
      - main.coffee
      - caveman.coffee
      - non.cfg
    - non.jar

To use caveman from subfolder (f.e `modules`), we will alter our *main.coffee* script to this:

*main.coffee*
```coffeescript
caveman = require 'modules.caveman'

non.ready = ->
    caveman.say 'Chupakabra'
    return
```

And we will move *caveman.coffee* to modules subfolder. Now our directory structure should look like this:

- path/
    - .non/
    - project/
      - modules/
        - caveman.coffee
      - main.coffee
      - non.cfg
    - non.jar