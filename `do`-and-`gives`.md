### `do` and `given`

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

