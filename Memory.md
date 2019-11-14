Leonardo has memory, which can be used to remember things. It can remember things by **type**. Whenever you type anything, Leonardo check whether it remembers anything which matches the **type** of the thing you just typed. If it does, it'll replace the thing you typed with the remembered thing.

Leonardo is not limited to remembering things, it can also remember actions. The difference is, that instead of replacing your thing with the thing from the memory, it'll **do** the remember action on your thing.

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
