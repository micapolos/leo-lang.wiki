### Table of Contents  
* [Grammar](#grammar)
* [Syntax](#syntax)
* [Comments](#comments)
* [Variables](#variables)
* [Objects](#objects)
  * [Field access](#field-access)
  * [Simple objects](#simple-objects)
  * [Object content](#content)
  * [Booleans](#booleans)
  * [Lists](#lists)
* [Conditionals](#conditionals)
* [Local definitions](#local-definitions)
* [Functions](#functions)
  * [Definition](#function-definition)
  * [Parameters](#function-parameters)
  * [Application](#function-application)
  * [Expression](#function-expression)
* [Quoting](#quoting)
* [Testing](#testing)
* [Dictionaries](#dictionaries)

### <a name="grammar">Grammar</a>

The entire grammar of Leonardo consists only of two entities: ***words*** and ***sentences***. A word contains non-empty sequence of letters, in example: "_zero_", "_plus_", "_print_". A sentence may be empty or consist of two sentences with a word in a middle.

Examples:
* "_two, plus three_": a sentence consisting of a word "_plus_", and two sentences: "_two_" on the left and "_three_" on the right.
* "_minus three_": a sentence consisting of a word "_minus_" and a single sentence on the right: "_three_".
* "_document, print_": a sentence consisting of a word "_print_" and a single sentence on the left: "_document_".
* "_run_": a sentence consisting of a single word "_run_".

Sentences may be deeply nested, and the natural notation using words and punctuation stops being functional pretty quickly. For this purpose, Leonardo defines a syntax which allows representing arbitrary complex sentences.

### <a name="syntax">Syntax</a>

Leonardo syntax is based on indentation. In the basic form, every sentence is written in a separate line (or multiple lines), followed by word, followed by a sentence indented by two spaces.

```
two
plus
  three
  times
    four
minus
  five
negate
inverse
print
sent
  to
    everyone
```

There are few additional rules which makes this syntax a little bit more practical. You can use _space_ if the right-hand-side sentence is simple, and _dot_ for sentences which consists of single word only.

```
two
plus
  three
  times four
minus five
negate.inverse.print
send to everyone
```

In additional to that, there's a special syntax for number and text:

person
  first name "John"
  last name "Doe"
  age 25

#####

### <a name="comments">Comments</a>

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

<a name="variables"/>

### Variables

###### Javascript

Javascript has variable and constant declarations:

```
var luckyNumber = 5;
const helloString = "hello";
luckyNumber = luckyNumber + 2;
```

###### Leonardo

All declarations in Leonardo are immutable. Expressions in Leonardo can only use previously defined declarations. Variable assignment can be "simulated" by re-declaring a variable.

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

Trying to access non-existing field in Javascript object results in `undefined`.

```
{ 
  x: 10,
  y: 20,
}.point
```

###### Leonardo

Leonardo will build a new object containing single field with the given inside.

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

Accessing anything inside `undefined` will throw an error:

```
{ 
  x: 10,
  y: 20,
}.point.center
```

###### Leonardo 

Leonardo provides more symmetry, and it will create a new object instead.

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

#### Object content

The `content` keyword can be used to access the content of a single-field object:

```
point
  x 10
  y 20
content
```

will give:

```
x 10
y 20
```

#### <a name="booleans"/> Booleans

###### Leonardo

Boolean values in Leonardo are represented as `boolean false` and `boolean true` objects. They can also be written as `true.boolean` and `false.boolean`.

#### <a name="lists"/> Lists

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

### Conditionals

###### Javascript

Javascript provides conditional `?` expression which can be used to select one of two expressions, based on the boolean value.

###### Leonardo

Leonardo provides `match` keyword, which can be used to match on field names.

It can be used to match on boolean value:

```
3
equals 4
match
  true "ok"
  false "not ok"
```

will give `"not ok"`. Note, that boolean in Leonardo is represented either as `boolean false` or `boolean true` object.

But it can be used to match on a field of any single-field object. In the example below, the `shape` object contains single `rectangle` field, which can be matched on:

```
shape rectangle
  base 20
  height 10
match
  rectangle
    rectangle.base.number
    times rectangle.height.number
  triangle
    triangle.base.number
    times triangle.height.number
    divided by 2
```

will give `200`.

And in the following example:

```
shape triangle
  base 20
  height 10
match
  rectangle
    rectangle.base.number
    times rectangle.height.number
  triangle
    triangle.base.number
    times triangle.height.number
    divided by 2
```

will give `100`.

### <a name="local-definitions"/> Local definitions

###### Javascript

```
with ({
  first: { name: "John" },
  last: { name: "Doe" }
}) {
  first.name + " " + last.name
}
```

will give `John Doe`.

###### Leonardo

```
first name "John"
last name "Doe"
give
  first.name.text
  plus " "
  plus last.name.text
```

will give:

```
"John Doe"
```

### <a name="functions"/> Functions

#### <a name="function-definition"/> Function definition

###### Javascript

Functions can be defined on a prototype:

```
String.prototype.exclaim = function() { 
  return this + "!";
}
```

or as standalone:

```
function stringExclaim(string) {
  return string + "!";
}
```

###### Leonardo

Functions are defined using pattern matching. To define a function, write a pattern followed by `gives` containing the program to execute. Inside the pattern, `any` keyword matches any object.

```
any.text.exclaim
gives
  exclaim.text
  plus "!"
```

#### <a name="function-parameters"/> Functions parameters

###### Javascript

A function in Javascript can take any number of named parameters:

```
String.prototype.wrap = function(leftString, rightString) { 
  return leftString + this + rightString;
}
```

###### Leonardo

Patterns can be used for single- and multi- parameter functions:

```
any.text
wrap
  left any.text
  right any.text
gives
  wrap.left.text
  plus text
  plus wrap.right.text
```

#### <a name="function-application"/> Function application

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

#### <a name="function-expression"/> Function expression (aka lambda)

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

### <a name="quoting"/> Quoting

###### Javascript

Javascript let's you put a piece of code inside a string:

```
const code = "x + 1"
```

and then evaluate it using current definitions:

```
const x = 10
eval(code)
```

will give `11`.

###### Leonardo

Leonardo is homoiconic, which means that it uses the same syntax for code and data. Quoting is like putting a piece of code into a string.

```
quote
  x
  plus 1
```

will give:

```
x
plus 1
```

It can be later evaluated:

```
code
is
  x
  plus 1

x
is 10

code.evaluate
```

will give `11`.

### <a name="testing"/> Testing

###### Javascript

Java script does not provide built-in support for testing. Usually, tests are written in separate files and executed separately from the actual code.

###### Leonardo

Tests are written directly after the code to be tested.

```
any.text.exclaim
gives
  exclaim.text
  plus "!"

test
  "hello".exclaim
  gives "hello!"
```

In case of failure, the test will stop the execution of the program immediately and report an error:

```
any.text.exclaim
gives
  exclaim.text
  plus "?"

test
  "hello".exclaim
  gives "hello!"
```

will report the following error:

```
test error
  it "hello".exclaim
  gave "hello?"
  should give "hello!"
```

### <a name="dictionaries"/> Dictionaries (aka modules)

###### Javascript

TODO: Javascript modules.

###### Leonardo

In Leonardo, a `dictionary` serves the same role as Javascript module: it provides definitions. In Leonardo, dictionary can be defined directly inside the code, but usually will be stored in `.leo` files on the file system.

The dictionary below contains two definitions: one constant and one function.

```
dictionary
  exclamation.text
  is "!"

  any.text.exclaim
  gives
    exclaim.text
    plus exclamation.text
```

Dictionaries are ordinary Leonardo objects, so they can be assigned to a variable:

```
exclamation.dictionary
is dictionary
  exclamation.text
  is "!"

  any.text.exclaim
  gives
    exclaim.text
    plus exclamation.text
```

To use definitions provided by a dictionary, use `use` keyword:

```
use exclamation.dictionary
"hello".exclaim
```

will give `"hello!"`.
