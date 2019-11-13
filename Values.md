### Plain values

```
zero
```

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

### Field access

Append the name of the field:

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

Access deeper:

```
circle
  radius: 10
  center: point
    x: 10.2
    y: 13.5
center point x
```

gives:

```
x: 10.2
```

### Making

Append a name which is not a field:

```
x: 10.2
y: 13.5
point
```

gives:

```
point
  x: 10.2
  y: 13.5
```

### Replacing

```
point
  x: 10.2
  y: 13.5
replace with: 12.5
  
```

gives:

```
12.5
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

The thing in `does` is appended to the actual thing passed in `it`:


```
action
  it: two increment
  does: plus: one
```

gives:

```
two increment
plus: one
```

To ignore the input thing, use `replace with`:

```
action
  it: two plus: two
  does: replace with: four
do: two plus: two
```

gives:

```
four
```
