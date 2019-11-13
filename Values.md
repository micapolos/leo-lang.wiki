### Field access

```
vector
  x: 10.2
  y: 13.5
x
```

gives:

```
x: 10.2
```

### Wrapping

```
x: 10.2
y: 13.5
vector
```

gives:

```
vector
  x: 10.2
  y: 13.5
```

### Deleting

```
vector
  x: 10.2
  y: 13.5
delete
```

gives:

```
```

### Casting

```
zero
as: choice: zero one
```

gives typed:

```
zero
```

### Matching

```
zero as: choice: zero one
match
  zero: one as: choice: zero one
  one: zero as: choice: one zero
```

### Actions

```
action
  it: draw
  does: drawn
```

### Doing actions

```
action
  it: draw
  does: drawing
do: draw
```

gives:

```
drawing
```
