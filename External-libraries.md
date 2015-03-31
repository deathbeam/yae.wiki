This guide will be about adding and handling external Java libraries from http://mvnrepository.com.

You are pure Lua person? Don´t be scared by word "Java" and continue reading, this tutorial will open many possibilities for you.

## Adding dependency ##

To add Java library dependency to your project, we will use our awesome `config.yml`. In this guide we will be adding [Apache Commons IO](http://commons.apache.org/proper/commons-io/) dependency.

```yaml
  libs:
    - "commons-io:commons-io:2.4"
```

As you can see, library names are delimited by `:`. First bit is dependency maintainer, second is dependency name and last one is dependency version.

Now, try to start your project. Message stating that engine is downloading "commons-io:commons-io:2.4" should appear. Your project should succesfully start. You do not see anything new? That´s fine.

## Using dependencies in Lua/MoonScript ##

We will use `non.java` module to load some dependency code. We will try to use Commons IO to get us available storage space on our drive. So, let´s go.

```lua
function non.ready()
  fsu = non.java.bind("org.apache.commons.io.FileSystemUtils")
  freeSpace = fsu:freeSpaceKb()
end
```

```moonscript
non.ready = ->
  fsu = non.java.bind "org.apache.commons.io.FileSystemUtils"
  freeSpace = fsu\freeSpaceKb!
```

Easy right?