The syntax of Leonardo makes it very easy to describe things which have a structure, and to perform operations on structures. For the purpose of this page, let's assume that structure is just a sentence, where the starting word describes the name of the structure, and the script following the word contains sentences with sub-structures.

For the purpose of this page, let's describe a little structure:

```
circle
  radius: 2.5
  center: point
    x: 10.2
    y: 13.5
```

### Getting sub-structures

To access a sub-structure, write a word containing its name:

```
circle
  radius: 2.5
  center: point
    x: 10.2
    y: 13.5
center
```

will give:

```
center: point
  x: 10.2
  y: 13.5
```

To access deeper structures, write their names in separate lines:

```
circle
  radius: 2.5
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

In fact, thanks to the special syntax for single-line sentences, you can access deeper structures in one line:

```
circle
  radius: 2.5
  center: point
    x: 10.2
    y: 13.5
center point x
```

will also give:

```
x: 10.2
```

### Building structures

Using the same syntax, you can build larger structures from smaller structures. If you write a word which is not a name of a sub-structure, you'll build a new structure containing the old one:

```
point
  x: 10.2
  y: 13.5
center
```

will give:

```
center: point
  x: 10.2
  y: 13.5
```

### Setting things

You can change a sub-structure using the word ```set```:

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

You can change several sub-structures in one go, on any depth level inside the structure:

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

### Updating structures

You can update sub-structures by doing actions on previous sub-structure. In this example, we'll do some math operations:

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

To fully understand the example above, read the page about [[Actions]].

