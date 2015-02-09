## Why would I want to preload assets? ##
If your game is very simple, and loading resources doesn't take a lot of time you don't need to preload them. In all other cases I'd recommend using it due to the following nice behaviours:

  * Assets are reference counted. If two assets A and B both depend on another asset C, C won't be disposed until A, B and C have been disposed. This also means that if you load an asset multiple times, it will actually be shared and only take up memory once!
  * Loading of most resources is done asynchronously in nice looking loading screen:

[[assets/loadingscreen.gif]]

## Event for preloading ##
This part is rather simple:

```javascript
non.load = function(assets) {
    // Load assets here!
};
```

## Loading Assets ##
To load assets, the loader needs to know how to load a specific type of asset. This functionality is implemented via different asset loaders.

Loading a specific asset is simple:

```javascript
assets.load('data/myimage.png', graphics.imageLoader);
assets.load('data/myfont.fnt', graphics.fontLoader);
assets.load('data/mymusic.ogg', audio.musicLoader);
assets.load('data/mysound.ogg', audio.soundLoader);
```

These calls will enqueue those assets for loading. The assets will be loaded in the order we called the load() method for them.

## Getting Assets ##
That's again easy:

```javascript
var image = graphics.image('data/myimage.png');
var font = graphics.font('data/myfont.fnt');
var music = audio.music('data/mymusic.ogg');
var sound = audio.sound('data/mysound.ogg');
```