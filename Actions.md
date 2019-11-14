### Actions

Actions in Leonardo are things which **does** other things, and are usually described using verbs. To define an action, we need to provide two things: the thing to be done, and the recipe of how to do it.

Let's consider the following example:

```
action
  it: number increment
  does: the number plus: 1
```

The word ```action``` means that we are defining an action. The thing after ```it``` contains the thing to be done. To be precise, it describes the **type** of things that this action is suitable for. In this particular case, our action will work for any number followed by the ```increment``` verb. Note, that ```number``` is a type of all numbers in Leonardo, like: ```10.3```, ```-10``` and so on.

The thing after the ```does``` word is the recipe for the action. In our case, it'll take the number and add ```1``` to it.

### Doing actions

After we defined the action, we can actually **do** it. Use ```do``` word followed by the thing which matches the description of the action. In our case, it needs to be a number followed by the ```increment``` verb:

```
action
  it: number increment
  does: plus: 1
do: 15 increment
```

After we typed that, we should see the following result:

```
16
```

Let's dissect what actually happens there. Actions work by joining the thing to do with the recipe. In our case, it would be:

```
15 increment
the number plus: one
```

Let's analyze it word by word. To make things a bit simpler to understand, let's write the same things using separate lines:

```
15
increment
the
number
plus: one
```

First, we have ```15``` which is a number. Then, we have the ```increment``` verb. These two words match the description of our action, so we are good so far.

Then comes the word ```the```. Leonardo will build the following structure:

```
the
  15
  increment
```

Then, we have a word ```number```. Since ```15``` matches that word, Leonardo picks it and we get:

```
15
```

Then we have ```plus: 1```:

```
15
plus: 1
```

Since Leonardo already knows how to do simple math, it does the calculation for us, so we finally get:

```
16
```

### Remembering actions

We can ask Leonardo to remember the action for us. The next time we type anything thing which matches the description of the action, Leonardo will automatically **do** the matching action for us. To remember the action, use ```remember``` verb:

```
action
  it: number increment
  does: plus: 1
remember
```

Now, whenever we type a number followed by ```increment``` verb, Leonardo will do the action for us.

```
15 increment
```

will give:

```
16
```

It will work in any place:

```
circle
  radius: 12 increment
  center: point
    x: 10 increment
    y: 15 increment increment increment
```

will give:

```
circle
  radius: 13
  center: point
    x: 11
    y: 18
```

### Forgetting actions

To forget previously remembered action, use ```forget``` word:

```
action: number increment
forget
```

Note, that it's not necessary to give the full definition of the action. It's enough to provide just the description.