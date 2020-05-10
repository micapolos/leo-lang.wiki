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

or standalone:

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

##### Leonardo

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

Function expression and its invocation:

```
function(string) {
  return string + "!";
}("hello")
```

or using lambda notation:

```
(string => string + "!")("hello");
```

##### Leonardo

```
function
  any.text.exclaim
  gives
    exclaim.text
    plus "!"
take "hello"
```
