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

### Remembering actions

To remember actions, instead of using ```is``` we use ```does```:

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

To make Leonardo forget previously remembered thing or action, write ```forget``` word followed by the thing to forget:

```
forget: my favorite color
```
