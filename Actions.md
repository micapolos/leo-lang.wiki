### Actions

Actions in Leonardo are things which **does** other things, and are usually described using verbs. To define an action, we need to describe the thing to **do**, and the recipe of **how** to do it.

Let's consider the following example:

```
action
  it: number increment
  does: the number plus: 1
```

The word ```action``` means that we are defining an action. The thing after ```it``` contains the thing to do. To be precise, it is the **type** of things that the action can do. In our case, our action will work for any number followed by the ```increment``` verb.

The thing after the ```does``` word is the recipe. In our case, it'll take the number and add ```1``` to it.

### Doing actions

After we described the action, we can actually **do** it. Use ```do``` word followed by the thing to do: we want to increment the number ```15```:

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

Let's dissect what actually happens there. The way actions work, is they join the thing to do with the recipe, which in our case will be:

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

First, we have ```15``` which is a number. Then, we have the ```increment``` verb. Then comes the word ```the```, so Leonardo will give us the following:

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
