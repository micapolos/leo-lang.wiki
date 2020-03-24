Leonardo recognizes `recursively` and `recurse` words to implement recursion.

```
"Please wait"
dots: 10
recursively: do
  given dots number
  equals: 0
  match
    true: given text
    false
      given text
      plus: "."
      dots
        given dots number
        minus: 1
      recurse
```

gives:

```
"Please wait.........."
```