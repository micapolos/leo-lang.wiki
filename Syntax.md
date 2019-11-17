Leonardo language defines how to communicate with Leonardo.

The syntax of the Leonardo language consists of four basic concepts: **script**, **sentence**, **word** and **letter**, and can be described as follows:
- a **script** consists of **sentences** and may be empty (have no sentences),
- a **sentence** is a **word** followed by another **script**,
- a **word** consists of one or more **letters**,
- a letter is... just a letter from any alphabet. Note, that numbers are not letters.

The syntax of Leonardo defines how to write scripts. Let's define it by examples.

### Empty script

Empty script contains no sentences. Since it's empty, it looks like this:

```
```

### Single word script

A script which contains a single sentence with a single word is written like this:

```
color
```

### Sentence

A sentence which contains a word followed by another non-empty script can be written in two ways, depending on what the script looks like. If the script after the word is simple, in example if it contains just a single word or line, can be written in one line, with word separated from the script using colon and space:

```
color: red
```

```
ball: color: red
```

If the script after the word is more complex, in example if it contains multiple sentences, it must be written in a new line using two spaces of indentation:

```
ball
  color: red
  size: large
```

### Complex scripts

If the structure of the script is more deeper, it requires using more indentation:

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

In general, each sentence in a script is written in a separate line. However, if a script consists of single-word sentences, instead of writing them in separate lines:

```
toys
ball
color
```

they can be written in just a single line, separating the words with spaces:

```
toys call color
```

### Special syntax

For practical reasons, Leonardo defines additional syntax for text and numbers. 

```
text: "Hello, world!"
numbers
  zero: 0
  positive: 10
  negative: -20
  floating: 3.1415926 
```
