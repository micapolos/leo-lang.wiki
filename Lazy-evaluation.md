### Creating lazy values

```
lazy
  1
  plus: 2
```

gives unevaluated (lazy) value:

```
lazy
  1
  plus: 2
```

### Evaluation

Leonardo defers evaluation of lazy values until it's needed.

```
lazy
  1
  plus: 2
plus: 3
```

gives:

```
6
```

### Forcing lazy evaluation

```
lazy
  1
  plus: 2
force
```

gives:

```
3
```