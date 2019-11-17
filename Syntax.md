Leonardo syntax defines how to write scripts. In the simplest form, each sentence is written using one or more lines, depending how it looks. The word which starts the sentence is written in the first line, and the following script is written in the next lines, indented by two spaces.

Example:

```
toys
  ball
    color
      red
  first
    doll
      skin
        color
          pink
      eyes
        color
          blue
  second
    doll
      skin
        color
          pink
      eyes
        color
          blue
```

In the example above, the entire script consists of one sentence starting with word `toys`. The script after the `toys` word consists of three sentences, starting with words `balls`, `first` and `second` respectively. The sentence starting with `ball` is followed by the script containing one sentence starting with `color`, which in turn contains script with a sentence containing just the word `red`. The other two sentences contain similar structure.

Let's make another example:

```
colors
  red
  green
  blue
  yellow
  white
  black
numbers
  three
  five
  seven
```

Here, we have a script which contains two sentences. The first sentence starts with the word `colors` and is followed by a script containing six single-word sentences. The second sentence starts with the word `numbers` and is followed by a script with three sentences.

### Single-line scripts

The example presented above may seem a little bit too verbose. Fortunately, the syntax of Leonardo defines a couple of improvements to reduce the number of lines. First, scripts which contain just one sentence can be collapsed into one line, where a word is separated from the following script with comma and space:

```
toys
  ball: color: red
  first: doll
    skin: color: pink
    eyes: color: blue
  second: doll
    skin: color: pink
    eyes: color: blue
```

### Single-word sentences

The second improvement can be used for scripts which contains single-line sentences, like in the second example described above. Such sentences can be written in a single line, with words separated by spaces:

```
colors: red green blue yellow white black
numbers: three five seven
```

### Special syntax

For practical reasons, Leonardo defines additional syntax for text and numbers.

```
text: "Hello, world!"
numbers
  zero: 0
  positive: 10
  negative: -20
  floating point: 3.1415926 
```
