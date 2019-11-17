The syntax of Leonardo makes it very easy to describe structures and to perform operations on them. For the purpose of this page, let's define a structure to be a sentence, where the starting word describes the name of the structure and the following script contains sentences with sub-structures.

Example:

```
circle
  radius: 2.5
  center: point
    x: 10.2
    y: 13.5
```

### Getting sub-structures

To access sub-structure, write a sentence with its name:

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

To access deeper sub-structures, write their names as separate sentences:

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

Because Leonardo syntax allows collapsing single-word sentences into single line, you can write:

```
circle
  radius: 2.5
  center: point
    x: 10.2
    y: 13.5
center point x
```

### Building structures

The same syntax can be used to build structure from sub-structures. If you write a sentence with a word which is not a name of any sub-structure, you'll get a new structure containing the sub-structures:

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

