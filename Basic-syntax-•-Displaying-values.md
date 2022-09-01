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



# Formatting the displayed values

<sub>Keywords: `echof`, `printf`, `outf`, `outputf`, `showf`, `displayf`, `writef`, `tellf`, `[...] format`, `[...] formatted`</sub>

A formatted string contains information on how to show certain values.<br>
The first value will be used as the format, and everything else will be used as arguments to the formatting.

You can read about the formatting options in the [PHP `sprintf()` function](https://www.php.net/manual/en/function.sprintf.php) documentation.<br>
An implementation of this function is used to format the data.


## Example

Each line will display `Hello, World!`.

```
Show the format string "%s" with the values "Hello, World!".
printf "%s", "Hello, World!";
```

**Note:** while you can use any data type for the format, strings are always recommended.
