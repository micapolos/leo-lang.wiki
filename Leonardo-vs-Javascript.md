### Variable declaration

##### Javascript

```
var luckyNumber = 5;
const helloString = "hello";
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

### Function declaration

##### Javascript

Functions can be defined on a prototype:

```
String.prototype.exclaim = function() { 
  return this + "!";
}
```

or as standalone functions:

```
function stringExclaim(string) {
  return string + "!";
}
```

Invocation:

```
"hello".exclaim()
```

or:

```
stringExclaim("hello")
```

##### Functions

Functions are defined using pattern matching, where `any` stands for anything.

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

### Function expressions

##### Javascript

```
const stringExclaimFunction = function(string) {
  return string + "!";
}
```

or using lambda notation:

```
const stringExclaimFunction = string => string + "!";
```

Invocation:

```
stringExclaimFunction("hello");
```

##### Leonardo

Leonardo does not have lambda notation:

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