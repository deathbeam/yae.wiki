## GUI module ##
To load GUI module, we need to add this to top of main script:

```javascript
var gui = require('non.gui');
```

### The renderer ###

Before working with GUI, we need to set-up GUI renderer like this:

```javascript
gui.renderer = {
    graphics: graphics,
    
    focus: function(id, x, y, width, height) {
        var color = graphics.getTint();
        graphics.tint('yellow');
        graphics.fill({shape: math.rectangle(x - 1, y - 1, width + 2, height + 2)});
        graphics.tint(color);
    },
    
    label: function(id, text, x, y) {
        var color = graphics.getTint();
        graphics.tint('white');
        graphics.print({text: text, position: [x, y]});
        graphics.tint(color);
    },
        
    button: function(id, state, text, x, y, width, height) {
        var color = graphics.getTint();
        
        if (state == 'hot') {
            graphics.tint('red');
        } else if (state == 'active') {
            graphics.tint('blue');
        } else {
            graphics.tint('darkgray');
        }
        
        var bounds = graphics.measureText(text, width);
        graphics.fill({mode: 'fill', shape: math.rectangle(x, y, width, height)});
        graphics.tint('magenta');
        graphics.print({
            text:text, wrap: width, align: 'center',
            position:[x + ((width - bounds.width) /2) - 8, y + ((height - bounds.height) /2)]
        });
        graphics.tint(color);
    },
    
    text: function(id, text, x, y, width, height) {
        color = graphics.getTint();
        graphics.tint('darkgray');
        graphics.fill({mode: 'fill', shape: math.rectangle(x, y, width, height)});
        graphics.tint('lightgray');
        graphics.print({text: text, position: [x + 5, y + 5], wrap: width - 20});
        graphics.tint(color);
    }
};
```

As you can see, for GUI we also need graphics plugin. Non GUI is immediate one.

#### What is Immediate GUI? ####
In typical GUI applications you create a bunch of widgets, they get displayed somehow, you query the widgets for information, you send messages and data to said widgets, and finally clean things up after you're done. Some parts of the above is usually done using some kind of visual editor, but the result is usually tons and tons of code all over the place.

This is ok for most applications, but not so convenient for games or other frame-by-frame realtime applications. 

[ [ source ] ](http://sol.gfxile.net/imgui/)