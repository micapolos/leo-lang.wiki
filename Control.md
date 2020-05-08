### `give`

All sentences before the `give` keyword are available inside the script after the `give` keyword by their words.

```
x 10
y 20
give
  x.number
  plus y.number
```

gives:

```
30
```

### `recursively` and `recurse`

The script after the `recursively` keyword is applied to the script before the `recursively` keyword, and each occurrence of `recurse` inside `recursively` script re-applies it to currently evaluated script.

The script below calculates factorial of `6`, which is `1 * 2 * 3 * 4 * 5 * 6`.

```
6
recursively give
  number
  equals: 1
  match
    case true 1
    case false
      number
      minus 1
      recurse
      times number
```

gives:

```
720
```

