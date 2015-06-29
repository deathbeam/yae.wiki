## Prerequisites ##

To install NÖN, you will need

  * [LuaRocks](https://github.com/keplerproject/luarocks/wiki/Download)

To target **Windows, Linux, Mac OS X and Android** you will need:

  * [Java Development Kit 7+ (JDK) (6 will not work!)](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

To **additionally target iOS** you will also need:

  * A Mac, iOS Development does not work on Windows/Linux thanks to Apple.
  * The latest XCode, which you can get from the Mac OS X App Store for free

## Installation ##

After you have done above steps, you can proceed to installation. It is really simple, just run this command from console to install latest stable version:

```
luarocks install non
```

To install latest development version, use this command:

```
luarocks install --server=http://luarocks.org/dev non
```

## Project setup ##

Choose directory, where your future project should reside and open it in console. Here, run this command:

```
non init
```

To initialize your project in current directory. You can use `non init lua` or `non init moon` to specify for which language will be project generated. Default is MoonScript.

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