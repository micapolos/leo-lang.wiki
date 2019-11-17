### Remembering things

Leonardo can be taught to remember things. It works like a dictionary, where you can associate anything with anything.

Let's ask Leonardo to remember something:

```
remember
  my favorite color
  is: red
```

What we just did, is we taught Leonardo that `my favorite color` is `red`. Now, whenever we write:

```
my favorite color
```

Leonardo will give us:

```
red
```

At any moment you can change your mind, and write this:

```
remember
  my favorite color
  is: blue
```

Leonardo will forget the previous thing and remember the new one. If we write:

```
my favorite color
```

we'll get:

```
blue
```

### Remembering actions

To remember actions, we use a word ```does```:

```
remember
  number increment
  does: the number plus: 1
```

Now:

```
15 increment
```

will give:

```
16
```

### Forgetting things

You can make Leonardo forget things, just write ```forget``` with a thing to forget:

```
forget: my favorite color
```
