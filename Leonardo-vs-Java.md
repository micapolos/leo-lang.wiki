### Variable declaration

##### Java

```
Number luckyNumber = 5;
String helloString = "hello";
luckyNumber = luckyNumber + 2;
```

##### Leonardo

Leonardo uses `text` notation for strings, and `number` for decimal numbers.

```
lucky.number
is 5

hello.text
is "hello"

lucky.number
is
  lucky.number
  plus 2
```

### Method declaration

##### Java

In Java, methods must be defined inside a class.

```
class StringUtils {
  static String exclaim(String text) {
    return text + "!";
  }
}
```

Invocation:

```
StringUtils.exclaim("hello")
```

##### Leonardo

In Leonardo, there are no classes. Functions are defined using pattern matching, where `any` matches anything.

```
any.text.exclaim
gives
  exclaim.text
  plus "!"
```

Invocation:

```
"Hello".exclaim
```

### Functions

##### Java

```
Function<String, String> stringExclaimFunction = (string) -> string + "!";
```

Invocation:

```
stringExclaimFunction.apply("hello");
```

##### Leonardo

```
exclaim.function
is function
  any.text.exclaim
  gives
    exclaim.text
    plus "!"
```

Invocation:

```
exlaim.function
take "hello"
```