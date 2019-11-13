### Structures

Structures can be created freely using arbitrary words. The simplest structure is a single word:

```
zero
```

You can build more complex structures like this:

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

### Accessing structure fields

To access any field in the structure, write its name in a separate line:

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

To access deeper fields, access them one-by-one like this:

```
circle
  radius: 10
  center: point
    x: 10.2
    y: 13.5
center
point
x
```

will give:

```
x: 10.2
```

Note, that the syntax of Leonardo allows collapsing separate words into a single line:

```
circle
  radius: 10
  center: point
    x: 10.2
    y: 13.5
center point x
```

### Wrapping in a structure

If you typed a word which is not a field, Leonardo will wrap what you've typed so far in a structure. Assume that you've already typed something like this:

```
x: 10.2
y: 13.5
```

Now, if you type ```point```:

```
x: 10.2
y: 13.5
point
```

you'll get:

```
point
  x: 10.2
  y: 13.5
```

Like with fields, you can type several words in the same line, do:

```
x: 10.2
y: 13.5
point center
```

will give:

```
center: point
  x: 10.2
  y: 13.5
```

### Replacing

To replace what you've already typed with something else, use ```give``` word:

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

### Actions

Actions are like functions from "ordinary" programming languages; they are just named differently to promote more natural language. To create an action, use ```action``` word and provide its type and the thing it'll do with the value of that type:

```
action
  it: draw
  does: give: picture
```

To do the action, use ```do``` word and provide value which matches the type of the action:

```
action
  it: draw
  does: give: picture
do: draw
```

will give:

```
picture
```

The way actions work is, that when you ```do``` the action with a given value, it joins it with the code inside ```does```. In the above example we used ```give``` to ignore the value passed to the action, to produce a ```picture```. 

To see that would happen if we didn't use ```give```, let's make another example:

```
action
  it: number increment
  does: plus: one
do: 123 increment
```

would give:

```
123
plus: one
```
