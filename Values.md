### Structural values

Structural values can be created freely from arbitrary words. The simplest structural value is a single word:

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

gives:

```
x: 10.2
```

To access deeper fields, access them one-by-one:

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

Note, that the syntax of Leonardo allows collapsing separate words into a single line, like this:

```
circle
  radius: 10
  center: point
    x: 10.2
    y: 13.5
center point x
```

### Wrapping in a structure

It's possible to create a structure containing already typed fields. Let's assume we already typed this:

```
x: 10.2
y: 13.5
```

To create a ```point``` structure out of that, write its name:

```
x: 10.2
y: 13.5
point
```

will give:

```
point
  x: 10.2
  y: 13.5
```

As you noticed, the syntax for accessing fields and creating structures is the same. Leonardo will check whether there exists a field with the name you have typed. If there is, it will give you the field. If there isn't, it will wrap it with a structure.

### Replacing

To replace what you've already typed with something else, use ```give``` name:

```
point
  x: 10.2
  y: 13.5
give: 12.5
  
```

will give:

```
12.5
```

### Casting

Leonardo is a strongly-typed language, which means that every value has its type. If no types were previously defined, the type of what you write is the value itself. It means that the type of:

```
true
```

is:

```
true
```

If you want to assign your value to some type, use ```as``` keyword.

```
true
as: choice: true false
```

The above value would still give you:

```
true
```

but the difference is, that its type would be:

```
choice: true false
```

### Name matching

If we have a value of ```choice``` type, we can name-match on that. The code below:

```
true
as: choice: true false
match
  true: give: false
  false: give: true
```

will give:

```
false
```

### Actions

Actions are like functions, they are just named differently. To define a function, provide its type and the thing it does with the value of that type:

```
action
  it: draw
  does: give: picture
```

Now, to execute this action, use ```do``` name:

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

The way actions work is, that when you ```do``` the action with a given value, it takes the value, joins it with the code in ```does```, and executes it. We used ```give``` to ignore the value passed to the action, and give you ```picture```. This is what would happen if we didn't use ```give```:

```
action
  it: draw
  does: picture
do: draw
```

would give:

```
draw
picture
```

You can think of the code after ```does``` as a continuation of the thing that was passed in.
