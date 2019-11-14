Leonardo has memory which remember things. It remembers things by **types**. As you write, Leonardo will check whether it remembers anything which matches the **type** of the thing you just wrote. If it does, it'll replace the thing you wrote with the remembered thing.

Leonardo is not limited to remembering things, it can also remember actions. The difference is, that instead of replacing the things you write with things from the memory, it'll **do** the remembered actions.

### Remembering things

There are two ways to remember things: 
1. write the thing first, and then ask Leonardo to remember it as some **type**,
2. write the **type** first, and give the thing to remember.

Let's do it the first way:

```
circle
  radius: 10
  center: point
    x: 10.2
    y: 13.5
remember as: my circle
```

Now, whenever we type ```my circle```, Leonardo will replace it with the thing remembered in its memory:

```
my circle
```

will give:

```
circle
  radius: 10
  center: point
    x: 10.2
    y: 13.5
```

Now, let's do the same the second way:

```
remember
  it: my circle
  gives: circle
    radius: 10
    center: point
      x: 10.2
      y: 13.5
```

### Remembering actions

TODO

### Forgetting things

To make Leonardo forget previously remembered thing, write ```forget``` word followed by the **type** to forget:

```
forget: my circle
```
