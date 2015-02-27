You can load non module with `require`:

```ruby
require 'non/module'
```

Modules are not loaded into memory before they are called with above function, so if you are for example not going to use physics at all, engine will think that physics module never existed and do not tries to create instances of it or call it.

### All modules ###

Here is list of all available modules in Non:

  * `non/app` | [[Application module]]
  * `non/audio` | [[Playing-audio]]
  * `non/graphics` | [[Drawing-images-and-text]]
  * `non/network` | [[Networking]]
  * `non/shapes` | [[Shapes]]
  * `non/physics` | [[Physics and Box2D]]
  * `non/lights` | [[Lights]]
  * `non/input` | [[Accelerometer]], [[Keyboard]], [[Mouse and Touch]]