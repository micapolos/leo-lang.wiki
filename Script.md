Everything in Leonardo is represented as a `script`, which consists of `lines`. Each line starts with a `word`, followed by another `script`.

Empty script:

```
```

Script consisting of a single line with a word:

```
nothing
```

Script consisting of a single line:

```
bit: zero
```

Script consisting of two lines:

```
x: zero
y: one
```

Script consisting of a single line, with word followed by a two-line script:

```
point
  x: zero
  y: one
```

More complex script:

```
circle
  radius: three
  center: point
    x: one
    y: three
```

