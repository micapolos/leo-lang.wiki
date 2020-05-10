### Table of Contents  
* [Grammar](#grammar)
* [Syntax](#syntax)
* [Comments](#comments)
* [Normalization](#normalization)
* [Definitions](#definitions)
* [Structures](#structures)
  * [Field access](#field-access)
  * [Structure content](#structure-content)
  * [Building structures](#simple-structures)
  * [Booleans](#booleans)
  * [Lists](#lists)
  * [Equality](#equality)
  * [Field matching](#field-matching)
* [Control blocks](#control-blocks)
  * [One time execution](#one-time-execution)
  * [Repetition](#repetition)
  * [Recursion](#recursion)
* [Functions](#functions)
  * [Definition](#function-definition)
  * [Parameters](#function-parameters)
  * [Application](#function-application)
  * [Expression](#function-expression)
* [Quoting](#quoting)
* [Macros](#macros)
* [Testing](#testing)
* [Dictionaries](#dictionaries)

### <a name="grammar">Grammar</a>

Leonardo grammar consists of two terms: ***word*** and ***sentence***. 

A _word_ contains non-empty sequence of _letters_, in example: "_zero_", "_plus_", "_print_".

A _sentence_ is either empty, or consists of a _word_ with two sub-sentences: one of the left, and one on the right.

Examples:
* "": empty sentence,
* "_zero_": a sentence consisting of a single word "_zero_" without any sub-sentences,
* "_minus three_": a sentence consisting of a word "_minus_" and a single sub-sentence on the right: "_three_",
* "_three, negate_": a sentence consisting of a word "_negate_" and a single sub-sentence on the left: "_three_",
* "_two, plus three_": a sentence consisting of a word "_plus_" and two sub-sentences: "_two_" on the left and "_three_" on the right.
* "_two, plus three, times four_": a sentence consisting of a word "_times_" and two sub-sentences: "_two, plus tree_" on the left and "_four_" on the right.

### <a name="syntax">Syntax</a>

Syntax based on words and interpunction becomes limiting very quickly. Leonardo defines a syntax based on indentation, which allows representing arbitrary complex sentences. 

In its basic form, the left sub-sentence is written first, followed by word in a new line, followed by a right sub-sentence indented using two spaces.

Example:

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
send
  to
    everyone
```

Leonardo defines additional syntax rules which makes it a little bit more practical. You can use _space_ instead of indentation if the right sub-sentence is simple, and _dot_ to connect single-word sentences:

```
two
plus
  three
  times four
minus five
negate.inverse.print
send to everyone
```

There's a special syntax for number and text literals:

```
person
  first name "John"
  last name "Doe"
  age 25
```

and a special syntax for lists:

```
list
  - apple
  - orange
  - banana
```

It's important to understand, that all of these syntax rules are just a syntactic "sugar" for sentences. Leonardo will eventually allow defining custom syntax rules, suitable for custom use-cases. In example: it'll possible to define custom syntax for math formulas instead of using `plus`, `minus` and `times` words.

The main realization of Leonardo is, that everything we deal with can be described using words, so it should be possible to transform any syntax to words and sentences.

### <a name="comments"/> Comments

Comments has no meaning to Leonardo. They only provide additional information to the reader of the code.

```
comment
  the program below
  should give 4

2
plus 2
```

<a name="definitions"/>

### <a name="normalization"/> Normalization

The first thing Leonardo does when executing a program is "normalization", which is a conversion from postfix sentences to prefix sentences. The idea behind this conversion is, that there is no semantic difference between "_zero, negate_" and "_negate: zero_" sentences.

In example, the sentences below:

```
zero
negate

my.document.print

x 10
y 20
point.center
``` 

will be converted to:

```
negate zero

print document my

center point
  x 10
  y 20
```
### Definitions

Definitions are the way to "teach" Leonardo new things.

```
lucky.number
is 5

hello.text
is "hello"

unlucky.number
is
  lucky.number
  plus 10

lucky.number
is
  lucky.number
  plus 2
```

With the definitions above:

* `hello.text` will give `"hello"`,
* `unlucky.number` will give `15` (because it was defined before `lucky.number` was re-defined), 
* `lucky.number` will give `7` (because it was redefined based on the previous definition).

### <a name="structures"/> Structures

_Structures_ are represented by prefix sentences (sentences without a left sub-sentence). The starting word serves as the _name_ of the structure, and the right sub-sentence is a _content_ of a structure: a list of its _fields_.

```
circle
  radius 10
  center point
    x 10
    y 20
```

The structure above is a `circle`, with `radius` and `center` fields. `radius` is number `10`, and `center` is a `point`, which contains `x` and `y` coordinates.

#### <a name="structure-content"/> Structure content

The `content` keyword can be used to access the content of a structure:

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

#### <a name="field-access"/> Field access

Structure fields can be accessed by their name:

```
circle
  radius 10
  center point
    x 10
    y 20
center
```

will give:

```
center point
  x 10
  y 20
```

Deeper fields can be accessed using dot-notation:

```
circle
  radius 10
  center point
    x 10
    y 20
radius.center.point.x.number
```

will give `10`.

#### <a name="simple-structures"/> Building structures

Because of normalization, structures can be built using both prefix and postfix notation.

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

Dot notation can be used to build deeper structures:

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

#### <a name="booleans"/> Booleans

Boolean values in Leonardo are represented as `boolean false` and `boolean true` structures. Because of normalization, they can be written using dot-notation: `true.boolean` and `false.boolean`.

#### <a name="lists"/> Lists

Lists in Leonardo are singly-linked.

Empty list can be written as `list empty` or `empty.list`.

Non-empty list:

```
list
  - 10
  - 20
  - 30
```

The above syntax is a syntactic sugar for:

```
list
  previous list
    previous list
      previous empty.list
      last 10
    last 20
  last 30
```

Accessing list items can be done as follows:

```
list
  - 10
  - 20
  - 30
previous.list
last.number
```

will give:

```
20
```

### <a name="equality"/> Equality

All objects in Leonardo can be compared using structural equality. All of these:

```
2
equals 2

point
  x 10
  y 20
equals point
  x 10
  y 20
```

will give `boolean true`, and all of these:

```
2
equals 3

2
equals point
  x 10
  y 20
```

will give `boolean false`.

### <a name="field-matching"/> Field matching

`match` word can be used to match on structure field names and execute different program for different structures.

#### Boolean matching

```
3
equals 4
match
  true "equal"
  false "not equal"
```

will give `"not equal"`.

Explanation:
* `equals` will give `boolean false`,
* `match` will match a structure with single `false` field,
* the matching program will give "not equals".

#### List matching

```
empty.list
match
  empty "list is empty"
  previous.last
    previous.list
    append
      last.number
      plus 1
```

will match `empty` field, and will give `"list is empty"`, and:

```
list
  - 10
  - 20
match
  empty "list is empty"
  previous.last "list is not empty"
```

will match a structure with `previous` and `last` fields, and will give `"list is not empty"`.

#### General matching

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

will give `200`, and:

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

### <a name="control-blocks"/> Control blocks

Leonardo provides several control blocks, which allows executing a given program on a given data.

#### <a name="one-time-execution"/> One time execution

`give` word takes the data on the left, and executes the program on the right where each data field is locally bound by its name.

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

To better understand the concept of local bindings, the above program is equivalent to:

```
first
is first name "John"

second
is second name "Doe"

first.name.text
plus " "
plus last.name.text
```

#### <a name="repetition"/> Repetition

To repeat execution of a program on a given data, use `give` word in combination with `repeating`. The program below will print numbers from `1` to `1000` on the console, and evaluate to `"done"` at the end. The `repeat` word repeats the execution of the program with the new data.

```
1
give repeating
  number.printed
  equals 1000
  match
    true "done"
    false
      number
      plus 1
      repeat
```

Repeating can be used only if `repeat` is the last operation in the program. It's said that `repeat` must be in the tail position, hence it's called a tail recursion. Repetition does not use additional space on the execution stack; the only thing it consumes is time.

#### <a name="recursion"/> Recursion

If it's not possible to use `repeat` in a tail position, we can use recursion which does not have this limitation. 
However, recursion uses additional space on the execution stack, proportional to the number of repetitions.

The previous program could potentially be written using recursion:

```
1
give recursing
  number.printed
  equals 1000
  match
    true "done"
    false
      number
      plus 1
      recurse
```

However, instead of being executed in constant memory, it'll use 1000 "pieces" of memory before it ends.

### <a name="functions"/> Functions

#### <a name="function-definition"/> Function definition

Functions are defined using pattern matching. To define a function, write a pattern followed by `gives` containing the program to execute. Inside the pattern, `any` keyword matches any object.

```
any.text.exclaim
gives
  exclaim.text
  plus "!"
```

#### <a name="function-parameters"/> Functions parameters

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

```
"Hello".exclaim
```

#### <a name="function-expression"/> Function expression (aka lambda)

`function` word is used to specify function expression, and `take` word is used for function application.

```
function
  any.text.exclaim
  gives
    exclaim.text
    plus "!"
take "hello"
```

### <a name="quoting"/> Quoting

Leonardo uses the same syntax for code and data. Leonardo evaluates processed sentences on-the-fly, assuming that they represent the code. To represent a sentence as data, use `quote`.

```
quote
  2
  plus 3
```

will not evaluate the sentence, and will give:

```
2
plus 3
```

To evaluate a data using current definitions, use `evaluate` word:

```
quote
  2
  plus 3
evaluate
```

will give `5`.

Evaluation uses definitions which are present at the moment of evaluation, and not the ones which were present at the moment of quoting.

```
x
is 10

code
is quote
  x
  plus 1

x
is 20

code.evaluate
```

will give `21`.

### <a name="Macros"/> Macros

TBD

### <a name="testing"/> Testing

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

In Leonardo, a `dictionary` consists of definitions. Dictionaries can be defined directly inside the code, but usually will be stored in `.leo` files on the file system.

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
