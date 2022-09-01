<sub>Keywords: `create`, `def`, `define`, `make`</sub>


To create a function, you will need to use one of the keywords, like the following example:
```
Define a function called &foo()
```

# Allowed names

Any name starting with an underscore (`_`) or a letter from the English alphabet is an acceptable name.

The name must be unique, and can't be the name of a predefined function.

## Invalid names

```
&:cookie: // Doesn't start with _ or a letter
&3d_printer // Doesn't start with _ or a letter
&000000000 // Doesn't start with _ or a letter
&💩💩💩💩 // No emojis
&iff // This function already exists
```

## Valid names

```
&THIS_IS_A_VALID_NAME
&_
&dump // The !FN["dump"] function is special
```


# Defining Arguments

<sub>Keywords: `(`, `arg`, `argument`, `args`, `arguments`, `param`, `params`, `parameter`, `parameters`</sub>				

A function can take a few arguments, being passed as variable names to the argument list.

## Examples

Both examples do the same thing.

```
Define a function called &foo with arguments $a, $b, $c.
Define &foo args ($a, $b, $c).
```



# Return values

<sub>Keywords: `return`, `send`, `pass`, `make`</sub>

Returns the value passed after the keyword, or `null`.

## Examples

Both examples do exactly the same.

```
Return the value null.
Pass.
```



# Function scope

When a function is declared with a scope, it will use that scope for it's body.

Inside this scope, you can't access local variables created outside that function.

You can read about it in ["Basic syntax • Scopes"](https://github.com/ismael-miguel/simply/wiki/Basic-syntax-%E2%80%A2-Scopes).


## Example

A simple function with a scope body.

```
Define a function called &foo with arguments $a, $b, $c.
Begin.
	Return the value "bar".
End.
```

A much terse function definition.

```
def &foo($a, $b, $c) {
	return "bar";
}
```


# Scope-less functions

These functions have read access to the scope where they were created.

You can read all values of the variables defined outside, but you can't edit them.<br>
Changing the value will work, as a temporary local variable is created, but it will be deleted and the previous value will be restored.

They will also automatically return the value of the next expression.


# Example

The output will be `bar` instead of the expected `cookie`.

```
Define the variable $foo set to the value "bar".

Define a function called &foo().
	Set $foo to the value "cookie".

Call the function &foo.

Show the value of $foo.
```

A much terser rewriting of the example above.

```
$foo = "bar";

def &foo($a, $b, $c)
	$foo = "cookie";

&foo();

echo $foo;
```



# Anonymous (lambda) functions

<sub>Keywords: `anon`, `anonymous`, `fn`, `lambda`</sub>

An anonymous function is a sub-set of a function, in the sense that it doesn't have any name.

Regardless, they are still functions and can be passed and executed normally.


## Example

Creates an anonymous function and simply displays `0`.

This is a scoped anonymous function, which means, it **doesn't have** access to the scope outside.

```
Show the result of calling the anonymous function()
Begin
	Return the value 0.
End.
```


## Arrow example

To rewrite in a much terser way, you can use the arrow operator.

This example is a scope-less anonymous function, which has access to the scope outside.

```
echo call fn()=>0;
```
