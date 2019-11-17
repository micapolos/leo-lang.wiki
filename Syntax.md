Leonardo syntax defines textual representation of the Leonardo language. 

In the basic form, each sentence in the script is represented as one or more lines of text. The word that starts the sentence is written in the first line, and the following script is written in the following lines, indented by two spaces.

Example:

```
toys
  ball
    color
      red
  doll
    skin
      color
        pink
    eyes
      color
        blue
```

In the example above, the entire script consists of one sentence starting with the word `toys`. The script after `toys` consists of two sentences, starting with words `balls` and `doll` respectively. The sentence starting with `ball` is followed by the script containing one sentence starting with `color`, which in turn contains script with a sentence with `red` word only. The same explanation applies to the remaining sentences in the script.

Let's look at another example:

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

The examples presented above may seem a little bit too verbose. Leonardo syntax defines a couple of additional rules which reduce the number of lines to write. First, sentences which start with a word followed by a script with one sentence can be collapsed into one line, where a word is separated from the script using with comma and space characters:

```
toys
  ball: color: red
  doll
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

For practical reasons, Leonardo defines additional syntax for text and numbers. Examples:

```
person
  name: "John Smith"
  age: 42
  children: "Susie" "Bruce" "Peter"
```

```
circle
  radius: 2
  center: point
    x: 10.2
    y: 13.5
```
