Things in Leonardo are described using nouns, and have a structure. The simplest structure is described by a single noun:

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
my: big: circle
```

### Manipulating things

Things forms structures. To access anything which is part of some other thing, write its name in a separate line. Assume we have this:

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
```

will give:

```
x: 10.2
```

Note, that the syntax of Leonardo allows collapsing separate words into a single line, so we can write this instead:

```
circle
  radius: 10
  center: point
    x: 10.2
    y: 13.5
center point x
```

### Making things

If you type a single word, Leonardo will try to get the thing inside by name. However, if it does not find it, it'll do the opposite and build larger thing out of it. In example, assume that you have:

```
x: 10.2
y: 13.5
```

Now, when you type something which is not inside your thing:

```
x: 10.2
y: 13.5
point
```

it will give:

```
point
  x: 10.2
  y: 13.5
```

For your convenience, Leonardo let's you type several words in a single line, so:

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

### Changing things

You can change things using ```set``` word:

```
point
  x: 10.2
  y: 13.5
set: x: 20.5
```

will give:

```
point
  x: 20.5
  y: 13.5
```

You can change several things in one go:

```
point
  x: 10.2
  y: 13.5
set
  x: 20.5
  y: 5.1
```

will give:

```
point
  x: 20.5
  y: 5.1
```

TODO: What about changing things deeper in the structure?

### Replacing things

To replace what you've already typed with something completely different, use ```give``` word:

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

If you want to delete everything, you can write:

```
point
  x: 10.2
  y: 13.5
give: nothing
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
plus: 1
```
