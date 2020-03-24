### `do` and `given`

The script before the `do` keyword is bound as `given` inside the script after the `do` keyword.

```
first: name: "John"
last: name: "Wayne"
do: full: name
  given first name text
  plus " "
  plus: given last name text
```

gives:

```
full: name: "John Wayne"
```

### `recursively` and `recurse`

The script after the `recursively` keyword is applied to the script before the `recursively` keyword, and each occurrence of `recurse` inside `recursively` script re-applies it to currently evaluated script.

The script below calculates factorial of `6`, which is `1 * 2 * 3 * 4 * 5 * 6`.

```
6
recursively: do
  given number
  equals: 1
  match
    true: 1
    false
      given number
      minus: 1
      recurse
      times: given number
```

gives:

```
720
```

