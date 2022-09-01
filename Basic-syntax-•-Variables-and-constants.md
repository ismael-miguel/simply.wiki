This page explains how to define and use variables and constants.

A variable or constant is just where you store data.<br>
This can then be used in calculations and show on screen.



# Basic syntax

Variables and constants can be defined by just writing it in plain English.

Here are a few examples:<br>
```
Define the variable $foo
Create a variable called $foo
Define $foo
```


			
# Local Variables

A local variable is defined by starting with `$`, followed by letters and numbers and underscore (E.g.: `$foo`).

Local variables are only available in the same scope, and can only be accessed by specific functions.

This will be discussed later on.



# Global variables
					
Global variables work the same way, but are accessible anywhere.

A global variable is defined by starting with `%` followed by letters and numbers and underscore (E.g.: `%foo`).

## ⚠️ Important

Global variables can be changed anywhere in the program. It is a good practice to avoid them.



# Constants

Similarly to global variables, constants are accessible anywhere in the program.

A constant is defined by starting with `!` and end with capital letters and numbers (E.g.: `!ENV`).

The name of the constant **MUST** always be in **CAPITALS**.

Once a constant is created, you **can't** change the value.<br>
Trying to change the value of a constant will give you a syntax error.


# Pre-existing Constants

There are a few constants that are defined already for you.


## `!ENV`

Environment functions and information, including the version number.


### `!ENV["version"]`

Contains the current version of the parser and compiler, as a floating point number.

**Example value:** `0.11`


### `!ENV["EOL"]` or `!ENV["eol"]`

Environment newline.

**Value:** `'\n'` or `"\r\n"`


## `!EOL`

Environment newline.

**Value:** `'\n'` or `"\r\n"`


## `!ABC`

English alphabet, from uppercase to lowercase, from A to z.

**Value:** `"ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz"`


## `!ABCL`

English alphabet, lowercase only, from a to z.

**Value:** `"abcdefghijklmnopqrstuvwxyz"`


## `!ABCU`

English alphabet, lowercase only, from A to Z.

**Value:** `"ABCDEFGHIJKLMNOPQRSTUVWXYZ"`


## `!DIGITS` or `!NUMS`</td>

[Arabic numerals](https://en.wikipedia.org/wiki/Arabic_numerals), from 0 to 9.

**Value:** `"0123456789"`


## `!HEX`

[Hexadecimal digits](https://en.wikipedia.org/wiki/Hexadecimal), uppercase and lowercase, from 0 to f.

**Value:** `"0123456789ABCDEFabcdef"`


## `!HEXU`

[Hexadecimal digits](https://en.wikipedia.org/wiki/Hexadecimal), uppercase only, from 0 to F.

**Value:** `"0123456789ABCDEF"`


## `!HEXL`

[Hexadecimal digits](https://en.wikipedia.org/wiki/Hexadecimal), lowercase only, from 0 to f.

**Value:** `"0123456789abcdef"`


## `!PRINTABLE`

[All printable ASCII characters.](https://en.wikipedia.org/wiki/ASCII#Printable_characters)

``" !\"#$%&\'()*+,-./0123456789:;&lt;=&gt;?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[\\]^_`abcdefghijklmnopqrstuvwxyz{|}~"``


## `!FN`

Contains all the functions of the language.

The list of functions is available later on.