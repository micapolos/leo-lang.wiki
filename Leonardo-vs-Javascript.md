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

### Lists

Javascript does not have built-in immutable list data type. It only provides mutable Array, which can be used in immutable way:

```
const myArray = [10, 20, 30]
const extendedArray = [...myArray, 40]
```

Functional operations:

```
[10, 20, 30]
  .map(number => number + 1)
  .reduce((reduced, next) => reduced + next, 0)
```

##### Leonardo

Leonardo has immutable singly-linked list. Appending at the end of the list has constant time.

```
my.list
is list
  item 10
  item 20
  item 30

extended.list
is
  my.list
  append 40
```

Functional operations:

```
list
  item 10
  item 20
  item 30
map function
  any.number
  gives
    number
    plus 1
fold
  initial 0
  function
    folded any.number
    next any.number
    gives
      folded.number
      plus next.number
```
