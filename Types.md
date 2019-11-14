Every thing in Leonardo has its **type**. A type can be thought as a set of allowed values.

### Choice type

Simple choice:

```
choice: zero one
```

Complex choice:

```
choice
  circle: radius
  square: side
```

Impossible choice (no options):

```
choice
```

### Action type

```
action
  it: greet
  does: say: "How are you?"
```
