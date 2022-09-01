There are a few data types, and they are easy to distinguish:

# `null`

This data type simply means that there is no value.<br>
This data type only has 1 value: `null`.




# Boolean

This is the data type expected for binary expressions.<br>
It only has 2 values: `true` and `false`.




# Character

A Character is a single letter, number or space.<br>
It is defined by having any character between single quotes (`'`).

## Examples
Any character or escape sequence is supported.

```
'A' '\n' '9' ''
```

## Invalid example
Anything longer than a single character is invalid.

```
'Foobar'
```

This is a syntax error, and the compilation of the code will stop.



# String

A string is a set of characters.<br>
It is defined by having any number of character between double quotes (`"`).

Individual characters can be accessed, like an array.<br>
This will be explained below.

## Examples
Contrary to a character, strings can have any length.

```
"Hello, World!"
```

Strings also support new lines.

```
"A string
that spans
multiple
lines!!!"
```

## Heredocs

Alternatively, there's also heredocs.<br>
An heredoc starts with `<<<`, then a word and a newline.<br>
It is terminated by repeating that word, with the exact spelling and capitalization, on a new line.<br>
The same word can be used multiple times, and can be surrounded by quotes as well.<br>
You can read more on [https://en.wikipedia.org/wiki/Here_document](https://en.wikipedia.org/wiki/Here_document).

### Example
Should show `This is a heredoc`.

```
Echo <<<WORD
This is a heredoc
WORD;
```



# Number

This represents any number between `-9007199254740991` and `9007199254740991`.<br>
It can be positive numbers, negative numbers and have decimal points.<br>
The numbers can be represented in hexadecimal (preceeded by `0x`), binary (preceeded by `0b`) and scientific notation.

## Examples

- Floating point - `42.0`
- Hexadecimal - `0xFF`
- Integer - `-69`
- Scientific notation - `1e5`
- Binary with floating point - `0b1000101.110100100`

## Special values

There are 2 special number values: `NaN` and `Infinity`.<br>
`Infinity` represents a value that is too large or too small.<br>
`NaN` means "Not a Number", which can be the result of some mathematical operations, like dividing `123` by `"abc"`.



# Array

An array is like a container for all other data types.<br>
It is defined by opening a square bracket (`[`), putting multiple values inside (separated by comma `,`) and then closing with another square bracket (`]`).<br>
You can even put variables and constants into the array.

## Example

```
[null, true, false, 'A', "Hello, World!", 42.0, 0xFF, -69, 1e5]
```

## Accessing array values

To access an Array value, you can simply open and close square brackets after the variable or constant.<br>
That value, between square brackets is known as the key.

The key can be a string, a character, a number, a variable or a constant.

Alternatively, you can use the much terse syntax with `->` or `::`, that only allows you to use words and letters for the keys.

### Example

All the lines below do exactly the same thing.

```
$foo["bar"]
$foo->bar
$foo::bar
```

You can also chain keys, to access values deeper in the array.

```
$foo->bar->faz->fizz->buzz->cookie
$never["gonna"]["give"]["you"]["up"]
```


# Function

A function is, basically, a named block of code that can be executed later.

They are distinguished by starting with `&` and then a name.

These can also be given to variables as well.

## Example
The execution of functions will be discussed later on.

```
Echo &doc(&doc).
```

## Anonymous (lambda) functions
<sub>Keywords: `anon`, `anonymous`, `fn`, `lambda`</sub>

An anonymous function is a sub-set of a function, in the sense that it doesn't have any name.

Regardless, they are still functions and can be passed and executed normally.

### Example

```
Show the result of calling the anonymous function()
Begin
 Return the value 0.
End.
```
