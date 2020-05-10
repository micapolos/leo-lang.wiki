### Variable declaration

###### Javascript

```
var luckyNumber = 5;
const helloString = "hello";
luckyNumber = luckyNumber + 2;
```

###### Leonardo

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

###### Javascript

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

###### Leonardo

Functions are defined using pattern matching, where `any` stands for anything.

```
any.text.exclaim
gives
  exclaim.text
  plus "!"
```

### Function application

###### Javascript 

```
"hello".exclaim()
```

or:

```
stringExclaim("hello")
```

###### Leonardo

```
"Hello".exclaim
```

### Function (lambda) expressions

###### Javascript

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

###### Leonardo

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

#### Literals

###### Javascript

```
[10, 20, 30]
```

###### Leonardo

```
list
  item 10
  item 20
  item 30
```

#### Appending

###### Javascript

```
[...[10, 20, 30], 40]
```

###### Leonardo

```
list
  item 10
  item 20
  item 30
append 40
```

#### Functional goodies

###### Javascript

```
[10, 20, 30]
  .map(number => number + 1)
  .reduce((reduced, next) => reduced + next, 0)
```

###### Leonardo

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
