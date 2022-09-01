# If Block

<sub>Keywords: `if`, `in case`</sub>

An IF block controls the flow the code will have when executing.<br>
If the expression that comes after results in a truthy value, the block of code after is executed.

In the absence of a scope, the first expression after the If block will be executed.


## Example

Will display `"$foo can't be null"` if it is `null`.

```
In case run &is_null($foo) then
	Display "$foo can't be null".
```

A much more terse example.

```
if run &is_null($foo) echo "$foo can't be null";
```



# Unless block

<sub>Keywords: `unless`</sub>

The Unless block does exactly the same as the If Block, except it executes the code when the condition is a falsy value.

In the absence of a scope, the first expression after the Unless block will be executed.


## Example

Will set `$foo` to `"bar"` if it is empty.

```
Unless run &is_null($foo) then
	Set $foo to the value "bar".
```

A much more terse example.

```
unless run &is_null($foo) $foo = "bar";
```



# Else block

<sub>Keywords: `else`, `otherwise`</sub>

Will execute when the condition wasn't met for the If and Unless blocks.

An If or Unless block can go right after the Else block.

Using an Else block without an If block before will cause a syntax error.


## Example

Will set `$foo` to `"bar"` if it is empty, otherwise, will set it to `"ABC"`.

```
Unless run &is_null($foo) then
	Set $foo to the value "bar".
Otherwise set $foo to the value "ABC".
```

A much more terse example.

```
unless run &is_null($foo) $foo = "bar"; else $foo = "ABC";
```



# ⚠️ Dangling else

While it isn't required to open a new scope, it is strongly recommended.

Doing so avoids the [dangling else](https://en.wikipedia.org/wiki/Dangling_else) issue.


## Example

Take close attention to the following example.

```
Set $result to the value from calling &rand(0, 10).

If $result then
	If call &is_odd($result) then
		Display "You get a 🍪".
Else
	Display "No 🍪 for you".
```

It looks like it will display `No 🍪 for you` when `$result` is `0`.

With proper indentation for the code, we can see what's truly written:

```
Set $result to the value from calling &rand(0, 10).

If $result then
	If call &is_odd($result) then
		Display "You get a 🍪".
	Else
		Display "No 🍪 for you".
```

What we see is that nothing will be shown if there's `0` in `$result`.<br>
Instead, if `&is_odd($result)` returns `false`, it will display `No 🍪 for you`.

This shows that the else was just "dangling", causing confusion to who reads the code.


## How to prevent it?

The simple solution is to use proper indentation and add a scope.

```
Set $result to the value from calling &rand(0, 10).

If $result then
Begin.
	If call &is_odd($result) then
		Display "You get a 🍪".
	Else
		Display "No 🍪 for you".
End.
```

This way, it is clear where the Else belongs, even when the indentation is wonky.