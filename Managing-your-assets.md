## Why would I want to preload assets? ##
If your game is very simple, and loading resources doesn't take a lot of time you don't need to preload them. In all other cases I'd recommend using it due to the following nice behaviours:

  * Assets are reference counted. If two assets A and B both depend on another asset C, C won't be disposed until A, B and C have been disposed. This also means that if you load an asset multiple times, it will actually be shared and only take up memory once!
  * Loading of most resources is done asynchronously in nice looking loading screen:

[[assets/loadingscreen.gif]]

## Event for preloading ##
This part is rather simple:

```ruby
def init(assets)
    # Load assets here!
end
```

## Loading Assets ##
To load assets, the loader needs to know how to load a specific type of asset. This functionality is implemented via different asset loaders.

Loading a specific asset is simple:

```ruby
assets.add('data/myimage.png');
assets.add('data/myfont.fnt');
assets.add('data/mymusic.ogg');
assets.add('data/myparticle.particle');
```

These calls will enqueue those assets for loading. The assets will be loaded in the order we called the load() method for them.

## Getting Assets ##
That's again easy:

```ruby
image = Graphics.image('data/myimage.png');
font = Graphics.font('data/myfont.fnt');
music = Audio.load('data/mymusic.ogg');
particle = Particles.load('data/myparticle.particle')
```