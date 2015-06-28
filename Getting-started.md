## Prerequisites ##

To install NÖN, you will need

  * [LuaRocks](https://www.luarocks.org/)

To target **Windows, Linux, Mac OS X and Android** you will need:

  * [Java Development Kit 7+ (JDK) (6 will not work!)](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

To **additionally target iOS** you will also need:

  * A Mac, iOS Development does not work on Windows/Linux thanks to Apple.
  * The latest XCode, which you can get from the Mac OS X App Store for free

## Project setup ##

Follow these simple steps to setup your first no nonsense game:

  * Make sure you have LuaRocks and JDK installed (don't forget to restart your PC after finishing installation)
  * Install NÖN CLI via `luarocks install non` command
  * From command line navigate to place where you want to have your project stored.
  * Run `non init lua` to generate Hello World project in Lua or `non init moon` to generate Hello World project in MoonScript.

## Project layout ##

After successfully making above steps, your directory structure should now look similar to this:

  - path/
    - .non/
    - assets/
      - main.moon/main.lua
      - lint_config.lua
    - config.yml

All your application's assets should be stored in the project folder.

__note__ .non/ is only temporary folder, don't worry about it or its contents (but deleting it slows down build times, so try to avoid doing it).

## Configuration ##

All configuration settings (and a lot more!) are stored in `config.yml`. So now, open it with your favorite text editor (I personally prefer Notepad++). Your `config.yml` should look like this:

```yaml
---
  name: "Hello World"
  package: "non.examples.helloworld"
  version: "1.0.0"
```

And now, let's explain them:

  * **name**: This is your project's name, used for creating executables, displayed in desktop window title and in iOS and Android launcher and during installation.
  * **package**: Project package used as unique identifier for your application.
  * **version**: Project version, used mainly internally.
  
__note__ This is only very basic configuration file. config.yml have also more advanced configuration features, but that is story for another tutorial.

And this should be everything for start.