## Prerequisites ##

First, you will need to have

  * [Java Development Kit 6+ (JDK)](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
  * [LuaRocks](https://github.com/keplerproject/luarocks/wiki/Download)

Then, if you sucesfully set your JAVA_HOME and added your Java installation to PATH variable, we can start compiling.

## Using LuaRocks server ##

```shell
luarocks install --server=http://luarocks.org/dev non
```

Above will install latest development version from this repository, so it is basically simplified version of what can be seen below.

## Manually compiling and installing ##

At first, simply navigate to root of NÖN source code, what you can download using this command:

```shell
git clone https://github.com/non2d/non.git
```

now navigate into the directory where you cloned non. Now all we need to do is call

```shell
luarocks make non-dev-1.rockspec
```

## What is actually happening ##

Above commands will

* compile and create `non.jar` in `bin/` directory.
* compile and install `io.nononsense.thirdparty` to your local Maven repository
* compile and install `io.nononsense.core` to your local Maven repository
* install `non-dev-1` rock