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

The script after the `recursively` keyword is applied to the script before the `recursively` keyword, and `recurse` repeats the execution recursively.

