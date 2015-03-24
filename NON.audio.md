Sound effects are small audio samples, usually no longer than a few seconds, that are played back on specific game events such as a character jumping or shooting a gun.

Sound effects can be stored in various formats. Non supports MP3, OGG and WAV files.
iOS currently does not support OGG files.

***note:*** On Android, a Sound instance can not be over 1mb in size.

Sound effects are represented by the Sound interface. Loading a sound effect works as follows:

```lua
-- lua
sound = non.audio.sound("data/mysound.mp3")
```

```moonscript
-- moonscript
sound = non.audio.sound "data/mysound.mp3"
```

This loads an audio file called `mysound.mp3` from the internal directory `data`.

For any sound that's longer than a few seconds it is preferable to stream it from disk instead of fully loading it into RAM. Non provides a Music interface that lets you do that.

To load a Music instance we can do the following:

```lua
-- lua
music = non.audio.music("data/mymusic.mp3")
```

```moonscript
-- moonscript
music = non.audio.music "data/mymusic.mp3"
```

This loads an MP3 file called `mymusic.mp3` from the internal directory `data`. Music instances are heavy, you should usually not have more than one or two at most loaded.

Once we have the sound or the music loaded we can play it back:

```lua
-- lua
non.audio.play(sound)
non.audio.play(music)
```

```moonscript
-- moonscript
non.audio.play sound
non.audio.play music
```

This will playback the audio once, at full volume. The play method on a single instance can be called many times in a row, e.g. for a sequence of shots in a game, and will be overlaid accordingly.

More fine-grained control is available.

```lua
-- lua
non.audio.loop(sound)
non.audio.stop(music)
non.audio.pause(sound)
non.audio.resume(music)
```

```moonscript
-- moonscript
non.audio.loop sound
non.audio.stop music
non.audio.pause sound
non.audio.resume music
```

Once you no longer need a sound or music, make sure you dispose of it:

```lua
-- lua
sound.dispose()
music.dispose()
```

```moonscript
-- moonscript
sound.dispose!
music.dispose!
```

Accessing the sound or the music after you disposed of it will result in undefined errors.