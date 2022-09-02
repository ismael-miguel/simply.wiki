These loops execute based on a condition.

That condition indicates if the loop should stop or continue.



# While loop

<sub>Keywords: `while`</sub>

Keeps iterating while the condition is `true`.

It executes 0 or more times.


## Example

This will keep showing `Still wasn't this time`, in a new line, until the `&rand` function returns `0`.

```
While call &rand(0, 10)
Begin.
	Show "Still wasn't this time" then show !EOL.
End.
```

A more terse version.

```
while call &rand(0, 10) {
	echo "Still wasn't this time", !EOL;
}
```



# Until loop

<sub>Keywords: `until`</sub>

Keeps iterating until the condition is `true`.<br>
It only iterates while the condition is `false`.

It executes 0 or more times.


## Example

This will keep showing `Still wasn't this time`, in a new line, until the `&rand` function returns `1`.

```
Until call &rand(0, 1)
Begin.
	Show "Still wasn't this time" then show !EOL.
End.
```

A more terse version.

```
until call &rand(0, 1) {
	echo "Still wasn't this time", !EOL;
}
```



# Do ... loop

<sub>Keywords: `do`, `loop`</sub>

This loop has the decision making at the bottom, instead of the top.

It executes 1 or more times.


## Example

This will keep showing `Still wasn't this time`, in a new line, until the `&rand` function returns `1`.

However, it shows the message once, before checking if it iterates or not.

Both `while` and `until` can be used at the bottom.

```
Loop
Begin.
	Show "Still wasn't this time" then show !EOL.
End.
While call &rand(0, 10).
```

A more terse version.

```
do {
	echo "Still wasn't this time", !EOL;
} while call &rand(0, 10);
```
