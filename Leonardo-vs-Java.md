### Constants

###### Java

```
String text = "Hello, world!"
```

###### Leonardo

```
text
is "Hello, world!"
```

### Functions

###### Java

In Java, methods must be defined inside a class.

```
class StringUtils {
  static String exclaim(String text) {
    return text + "!";
  }
}
```

###### Leonardo

In Leonardo, there are no classes:

```
exclaim text any
gives
  exclaim.text 
  plus "!"
```

or using prefix notation (recommended):

```
any.text.exclaim
gives
  exclaim.text
  plus "!"
```

###### Invocation

### Java

```
StringUtils.exclaim("Hello")
```

### Leonardo

```
"Hello".exclaim
```

