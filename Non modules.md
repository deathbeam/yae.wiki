You can load non module with `require()` function:

```javascript
var myModule = require('myModuleName');
```

Modules are not loaded into memory before they are called with above function, so if you are for example not going to use physics at all, engine will think that physics module never existed and do not tries to create instances of it or call it.

### All modules ###

Here is list of all available modules in Non:
  
  * `non.audio` | [[Playing-audio]]
  * `non.graphics` | [[Drawing-images-and-text]]
  * `non.network` | [[Networking]]
  * `non.math` | [[Math and geometry]]
  * `non.physics` | [[Physics and Box2D]]
  * `non.lights` | [[Lights]]
  * `non.accelerometer` | [[Accelerometer]]
  * `non.keyboard` |  [[Keyboard]]
  * `non.mouse`
  * `non.touch` | [[Mouse and Touch]]
  * `non.gui` | [[User interface]]