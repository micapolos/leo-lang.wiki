### Table of Contents  
* [Grammar](#grammar)
* [Syntax](#syntax)
* [Normalization](#normalization)
* [Structures](#structures)
  * [Field access](#field-access)
  * [Making structures](#making-structures)
  * [`thing`](#thing)
  * [`boolean`](#boolean)
  * [`list`](#list)
  * [`equals`](#equals)
  * [`hash`](#hash)
* [Patterns](#patterns)
  * [`matches`](#matches)
  * [`anything`](#anything)
  * [`or`](#or)
  * [`repeating`](#repeating)
* [Definitions](#definitions)
  * [`is`](#is)
  * [`has`](#has)
  * [`does`](#does)
  * [`expands`](#expands)
  * [Pattern definitions](#pattern-definitions)
* [`match`](#match)
* [`do`](#do)
  * [`repeat`](#repeat)
* [`function`](#function)
* [`lazy`](#lazy)
* [`quote`](#quote)
* [`evaluate`](#evaluate)
* [`meta`](#meta)
* [`apply`](#apply)
* [`compile`](#compile)
* [`test`](#testing)
* [`comment`](#comment)

### <a name="grammar">Grammar</a>

Leonardo grammar consists of four terms: ***letter***, ***word***, ***sentence*** and ***script***:
* ***letter*** is any lower-case Unicode letter,
* ***word*** is a non empty sequence of ***letters***,
* ***sentence*** starts with a ***word*** followed by a ***script***,
* ***script*** is a sequence of ***sentences***, possibly empty.

Examples:
* `zero` - a script with a single sentence with a word `zero`,
* `minus three` - a script with a single sentence starting with word `minus` followed by a script `three`,
* `three, negate` - a script with two sentences: `three` and `negate`,
* `two, plus three, times four` - a script with three sentences: `two`, `plus tree` and `times four`.

The main idea behind Leonardo is, that everything can be expressed using the grammar above. It can be used both to describe data structures as well as programs. Leonardo is a system which gives meaning to the words, and allows writing programs which transforms one script to another. In example, you can write a program which transforms `two, plus two` to `four`.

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

To make the syntax a bit more practical for programmers, Leonardo defines additional syntax rules:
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

There's a special syntax for decimal numbers and text literals:

```
person
  name "John"
  age years 25
  height inches 70.25
```

...and a syntax for lists:

```
list
  - 10
  - 3.14159
  - "hello"
  - something completely different
```

Each of these special syntax extensions are just a "syntactic sugar", and internally are expanded to words and sentences. In example, the list above expands to: 

```
list link
  previous list link
    previous list link
      previous list link
        previous list empty
        last 10
      last 3.14159
    last "hello"
  last something completely different
```

### <a name="normalization"/> Normalization

The first thing Leonardo does when executing a program is *normalization*, which is a conversion from postfix to prefix notation.

So, `red.color` will be normalized to `color red`, and the following script:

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

Normalization allows you to use both prefix or postfix notation. Prefix notation is useful for describing structures, and postfix notation is useful for accessing structure fields. Infix notation remain unchanged.

### <a name="structures"/> Structures

The grammar of Leonardo can be easily used to describe data structures. _Structure_ is represented as a sentence. The starting word is structure _name_ and the following thing contains structure _fields_.

```
circle
  radius 10
  center point
    x 10
    y 20
```

The structure above is a `circle`, with `radius` and `center` fields. `radius` is a structure with number `10`, and `center` is a structure with a `point`, which contains `x` and `y` fields.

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

Deeper fields can be accessed one by one:

```
circle
  radius 10
  center point
    x 10
    y 20
center
point
x
number
```

or using dot notation:

```
circle
  radius 10
  center point
    x 10
    y 20
center.point.x.number
```

Both script will give `10`.

Fields can also be accessed using `get` word:

```
circle
  radius 10
  center point
    x 10
    y 20
get center
get point
get x
get number
```

#### <a name="making-structures"/> Making structures

Structures can be made in three ways.

First, they can be written explicitly:

```
point
  x 10
  y 20
```

Second, because of script normalization, they can be built using postfix notation:

```
x 10
y 20
point
```

Third, they can be build explicitly using `make` word.

```
x 10
y 20
make point
```
#### <a name="thing"/> `thing`

`thing` word is used to access the thing inside the structure:

```
point
  x 10
  y 20
thing
```

will give:

```
x 10
y 20
```

#### <a name="boolean"/> `boolean`

Boolean values in Leonardo are represented as `boolean false` and `boolean true` structures. Because of normalization, they can be written using dot-notation: `true.boolean` and `false.boolean`.

#### <a name="list"/> `list`

Lists in Leonardo are singly-linked. 
Empty list can be written as `list empty` or `empty.list`.
Non-empty list can be written using special syntax, which internally is represented in an expanded form.

```
list
  - 10
  - 3.14159
  - "hello"
  - something completely different
```

Accessing list items can be done as follows:

```
list
  - 10
  - 3.14159
  - "hello"
  - something completely different
link.previous.list
link.previous.list
link.last.number
```

will give:

```
3.14159
```

#### <a name="equals"/> `equals`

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

#### <a name="hash"/> `hash`

`hash` calculates hash number for any script.

```
point
  x 10
  y 20
hash
```

will give `hash 845455345`... or something similar.

### <a name="patterns"/> Patterns

Pattern is a script which can be used to match other scripts. Patterns are used as keys in definitions, and can be matched manually with `matches` word.

#### <a name="matches"/> `matches`

`matches` checks whether the pattern on the left matches the script on the right. Leonardo provides patterns for matching texts and numbers:

```
any text
matches "hello"
```

```
any number
matches 123
```

will give `boolean true`, and: 

```
any text
matches hello
```

```
any text
matches 123
```

will give `boolean false`.

#### <a name="anything"/> `anything`

`anything` is a pattern which matches everything.

```
anything
matches
  point
    x 10
    y 20
```

gives `boolean true`.

#### <a name="or"/> `or`

`or` matches one of two alternatives.

```
zero
or one
matches zero

zero
or one
matches one
```

give `boolean true`.

You can use more than alternatives:

```
zero
or one
or two
matches two
```

#### <a name="repeating"/> `repeating`

`repeating` used inside the pattern allows defining repeating patterns. When `repeating` is used with a word, it'll expand to the first containing pattern which starts with the given word.

The following pattern matches natural numbers:

```
natural
  zero
  or
    repeating natural
    next
```

will match: `natural zero`, `natural next natural zero`, `natural next natural next natural zero`, and so on.

The same pattern using prefix notation:

```
natural
  zero
  or next repeating natural
```

will match: `natural zero`, `natural next natural zero`, `natural next natural next natural zero`, and so on.

This is a pattern which matches linked list of numbers:

```
list
  empty
  or link
    previous repeating list
    last any number
```

### <a name="definitions"/> Definitions

Every definitions is built from a *pattern* and a *body*. A definition can be applied to any script which matches the pattern, and evaluates to another script. There are three types of definitions:

* constant definitions: `is` and `has`,
* function definitions: `does`,
* macro definitions: `expands`.

When evaluating a script, Leonardo finds the last matching definition and applies it. If no matching definition is found, the script remains unchanged.

#### <a name="is"/> `is`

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

#### <a name="has"/> `has`

`has` is similar to `is`, but defines a constant structure with a given thing.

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

#### <a name="does"/> `does`

`does` defines a function. When executing function body, all fields from the matching script are declared as local definitions inside the body.

```
any text
comma any text
does
  text
  plus ", "
  plus comma.text

"Hello"
comma "world!"
```

will give `"Hello, world!"`.

To visualize the concept of local definitions: when the function above is applied, its body is expanded to:

```
text
is "Hello"

comma text
is "world!"

text
plus ", "
plus comma.text
```

#### <a name="expands"/> `expands`

`expands` defines a macro which expands a piece of program to execute.

```
any number
make lucky
expands
  lucky.number
  word is number

7
make lucky

lucky.number
```

will give `7`.

#### <a name="pattern-definitions"/> Pattern definitions

Definitions can also be used to define patterns:

```
any vector
is vector
  x any number
  y any number
```

This definition can be then in other definitions:

```
any vector
plus any vector
does vector
  x
    vector.x.number
    plus plus.vector.x.number
  y
    vector.y.number
    plus plus.vector.y.number
```

#### <a name="match"/> `match`

`match` word can be used to match on structure field names and execute different program for different structures.
Matching is useful only inside functions, where the structure that the function operates on can be different from one function application to another.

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

List matching is performed on an expanded structure, and is no different from matching other structures.

```
empty.list
match
  empty "list is empty"
  link "list is not empty"
```

will match `empty` field, and give `"list is empty"`, while:

```
list
  - 10
  - 20
match
  empty "list is empty"
  link link.last.number
```

will match `link` field, and give `20`.

#### Matching in functions

The definition below will calculate the area of a shape, assuming it's a `rectangle` or a `triangle`:

```
area any shape
does area
  area.shape
  match
    rectangle
      rectangle.base.number
      times rectangle.height.number
    triangle
      triangle.base.number
      times triangle.height.number
      divided by 2
```

With this definition:

```
shape rectangle
  base 20
  height 10
area
```

will give `area 200`, and:

```
shape triangle
  base 20
  height 10
area
```

will give `area 100`.

### <a name="do"/> `do`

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
has 10

y
has 20

x.number
plus y.number
```

#### <a name="repeat"/> `repeat`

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

If `repeat` appears as the last word in a program, we are dealing with so called tail recursion. General recursion is when `repeat` appears somewhere in the middle of the program. This program will calculate 10-th factorial number: `1 * 2 * 3 * 4 * 5 * 6 * 7 * 8 * 9 * 10`.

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

The reason tail recursion is different from general recursion is, that tail recursion can be executed without using additional memory, while general recursion requires additional memory proportional to the number of repetitions.

Note: the program above is not the most efficient way to calculate Fibonacci number, because it uses general recursion instead of tail recursion.

### <a name="function"/> `function`

`function` can `take` any script which matches the pattern, and `does` a program on that script.

```
function
  any text
  does
    text
    plus "!"
take "hello"
```

will give `"hello!"`.

### <a name="lazy"/> `lazy`

`lazy` keeps its sub-script unevaluated and evaluates it only when needed:

```
lazy
  1
  plus 2
```

will give:

```
1
plus 2
```

But:

```
lazy
  1
  plus 2
plus 3
```

will give `6`.

`lazy` evaluates its script using the definitions captured at the moment lazy script was created.

#### <a name="quote"/> `quote`

`quote` excludes the entire sub-script from evaluation. The difference from `lazy` is, that it does not capture the definitions.

```
quote
  2
  plus 3
```

will give:

```
2
plus 3
```

### <a name="evaluate"/> `evaluate`

`evaluate` evaluates the script using current definitions:

```
quote
  2
  plus 3
evaluate
```

will give `5`, and:

```
quote
  2
  plus
    3
    times 4
evaluate
```

will give `14`.

#### <a name="meta"/> `meta`

`meta` excludes only the first word from a sentence from evaluation, but evaluates the sub-scripts.

```
2
meta plus
  3
  times 4
```

will give:

```
2
plus 12
```

### <a name="apply"/> `apply`

`apply` applies the first matching definition or does nothing if there's no matching definition.

```
quote
  2
  plus 3
apply
```

will give `5`.

Note, that `apply` does evaluate the script, so:

```
quote
  2
  plus
    3
    times 4
apply
```

will do nothing.


### <a name="compile"/> `compile`

`compile` compiles the script:

```
quote
  x
  is 10
compile
x
```

will give `10`.

### <a name="testing"/> Testing

Tests are written directly after the code to be tested.

```
exclaim any text
does
  exclaim.text
  plus "!"

test
  exclaim "hello"
  equals "hello!"
```

In case of failure, the test will stop the execution of the program immediately and report an error:

```
exclaim any text
does
  exclaim.text
  plus "?"

test
  exclaim "hello"
  equals "hello!"
```

will report the following error:

```
test error
  exclaim "hello"
  equals "hello?"
  should equal "hello!"
```

### <a name="comment"/> `comment`

`comment` has no meaning to Leonardo. Its only purpose is to provide additional information to the reader of the script.

```
comment
  the program below
  should give 4

2
plus 2
```
