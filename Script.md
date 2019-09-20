Everything in Leonardo is represented as a `script`, which consists of `lines`. Each line starts with a `word`, followed by another `script`. A word consists of letters only: numbers or mathematical symbols are not allowed.

There exist many possible text representations of a `script`. Leonardo comes built-in with one that uses colons, spaces and 2-space indentations.

Empty script:

```
```

Script consisting of a single line with a word:

```
nothing
```

Single-line script containing word followed by another script. If the another script consists of a single line, it can be separated using colon and space:

```
bit: zero
```

If the another script consisting of multiple lines, it's written in another line using indentation:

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

Script consisting of lines which contain words only:

```
circle
center
point
x
```

The same script can be represented using more compact notation, where words are separated with spaces:

```
circle center point x
```

Example mathematical expressions:

```
two plus: two
times: three
divided by: five minus: one
```
