Sound effects are small audio samples, usually no longer than a few seconds, that are played back on specific game events such as a character jumping or shooting a gun.

Sound effects can be stored in various formats. Non supports MP3, OGG and WAV files.
iOS currently does not support OGG files.

***note:*** On Android, a Sound instance can not be over 1mb in size.

Sound effects are represented by the Sound interface. Loading a sound effect works as follows:

```ruby
# ruby
sound = NON.audio.sound "data/mysound.mp3"
```

```lua
-- lua
sound = NON.audio.sound("data/mysound.mp3")
```

This loads an audio file called `mysound.mp3` from the internal directory `data`.

For any sound that's longer than a few seconds it is preferable to stream it from disk instead of fully loading it into RAM. Non provides a Music interface that lets you do that.

To load a Music instance we can do the following:

```ruby
# ruby
music = NON.audio.music "data/mymusic.mp3"
```

```lua
-- lua
music = NON.audio.music("data/mymusic.mp3")
```

This loads an MP3 file called `mymusic.mp3` from the internal directory `data`. Music instances are heavy, you should usually not have more than one or two at most loaded.

Once we have the sound or the music loaded we can play it back:

```ruby
# ruby
NON.audio.play sound
NON.audio.play music
```

```lua
-- lua
NON.audio.play(sound)
NON.audio.play(music)
```

This will playback the audio once, at full volume. The play method on a single instance can be called many times in a row, e.g. for a sequence of shots in a game, and will be overlaid accordingly.

More fine-grained control is available.

```ruby
# ruby

NON.audio.loop sound    # play new audio and keeps the audio looping
NON.audio.stop music    # stops the audio immediately
NON.audio.pause sound   # pauses the audio
NON.audio.resume music  # resumes the audio
```

```lua
-- lua

NON.audio.loop(sound)   -- play new audio and keeps the audio looping
NON.audio.stop(music)   -- stops the audio immediately
NON.audio.pause(sound)  -- pauses the audio
NON.audio.resume(music) -- resumes the audio
```

Once you no longer need a sound or music, make sure you dispose of it:

```ruby
# ruby
sound.dispose
music.dispose
```

```lua
-- lua
sound.dispose()
music.dispose()
```

Accessing the sound or the music after you disposed of it will result in undefined errors.