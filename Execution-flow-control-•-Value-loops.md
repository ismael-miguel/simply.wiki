These loops work over values, instead of working based on conditions.

# For loop

<sub>Keywords: `for`, `loop from`</sub>

A for loop will run a set number of times, assigning a new value to a specified variable.<br>
In the absence of a scope opening, the first expression after the for loop will be executed.


## Acceptable signatures

There are a few acceptable signatures for the for loop.

The variable can either the a global variable or a local variable.<br>
All values can be any statement which produces an integer.<br>
In case the values are the result of function calls, the function will be executed **ONCE** before the loop.

### for `$var` from `<value>` to `<value>` [step `<value>`]

The step value is optional, and is the only signature where the step is accepted.

### for `$var` in `<value>`..`<value>`

This is the most terse loop.

It uses the range operator for this.

### loop from `<value>` to `<value>` as `$var`

This changes the position of the variable, and now it is at the end.


## Example				

Displays all even values, from 0 to 10, in a new line.

```
For $i from 0 to 10 step 2.
Begin.
	Display the value of $i then show !EOL.
End.
```

A slightly terse version.

```
for $i from 0 to 10 step 2 {
	echo $1, !EOL;
}
```



# Foreach loop

<sub>Keywords: `each`, `foreach`, `loop through`</sub>

A foreach loop will go through all values in an array, and assign the key and value to a variable.<br>
In the absence of a scope opening, the first expression after the for loop will be executed.


## Acceptable signatures

There are a few acceptable signatures for the foreach loop.

The variable can either the a global variable or a local variable.<br>
All values can be any statement which produces an integer.<br>
In case the values are the result of function calls, the function will be executed **ONCE** before the loop.


### foreach `$value` in `<array>`

This is the most terse signature, however, it doesn't let you set the key to a variable.

Contrary to other signatures, the variable that receives the values is at the beginning.

### foreach `<array>` as \[value] `$value` \[\[key\] `$key`\]</b>

The key is optional.

It is the most verbose signature.


### foreach `<array>` as `$value` => `$key`

The key is **required**.

Uses the arrow to specify the variable that will receive the key.


## Example

Displays all even values, from 0 to 10, in a new line.

```
Loop through [0, 2, 4, 6, 8, 10] as value $value
Begin.
	Display the $value then show !EOL.
End.
```

A terse version of the code.

```
each $i in [0, 2, 4, 6, 8, 10] {
	echo $i, !EOL;
}
```



# The `$loop` variable

This variable will automatically be created for each loop.

All the keys and values in the `$loop` variable.
				

## `$loop["first"]`

Will be `true` if it is the **first** iteration.

Otherwise, it will be `false`.


## `$loop["last"]`

Will be `true` if it is the **last** iteration.

Otherwise, it will be `false`.


## `$loop["index"]`

Contains the current index.<br>
This value goes from `0` until `length-1`.


## `$loop["key"]`

Contains the current key.<br>
It will have the same value as the `$key` variable.

For foreach loops, this value may be different than the index.


## `$loop["value"]`

Contains the current value for the iteration.


## `$loop["length"]`

Contains the number of iteration that could occur.
