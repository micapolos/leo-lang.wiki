### Lazy values

Lazy value is not evaluated immediately, but only when needed.

```
lazy
  1
  plus: 2
```

gives:

```
lazy
  1
  plus: 2
```

### Evaluation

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