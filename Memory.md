Leonardo has a memory which can remember things and actions. It works like a dictionary, but instead of words it uses **types**, and the definitions are **things** (or **actions**). Whenever you write a new thing, Leonardo will look into its memory to find a definition which matches the **type** of the thing you wrote. If it finds, it'll **give** you the remembered thing, or **do** the remembered action.

### Remembering things

Let's ask Leonardo to remember something:

```
remember
  it: my favorite color
  is: red
```

Now, when we write:

```
my favorite color
```

Leonardo will give:

```
red
```

Of course, like every human being, we can change our mind after some time. We can write this:

```
remember
  it: my favorite color
  is: blue
```

Now, Leonardo will forget the previous thing and remember the new one. If we now write:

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
  it: number increment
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

To ask Leonardo to forget remembered thing or action, write ```forget``` word with a **type** to forget:

```
forget: my favorite color
```
