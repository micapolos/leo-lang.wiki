The syntax of Leonardo makes it very easy to describe structures and to perform operations on structures. For the purpose of this page, let's assume that a structure is a sentence, where the starting word describes the name of the structure and the script following the word contains sentences with sub-structures.

Let's describe a little structure:

```
circle
  radius: 2.5
  center: point
    x: 10.2
    y: 13.5
```

### Getting sub-structures

To access a sub-structure, write a sentence containing a word with its name:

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

To access deeper sub-structures, write separate sentence per each name:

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

In fact, thanks to the special syntax for single-word sentences, you can access deeper structures in one line:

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

Using the same syntax, you can build larger structures from smaller structures. If you write a sentence with a word which is not a name of any sub-structure, you'll build a new structure containing the old one:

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

You can also change several sub-structures in one go, at any depth level:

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

It's possible to update a sub-structure by doing an action on it. In this example, we'll do some math:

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

