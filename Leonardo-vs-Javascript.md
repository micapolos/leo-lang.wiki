### Comments

###### Javascript

```
// This is a comment
// spanning multiple lines
```

or

```
/* 
 * This is a comment
 * spanning multiple lines
 */
```

###### Leonardo

```
comment
  this is a comment
  spanning multiple lines
```

Leonardo uses the same syntax for code and for data, so you can put any code inside comments:

```
comment
  2
  plus 3
  times 5
```

### Variables

###### Javascript

Javascript has variable and constant declarations:

```
var luckyNumber = 5;
const helloString = "hello";
luckyNumber = luckyNumber + 2;
```

###### Leonardo

Leonardo is purely functional language, and declarations are immutable. Expressions in Leonardo can only see previous declarations, so variables can be "simulated" by re-declaring the same thing.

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

### Objects

###### Javascript

```
{ 
  circle: {
    radius: 10,
    center: {
      point: {
        x: 10,
        y: 20
      }
    }
  }
}
```

###### Leonardo

```
circle
  radius 10
  center point
    x 10
    y 20
```

#### Field access

###### Javascript

```
{ 
  circle: {
    radius: 10,
    center: {
      point: {
        x: 10,
        y: 20
      }
    }
  }
}.circle.radius.center.point.x
```

will give `10`.

###### Leonardo

```
circle
  radius 10
  center point
    x 10
    y 20
radius.center.point.x.number
```

will give `10`.

#### Single-field objects

###### Javascript

Trying to access non-existing field in Javascript results in `undefined`.

```
{ 
  x: 10,
  y: 20,
}.point
```

will give `undefined`.

###### Leonardo

Leonardo will build a new object:

```
x 10
y 20
point
```

will give:

```
point
  x 10
  y 20
```

###### Javascript

Accessing anything inside `undefined` will throw an error.

```
{ 
  x: 10,
  y: 20,
}.point.center
```

will throw an error.

###### Leonardo 

Leonardo will always create a new object:

```
x 10
y 20
point.center
```

will give:

```
center point
  x 10
  y 20
```

###### Leonardo

circle.shape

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

The syntax above is syntactic sugar for:

```
list link
  previous list link
    previous list link
      previous list empty
      last 10
    last 20
  last 30
```

It means that accessing list content can be done as follows:

```
list
  item 10
  item 20
  item 30
link.previous.list
link.last.number
```

will give:

```
20
```
