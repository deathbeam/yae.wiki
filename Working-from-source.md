## Prerequisites ##

First, you will need to have

  * [Java Development Kit 6+ (JDK)](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

Then, if you sucesfully set your JAVA_HOME and added your Java installation to PATH variable, we can start compiling.

## Compiling ##

To compile NÖN, we must build `non.jar` executable. To do this, simply navigate to root of NÖN source code, what you can download using this command:

```shell
git clone https://github.com/non2d/non.git
```

then you can call these 2 commands from command-line:

```shell
javac lib/*.java
jar cvfe bin/non.jar Main -C lib .
```

Above commands will create `non.jar` executable in `bin/` directory.

And we are done. Now add contents of `bin/` directory to your PATH variable and you are ready to use NÖN. Simple, right?