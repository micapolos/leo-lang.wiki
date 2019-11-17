Leonardo language defines how to communicate with Leonardo.

The syntax of the Leonardo language consists of three basic concepts: **scripts**, **sentences**, **words** and **letters**, and can be described as follows:
- a **script** consists of **sentences**, and may be empty (have no sentences),
- a **sentence** is a **word** followed by another **script**,
- a **word** consists of one or more **letters**,
- a letter is... just a letter from any alphabet. Note, that numbers are not letters.

The syntax of Leonardo defines how to write scripts. Let's define it by examples.

### Empty script

Empty script contains no sentences. Since it's empty, to looks like this:

```
```

### Simple sentence

A sentence which contains just a word looks like this:

```
color
```

### Complex sentence

A sentence which contains a word followed by another non-empty script can be written in two ways, depending on what the script is like. If the script after the word is simple, like contains just a single word or line, it can be written in one line, where the word is separated from the script by colon and a space:

```
color: red
```

```
ball: color: red
```

If the script after the word is more complex, like contains multiple sentences, it must be written in a new line and be indented using two spaces:

```
ball
  color: red
  size: large
```

To write even more complex, just increase the indentation:

```
toys
  ball
    color: red
    size: large
  doll
    skin: color: pink
    eyes: color: blue
```

### Single-word sentences

In general, each sentence in a script is written in a separate line. However, if a script consists of many single-word sentences, it can be written in two ways:

```
toys
ball
color
```

or in a single line, with words separated using spaces:

```
toys call color
```

### Special syntax

For practical reasons, Leonardo defines additional syntax for text and numbers. 

```
text: "Hello, world!"
numbers: 0 10 -20 1.5 3.1415926 
```
