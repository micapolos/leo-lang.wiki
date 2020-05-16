### Table of Contents  
* [Grammar](#grammar)
* [Syntax](#syntax)
* [Normalization](#normalization)
* [Definitions](#definitions)
  * [Is](#is)
  * [Has](#has)
  * [Does](#does)
  * [Expands](#expands)
* [Comments](#comments)
* [Structures](#structures)
  * [Field access](#field-access)
  * [Structure content](#structure-content)
  * [Building structures](#simple-structures)
  * [Booleans](#booleans)
  * [Lists](#lists)
  * [Equality](#equality)
  * [Field matching](#field-matching)
* [Do command](#do-command)
  * [Repetition](#repetition)
  * [Recursion](#recursion)
  * [Lazy evaluation](#lazy-evaluation)
* [Functions](#functions)
  * [Definition](#function-definition)
  * [Parameters](#function-parameters)
  * [Application](#function-application)
  * [Expression](#function-expression)
* [Quoting](#quoting)
  * [Script](#script)
  * [Word](#word)
* [Testing](#testing)

### <a name="grammar">Grammar</a>

Leonardo grammar consists of four terms: ***letter***, ***word***, ***sentence*** and ***script***:
* `letter` is any lower-case Unicode letter,
* `word` is a non empty sequence of `letters`,
* `sentence` starts with a `word` followed by a `script`,
* `script` is a sequence of `sentences`, possibly empty.

Examples:
* `zero` - a script with a single sentence with a word `zero`,
* `minus three` - a script with a single sentence starting with word `minus` followed by a script `three`,
* `three, negate` - a script with two sentences: `three` and `negate`,
* `two, plus three, times four` - a script with three sentences: `two`, `plus tree` and `times four`.

### <a name="syntax">Syntax</a>

Syntax based on words and interpunction becomes limiting very quickly. Leonardo defines a syntax based on indentation, which allows representing arbitrary complex sentences. 

In its basic form, each sentence is written in a separate line, and sub-sentences are indented using two spaces:

```
two
minus
  five
plus
  screen
  width
  times
    screen
    height
negate
inverse
print
send
  to
    john
    peter
    annie
```

To make it a bit more practical, Leonardo has additional syntax rules:
* using _space_ instead of indentation for single-sentence sub-scripts,
* using _colon_ and _comma_ to separate sub-sentences,
* using _dot_ to connect single-word sentences.

```
two
minus five
plus
  screen.height
  times screen.width
negate, inverse, print
send to: john, peter, annie
```

There's a special syntax for number and text literals:

```
person
  name "John"
  age 25
```
<a name="definitions"/>

### <a name="normalization"/> Normalization

The first thing Leonardo does when executing a program is *normalization*, which is a conversion from postfix to prefix notation.

So, `red.color` will be normalized to `color red`.

The script below:

```
x 10
y 20
point.center
```

will be normalized to:

```
center point
  x 10
  y 20
```

Normalization allows you to use both prefix or postfix notation. Prefix notation is useful for describing structures, and postfix notation is useful for accessing fields.

### Definitions

Every definitions is built from a *pattern* and a *body*. A definition can be applied to any sentence which matches its pattern, and evaluates to another sentence. There are three types of definitions:

* constant definitions: `is` and `has`,
* function definitions: `does`,
* macro definitions: `expands`.

#### <a name="is"/> Is

`is` defines a constants. 

```
lucky.number
is 5

unlucky.number
is
  lucky.number
  minus 2

lucky.number
plus unlucky.number
```

will give `8`.

#### <a name="has"/> Has

`has` is similar to `is`, but defines a constant structure with a given content.

```
my.favorite.point
has
  x lucky.number
  y unlucky.number

my.favorite.point
```

will give:

```
point
  x 5
  y 3
```

#### <a name="does"/> Does

`does` defines a function, where `any` matches any content.

```
any.text
comma any.text
does
  text
  plus ", "
  plus comma.text

"Hello"
comma "world!"
```

will give `"Hello, world!"`.

#### <a name="expands"/> Expands

`expands` defines a macro which expands to a program.

```
any.number
make lucky
expands
  lucky.number
  word is number

7
make lucky

lucky.number
```

will give `7`.

### <a name="comments"/> Comments

Comments has no meaning to Leonardo. They only provide additional information to the reader of the code.

```
comment
  the program below
  should give 4

2
plus 2
```

### <a name="structures"/> Structures

_Structure_ is represented as a sentence. The starting word is its _name_ and the following sub-script is its _content_, where each sentence is a _field_.

```
circle
  radius 10
  center point
    x 10
    y 20
```

The structure above is a `circle`, with `radius` and `center` fields. `radius` is a structure with number `10`, and `center` is a structure with a `point`, which contains `x` and `y` fields.

#### <a name="structure-content"/> Structure content

`content` word is used to access the content of a structure:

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
center.point.x.number
```

will give `10`.

#### <a name="simple-structures"/> Building structures

Because of normalization, structures can be created using both prefix and postfix notation.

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
  - 3.14159
  - "hello"
  - something completely different
```

The above syntax is a syntactic sugar for:

```
list linked
  previous list linked
    previous list linked
      previous empty.list
        previous empty.list
        last 10
      last 3.14159
    last "hello"
  last something completely different
```

Accessing list items can be done as follows:

```
list
  - 10
  - 3.14159
  - "hello"
  - something completely different
linked.previous.list
linked.previous.list
linked.last.number
```

will give:

```
3.14159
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
  linked "list is not empty"
```

will match `empty` field, and give `"list is empty"`, while:

```
list
  - 10
  - 20
match
  empty "list is empty"
  linked "list is not empty"
```

will match `linked` field, and give `"list is not empty"`.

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

### <a name="do-command"/> Do command

`do` executes a program on a data. The script before `do` is the _data_, and the script after `do` is the _program_. The data is passed to the program as local definitions.

```
x 10
y 20
do
  x.number
  plus y.number
```

will give `30`.

The program above is equivalent to:

```
x
is x 10

y
is y 20

x.number
plus y.number
```

#### <a name="repetition"/> Repetition

To repeat execution of a program, use `repeat` word anywhere inside `do` program. The execution of the program will restart from currently evaluated data.

The simplest program which does nothing but repeats forever is:

```
do repeat
```

This program will also repeat forever, but each time it will print a number on the console and increase it by one:

```
1
do
  number.printing
  plus 1
  repeat 
```

#### <a name="recursion"/> Recursion

Recursion is a special form of repetition, where `repeat` appears somewhere in the middle of the program, instead of the end. This program will calculate 10-th factorial number: `1 * 2 * 3 * 4 * 5 * 6 * 7 * 8 * 9 * 10`.

```
10
do
  number
  equals 1
  match
    true number
    false
      number
      minus 1
      repeat
      times number
```

Note: this is not the most efficient way to calculate Fibonacci number, because it uses general form of recursion instead of a tail recursion.

#### <a name="lazy-evaluation"/> Lazy evaluation

`lazy` keeps its sub-script unevaluated, and requires `force` to be evaluated:

```
lazy
  1
  plus 2
```

will give:

```
lazy
  1
  plus 2
```

Use `force` to force the evaluation:

```
lazy
  1
  plus 2
force
```

will give `3`.

### <a name="functions"/> Functions

#### <a name="function-definition"/> Function definition

Functions are defined using pattern matching. To define a function, write a pattern followed by `does` containing the program to execute. Inside the pattern, `any` keyword matches any object.

```
any.text.exclaim
does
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
does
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
  does
    exclaim.text
    plus "!"
take "hello"
```

### <a name="quoting"/> Quoting

Leonardo uses the same syntax for code and data. Everything you type will be evaluated according to the current definitions. Quoting is used to exclude certain parts of a program from evaluation.

#### <a name="script"/> Script

`script` exclude the entire script from evaluation.

```
script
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
script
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
is script
  x
  plus 1

x
is 20

code.evaluate
```

will give `21`.

#### <a name="word"/> Word

`word` excludes only the first word from a sentence from evaluation, but evaluates the sub-scripts.

```
2
word plus
  3
  times 4
```

will give:

```
2
plus 12
```

### <a name="testing"/> Testing

Tests are written directly after the code to be tested.

```
any.text.exclaim
does
  exclaim.text
  plus "!"

test
  "hello".exclaim
  does "hello!"
```

In case of failure, the test will stop the execution of the program immediately and report an error:

```
any.text.exclaim
does
  exclaim.text
  plus "?"

test
  "hello".exclaim
  does "hello!"
```

will report the following error:

```
test error
  it "hello".exclaim
  equals "hello?"
  should equal "hello!"
```
