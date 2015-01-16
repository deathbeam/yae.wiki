In this tutorial we will learn how to create simple plugin what will log some messages.

So first, we will create file named `foo.java` in plugins directory with this content:

```java
package non.plugins;

import non.Non;

public class foo extends Plugin {
    public void bar() {
        Non.log("foobar", "Hello World from bar() method");
    }
}
```

After successfully making above steps, your directory structure should now look similar to this:
 
  - path/
    - plugins/
      - foo.java
    - project/*
    - non.jar

And now we are able to call it from main script like this:

```javascript
// JavaScript
foo.bar();
```

```lua
-- Lua
foo:bar()
```

Simple, right?