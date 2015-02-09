In non 3.5.0 I added support for modules. Modules are great thing, it is something like packages in java or so.
Core of modules system is `require` method.

### Basic example ###

In this example we will create these two files:

*main.js*
```javascript
var caveman = require('caveman');

non.ready = function() {
    caveman.say('Chupakabra');
}
```

*caveman.js*
```javascript
this.say = function(message) {
    non.log('Caveman says', message);
}
```

Your directory structure should now look like this:

- path/
    - .non/
    - project/
      - main.js
      - caveman.js
      - config.json
    - non.jar

To use caveman from subfolder (f.e `modules`), we will alter our *main.js* first line to this:

```javascript
var caveman = require('modules.caveman');
```

And we will move *caveman.coffee* to modules subfolder. Now our directory structure should look like this:

- path/
    - .non/
    - project/
      - modules/
        - caveman.js
      - main.js
      - config.json
    - non.jar