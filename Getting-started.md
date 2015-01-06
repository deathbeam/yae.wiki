## Prerequisites ##

To target **Windows, Linux, Mac OS X and Android** you will need:

* [Java Development Kit 7+ (JDK) (6 will not work!)](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

To **additionally target iOS** you will also need:

  * A Mac, iOS Development does not work on Windows/Linux thanks to Apple.
  * The latest XCode, which you can get from the Mac OS X App Store for free

## Project setup ##

Follow these simple steps to setup your first no nonsense game:

  * Download the non.zip from https://www.github.com/codeindie/non/releases.
  * Extract it somewhere. You should now have directory with these structure (where path is place where you extracted non.zip):
    - path/
      - non
      - non.bat
      - non.jar
      - CHANGES
      - LICENSE
      - README.md
  * Ignore **CHANGES, LICENSE and README.md** files, they are just informational text files.
  * From command line navigate to place where you extracted Non.
  * Run `non gen:hello` command to generate Hello World project.

## Project layout ##

After successfully making above steps, your directory structure should now look like this (plus CHANGES, LICENSE and README.md but as I said before, ignore them):

  - path/
    - .non/*
    - project/
      - main.js
      - main.lua
      - non.cfg
    - non
    - non.bat
    - non.jar

All your application's assets should be stored in the project folder.
__note__ .non/ is only temporary folder, don't worry about it or its contents.

## Configuration ##

All configuration settings (and a lot more!) are stored in non.cfg. So now, open it with your favorite text editor (yes, Windows fans, it's Notepad time). Your non.cfg should look like this:

```json
{
    "name":"Hello World",
    "version":"1.0.0",
    "language":"javascript",
    "plugins":[
        "graphics"
    ]
}
```

And now, let's explain them:

  * **name**: This is your project's name, used for creating executables, displayed in desktop window title and in iOS and Android launcher and during installation.
  * **version**: Project version, used mainly internally but still required.
  * **language**: Scripting language, not language like English, German, Chinese or Slovak. Choose from languages supported (lua, javascript) or from extension languages if you installed any.
  * **plugins**: Array of plugins what you want to use in your project. For simple Hello World, only `graphics` are required.
  
__note__ This is only very basic configuration file. non.cfg have also more advanced configuration features, but that is story for another tutorial.

And this should be everything for start. Now, you should navigate to [[Main script]] tutorial to get some basic understanding of Non main script.