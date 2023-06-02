<sub>Keywords: `echo`, `print`, `out`, `output`, `show`, `display`, `write`, `tell`</sub>

To display or show anything, you can just say to show it, with plain English.

Multiple values may be separated by a comma (`,`).



# Example

```
Show the contents of the variable $foo.
Display the variable $foo.
echo "Hello, World!";
out ["Hello, World!", !EOL, "Goodbye!"];
```


<hr>


# Formatting the displayed values

<sub>Keywords: `echof`, `printf`, `outf`, `outputf`, `showf`, `displayf`, `writef`, `tellf`, `[...] format`, `[...] formatted`</sub>

A formatted string contains information on how to show certain values.<br>
The first value will be used as the format, and everything else will be used as arguments to the formatting.

## How does it work?

A format string contains placeholders that will be replaced with the values passed.<br>
The simplest placeholder will be `"{}"`, which displays a value as a string and moves on to handle the next value.

You can use an integer value to indicate the 0-index of the value to get.<br>
For example, `"{0}"` and `"{}"` will get the same value.

**Note**: When you use an index, the function won't automatically process the next value.<br>
For example, `"{0} {}"` will show the 0th element twice.


### Example

Each line will display `Hello, World!`.

```
Show the format string "{}" with the value "Hello, World!".
printf "{}", "Hello, World!";
```


<hr>


## Format options

You can pass options by appending them with `:`, and passing options to it.

### `s` - String

This is the default, but it accepts some options.

You can pass a number with the length of the value you want to pad, and a character/string to use to pad.

For example, if you want to pad to 40 characters, you can do E.g.: `"{:s40}"`, which will pad with spaces, or E.g.: `"{:s40'-'}"` which will pad with `-`  instead.

You can tell it to pad on the left by adding a `+` sign to the number (E.g.: `"{:s+40}"`) or pad on the right by adding a `-` sign (E.g.: `"{:s-40}"`).

If you want to pad with more than 1 character, you can pass a string instead (E.g.: `"{:s40\"=-\"}"`).<br>
If you pass multiple characters, it will take into account the size you requested and will add up to the number of characters you chose.<br>
For example, `printf "{:s40\"=-.-\"}" "hi"` will guarantee you get 40 characters in the output: `=-.-=-.-=-.-=-.-=-hi=-.-=-.-=-.-=-.-=-.-`.<hr>
However, if the value is longer than 40 characters, it won't be truncated.