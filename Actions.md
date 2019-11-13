### Actions

Actions are things which **do** things, and are usually described using verbs. To describe an action, we use ```action``` word, and provide the thing to be done, and the information on what to do to fulfill that action.

Let's consider the following example:

```
action
  it: number increment
  does: number plus: one
```

The word ```action``` means that we are describing an action. The thing after the word ```it``` contains the type of the things that the action is designed for. The word ```number``` is a type of all numbers, in example: ```10.2``` or ```-10```. The word ```increment``` describes what to do with the number.

The thing after ```does``` is a recipe which tells what the action will actually do.

```
action
  it: number increment
  does: plus: 1
do: 15 increment
```

will give:

```
15
plus: 1
```

### Remembering

Leonardo has its own memory and can remember the actions, so it can be done at later point in time. To remember the action, write the following:

```
remember: action
  it: number increment
  does: plus: 1
```

Alternatively, you can write the action first, and then write ```remember```:

```
action
  it: number increment
  does: plus: 1
remember
```

Now, when you type anything which matches the remembered action, Leonardo will automatically do the action for you:

```
15 increment
```

will give:

```
15
plus: 1
```

### And forgetting

To forget the action, write:

```
forget: action: number increment
```
