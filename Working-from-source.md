## Prerequisites ##

First, you will need to have

  * [Java Development Kit 7+ (JDK)](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
  * [LuaRocks](https://github.com/keplerproject/luarocks/wiki/Download)

Then, if you sucesfully set your JAVA_HOME and added your Java installation to PATH variable, we can start compiling.

## Using LuaRocks server ##

```shell
luarocks install --server=http://luarocks.org/dev yae
```

Above will install latest development version from this repository, so it is basically simplified version of what can be seen below.

## Manually compiling and installing ##

At first, simply navigate to root of Yae source code, what you can download using this command:

```shell
git clone https://github.com/yaedev/yae.git
```

now navigate into the directory where you cloned yae. Now all we need to do is call

```shell
luarocks make
```

## What is actually happening ##

Above commands will

* precompile engine source code to Java bytecode
* install `yae-dev-1` rock
* add `yae` executable to your `PATH`, so you will be able to run it from console
