These functions are special and only available in the `!FN` or `!ENV` constants.

These functions require that you explicitly call them.

You can define new functions with these names.



# `!FN["dump"]`

Dumps the contents passed, into the output.

## Example

```
Call the function !FN["dump"](!EOL).
```



# `!FN["format"]`

Applies a format string, returning the result.

This applies the format specifications of the [PHP function `sprintf()`](https://www.php.net/manual/en/function.sprintf.php).

## Example

Should output `Hello, World!`.

```
Show the result of calling the function !FN["format"]("%s, %s!", "Hello", "World").
```



# `!FN["write"]`

Writes all the values into the output, just like the `Echo` keyword.

## Example

Should output `Hello there!`.

```
Call the function !FN["write"]("Hello there!").
```



# `!FN["writeln"]`

Does the same as `!FN["write"]`, however, displays a newline at the end.

## Example

Should output `Hello there!`, but with a newline below.

```
Call the function !FN["writeln"]("Hello there!").
```
