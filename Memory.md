Leonardo has memory which remember things. It remembers things by **types**. As you write, Leonardo will check whether it remembers anything which matches the **type** of the thing you just wrote. If it does, it'll replace the thing you wrote with the remembered thing.

Leonardo is not limited to remembering things, it can also remember actions. The difference is, that instead of replacing the things you write with things from the memory, it'll **do** the remembered actions.

### Remembering things

Let's remember what is my favorite color:

```
remember
  it: my favorite color
  gives: red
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

To remember actions, instead of using ```gives``` we use ```does```:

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
