Every thing in Leonardo has a **type**. A type can be thought as a set of allowed values.

### Choice type

Simple choice:

```
choice
  case zero
  case one
```

Complex choice:

```
choice
  case circle radius
  case square side
```

Impossible choice (no options):

```
choice
```

### Action type

```
action
  draw
  doing drawing
```
