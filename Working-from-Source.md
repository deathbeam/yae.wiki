Before trying to build Non from source yourself, you'll have to install [Java Development Kit 6+ (JDK)](http://www.oracle.com/technetwork/java/javase/downloads/index.html) and correctly set **JAVA_HOME** enviroment variable pointining to it.

First, to compile launcher we will use `javac` command like this:
```shell
javac src/launcher/Main.java
```
This will create some `*.class` files in src/launcher/.

Now we need to create non.jar. We will do it with this command:
```shell
jar cvfe non.jar launcher.Main -C src .
```

And now we are done. Simple, isn't it?