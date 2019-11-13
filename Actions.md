### Actions

Actions are things which **do** things, and are usually described using verbs. To describe an action, we need to provide two things: the thing to be done, and the recipe describing how to do it.

Let's consider the following example:

```
action
  it: number increment
  does: the number plus: 1
```

The word ```action``` means that we are describing an action. The thing after ```it``` contains the thing to be done. To be precise, it describes the type of things that this action is designed for. In this particular case, it'll accept any number followed by the ```increment``` verb. Note, that ```number``` is a type which is defined by Leonardo, and contains all numbers, like: ```10.3```, ```-10``` and so on.

The thing after the ```does``` word is the recipe for the action. In this case it'll take the number and add ```1``` to it.

### Doing actions

Now, as we described an action, we can actually do it. To **do** the action, use ```do``` word followed by the thing which matches the description of the action. In our case, it needs to be a number followed by the ```increment``` verb:

```
action
  it: number increment
  does: plus: 1
do: 15 increment
```

After we write it, we should see the following:

```
16
```

### Remembering

Leonardo is capable of remembering things for us. We can ask Leonardo to remember the action, so when we type the thing to do at some later time, it'll automatically **do** it for us. To remember the action, type ```remember```:

```
action
  it: number increment
  does: plus: 1
remember
```

Now, when you type a thing which matches the remembered action, Leonardo will automatically do it for you:

```
15 increment
```

will give:

```
16
```

### Forgetting

To forget the action, use ```forget``` word:

```
action: number increment
forget
```

Note, that it's not necessary to give the full definition of the action. It's enough to provide the description only.