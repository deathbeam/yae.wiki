## Prerequisites ##

First, you will need to have

  * [Java Development Kit 6+ (JDK)](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

Then, if you sucesfully set your JAVA_HOME and added your Java installation to PATH variable, we can start compiling.

## Installing latest development version from LuaRocks

```shell
luarocks install --server=http://luarocks.org/dev non
```

## Manually compiling and installing ##

At first, simply navigate to root of NÖN source code, what you can download using this command:

```shell
git clone https://github.com/non2d/non.git
```

now navigate into `tools/` directory. Then you can

* call `install` from command-line
* or double-click "install" script if on Unix
* or double-click "install.bat" script if on Windows

Above commands will

* compile and create `non.jar` in `bin/` directory.
* compile and install `io.nononsense.thirdparty` to your local Maven repository
* compile and install `io.nononsense.core` to your local Maven repository
* install `non-dev-1` rock