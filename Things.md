Things in Leonardo are described using nouns. The simplest thing is described by a single noun:

```
zero
```

You can build more complex things like this:

```
point
  x: 10.2
  y: 13.5
```

```
circle
  radius: 2.5
  center: point
    x: 10.2
    y: 13.5
```

To give more freedom when describing things, you can also use adjectives and other natural language constructs:

```
my big circle
```

### Nothing

```nothing``` is a special word in Leonardo, which does... nothing. You can write ```nothing``` any number of times, and it'll behave as you didn't write anything:

```
point
  x: nothing 10.2 nothing
  y: nothing nothing 13.5 nothing
nothing
```

will give:

```
point
  x: 10.2
  y: 13.5
```

### Comments

You can use ```comment``` word to write anything that is important to you, but is of no importance to Leonardo.

```
comment: "a point in two-dimensional space"
point
  comment: first coordinate
  x: 10.2
  comment: second coordinate
  y: 13.5
```

### Deleting things

You can delete anything you wrote using ```delete``` word like this:

```
point
  x: 10.2
  y: 13.5
delete
```

will give:

```
```

### Replacing things

If you want to replace the thing you write something else, you can write ```delete``` and then write the new thing. However, you can also write ```give``` word followed by the new thing.

```
point
  x: 10.2
  y: 13.5
give: something: else
```

will give:

```
something: else
```

### Manipulating things

Things form structures. To access anything which is part of some other thing, write its name in a separate line. Assume we have this:

```
point
  x: 10.2
  y: 13.5
```

Typing ```x``` in a separate line:

```
point
  x: 10.2
  y: 13.5
x
```

will give:

```
x: 10.2
```

To access things deeper in the structure, write their names one-by-one like this:

```
circle
  radius: 10
  center: point
    x: 10.2
    y: 13.5
center
point
x
number
```

will give:

```
10.2
```

Note, that the syntax of Leonardo allows collapsing separate words into a single line, so we can write this instead:

```
circle
  radius: 10
  center: point
    x: 10.2
    y: 13.5
center point x number
```

### Building things

If you type a single word, Leonardo will try to find a matching thing inside. If it does not find it, it'll do the opposite and build larger thing out of it. Let's consider the example:

```
point
  x: 10.2
  y: 13.5
center
```

Since Leonardo can not find ```center``` inside a ```point```, it will build the following thing instead:

```
center: point
  x: 10.2
  y: 13.5
```

### Setting things

You can change things inside other things using a word ```set```:

```
circle
  radius: 10
  center: point
    x: 10.2
    y: 13.5
set: radius: 200.5
```

will give:

```
circle
  radius: 200.5
  center: point
    x: 10.2
    y: 13.5
```

You can change several things in one go, on any depth level inside the structure:

```
circle
  radius: 10
  center: point
    x: 10.2
    y: 13.5
set
  radius: 200.5
  center point y: -10
```

will give:

```
circle
  radius: 200.5
  center: point
    x: 10.2
    y: -10
```

### Updating things

```
point
  x: 10.2
  y: 13.5
update
  x: plus: 200
  y: minus: 10
```

will give:

```
point
  x: 210.2
  y: 3.5
```

### Types

TODO: Describe how to declare new types.

### Casting

Leonardo is a strongly-typed language, which means that every value has its type. If no types are specified, the type of what you write is the thing itself. It means that in the lack of ```boolean``` definition, the type of:

```
true
```

is simply:

```
true
```

If you want to assign a type to your value, use ```as``` keyword.

```
true
as: choice: true false
```

The above code would still give you:

```
true
```

with the difference that its type would be:

```
choice: true false
```

Which leads us to matching...

### Word matching

Assuming that your value is a ```choice```, you can perform word matching and give different result depending on the actual word used. Example:

```
true
match
  true: give: false
  false: give: true
```

would give:

```
false
```
