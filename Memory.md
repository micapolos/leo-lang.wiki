Leonardo has a memory which can remember things and actions by **types**. It works like a dictionary, where **types** are words, and **things** (or actions) are the definitions. Whenever you write a new thing, Leonardo will check that dictionary to look for a definition for the **type** of the thing you wrote. If it does, it'll **give** you the remembered thing, or will **do** the remembered action.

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
