## Prerequisites ##

First, you will need to have

  * [Java Development Kit 7+ (JDK)](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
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
git clone https://github.com/nondev/non.git
```

now navigate into the directory where you cloned non. Now all we need to do is call

```shell
luarocks make
```

## What is actually happening ##

Above commands will

* precompile engine source code to Java bytecode
* install `non-dev-1` rock
* add `non` executable to your `PATH`, so you will be able to run it from console