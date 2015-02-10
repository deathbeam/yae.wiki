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

### Buttons ###

We will first create simple button what will alter some boolean:

```javascript
var showArea = true;

non.draw = function() {
    graphics.clear('black');
    
    if (gui.button({ text: 'Press to show or hide text area', position: [100,100], size: [120, 45] })) {
        showArea = !showArea;
    }
};
```

Easy right?

Now we will create some an text area.

### Text areas ###

To create simple text area, we will add this snippet under button if statement what we added in previous step:

```javascript
var showArea = true;
var textOutput = 'Enter text here...';

non.draw = function() {
    graphics.clear('black');
    
    if (gui.button({ text: 'Press to show or hide text area', position: [100,100], size: [120, 45] })) {
        showArea = !showArea;
    }

    if (showArea) {
        textOutput = gui.text(textOutput, {
            position: [100,150], 
            size: [non.getWidth() - 200, non.getHeight() - 250],
            onTouch: function() { keyboard.show(); }
        });
    }
};
```

As you noticed, we also added global textOutput, what will store data passed from our text area. Also, we added onTouch listener to it, what will show on screen keyboard if we are on Android or iOS devices.