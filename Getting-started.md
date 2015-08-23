## Prerequisites ##

To install Yae, you will need [LuaRocks](https://github.com/keplerproject/luarocks/wiki/Download).

If you are on **Windows**, you can install it using [this installer](https://github.com/rjpcomputing/luaforwindows/releases/latest) or via [Chocolatey](https://chocolatey.org):
```shell
choco install lua
```

If you are on **Ubuntu**, run this command:
```shell
apt-get install luarocks
```

If you are on **Arch Linux**, run this:
```shell
pacman -S luarocks
```

And if you are on **Mac OS X**, you can install LuaRocks with this command:
```shell
brew install lua
```

Now, you will need to install [Java Development Kit 7+ (JDK)](http://www.oracle.com/technetwork/java/javase/downloads/index.html).

To **additionally target iOS** you will also need:

  * A Mac, iOS Development does not work on Windows/Linux thanks to Apple.
  * The latest XCode, which you can get from the Mac OS X App Store for free

## Installation ##

After you have done above steps, you can proceed to installation. It is really simple, just run this command from console to install latest stable version:

```
luarocks install yae
```

To install latest development version, use this command:

```
luarocks install --server=http://luarocks.org/dev yae
```

If you are on Windows and installation is failing because of some weird error with MoonScript, then download [MoonScript windows binares](http://moonscript.org/#windows_binaries), place them to your `PATH` and then run

```
luarocks build --server=http://luarocks.org/dev yae
```


## Project setup ##

Choose directory, where your future project should reside and open it in console. Here, run this command:

```
yae new "My Project"
```

To initialize your project in current directory. Replace `My Project` with anything you like to use as name for your game or application.

## Project layout ##

After successfully making above steps, your directory structure should now look similar to this:

  - path/
    - *.yae/*
    - assets/
      - main.moon
    - project.yml

All your application's resources should be stored in the `assets` folder.

**Note:** `.yae` is only temporary folder, don't worry about it or its contents (it contains cached data from previous builds to decrease build times, so when not needed, try to avoid removing it).

## Configuration ##

All configuration settings (and a lot more!) are stored in `project.yml`. So now, open it with your favorite text editor (I personally prefer Sublime Text). Your `project.yml` should look like this:

```yaml
name: My Project
package: com.username.myproject
version: 1.0
```

And now, let's explain them:

  * **name**: This is your project's name, used for creating executables, displayed in desktop window title and in iOS and Android launcher and during installation.
  * **package**: Project package used as unique identifier for your application.
  * **version**: Project version, used mainly internally.

**Note:** This is only very basic configuration file. `project.yml` have also more advanced configuration features, but that is story for another tutorial.

And this should be everything for start. To test your project, simply run this command:

```
yae run
```

in root of your project directory. You can read more about running and packaging in [this tutorial](https://github.com/yaedev/yae/wiki/Running-and-packaging-your-project).
