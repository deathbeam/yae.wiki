**IMPORTANT** To use audio in your game, you must include `audio` plugin into `non.cfg`.

## Sound effects ##

Sound effects are small audio samples, usually no longer than a few seconds, that are played back on specific game events such as a character jumping or shooting a gun.

Sound effects can be stored in various formats. Non supports MP3, OGG and WAV files.
iOS currently does not support OGG files.

***note:*** On Android, a Sound instance can not be over 1mb in size. If you have a bigger file, use Music

Sound effects are represented by the Sound interface. Loading a sound effect works as follows:

```javascript
// JavaScript
var sound = audio.sound("data/mysound.mp3");
```

```lua
-- Lua
local sound = audio:sound("data/mysound.mp3")
```

This loads an audio file called `"mysound.mp3"` from the internal directory `data`.

Once we have the sound loaded we can play it back:

```javascript
// JavaScript
sound.play(1.0)
```

```lua
-- Lua
sound:play(1.0)
```

This will playback the sound effect once, at full volume. The play method on a single `Sound` instance can be called many times in a row, e.g. for a sequence of shots in a game, and will be overlaid accordingly.

More fine-grained control is available. Every call to `play` returns an id which identifies that sound instance. Using this handle we can modify that specific playback instance:

```javascript
// JavaScript
var id = sound.play(1.0);   // play new sound and keep handle for further manipulation
sound.stop(id);             // stops the sound instance immediately
sound.setPitch(id, 2);      // increases the pitch to 2x the original pitch

id = sound.play(1.0);       // plays the sound a second time, this is treated as a different instance
sound.setPan(id, -1, 1);    // sets the pan of the sound to the left side at full volume
sound.setLooping(id, true); // keeps the sound looping
sound.stop(id);             // stops the looping sound 
```

```lua
-- Lua
local id = sound:play(1.0)  -- play new sound and keep handle for further manipulation
sound:stop(id)              -- stops the sound instance immediately
sound:setPitch(id, 2)       -- increases the pitch to 2x the original pitch

id = sound:play(1.0)        -- plays the sound a second time, this is treated as a different instance
sound:setPan(id, -1, 1)     -- sets the pan of the sound to the left side at full volume
sound:setLooping(id, true)  -- keeps the sound looping
sound:stop(id)              -- stops the looping sound 
```

Once you no longer need a Sound, make sure you dispose of it:

```javascript
// JavaScript
sound.dispose();
```

```lua
-- Lua
sound:dispose()
```

Accessing the sound after you disposed of it will result in undefined errors.

## Streaming music ##

For any sound that's longer than a few seconds it is preferable to stream it from disk instead of fully loading it into RAM. Non provides a Music interface that lets you do that.

To load a Music instance we can do the following:

```javascript
// JavaScript
var music = audio.music("data/mymusic.mp3");
```

```lua
-- Lua
local music = audio:music("data/mymusic.mp3")
```

This loads an MP3 file called `"mymusic.mp3"` from the internal directory `data`.

Playing back the music instance works as follows:

```javascript
// JavaScript
music.play();
```

```lua
-- Lua
music:play()
```

Of course you can set various playback attributes of the `Music` instance:

```javascript
// JavaScript
music.setVolume(0.5);               // sets the volume to half the maximum volume
music.setLooping(true);             // will repeat playback until music.stop() is called
music.stop();                       // stops the playback
music.pause();                      // pauses the playback
music.play();                       // resumes the playback
var isPlaying = music.isPlaying();  // obvious :)
var isLooping = music.isLooping();  // obvious as well :)
var position = music.getPosition(); // returns the playback position in seconds
```

```lua
-- Lua
music:setVolume(0.5)                 -- sets the volume to half the maximum volume
music:setLooping(true)               -- will repeat playback until music.stop() is called
music:stop()                         -- stops the playback
music:pause()                        -- pauses the playback
music:play()                         -- resumes the playback
local isPlaying = music:isPlaying()  -- obvious :)
local isLooping = music:isLooping()  -- obvious as well :)
local position = music:getPosition() -- returns the playback position in seconds
```


`Music` instances are heavy, you should usually not have more than one or two at most loaded.

A `Music` instance needs to be disposed if it is no longer needed, to free up resources.

```javascript
// JavaScript
music.dispose();
```

```lua
-- Lua
music:dispose()
``