You can control if a loop continues to the next iteration, or completely stops executing.

# Continue

<sub>Keywords: `continue`</sub>

This statement will tell the loop to go to the next iteration.


## Example

This will skip over all the even numbers.

It will only display `1`, `3` and `5`.

```
Foreach $number in [1, 2, 3, 4, 5] {
	If call &is_even($number) then {
		Continue.
	}
	
	Show $number.
}
```



# Break

<sub>Keywords: `break`</sub>

This statement will break out of the loop.<br>
There won't be any new iterations after this statement is executed.


## Example

This will stop iterating at any even number.

It will only display `1`.

```
Foreach $number in [1, 2, 3, 4, 5] {
	If call &is_even($number) then {
		Break.
	}
	
	Show $number.
}
```