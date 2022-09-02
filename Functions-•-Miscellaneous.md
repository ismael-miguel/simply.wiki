These functions don't have a single category that defines them.

They perform varied functions.



# `&call($name)`

Calls the function from the name.<br>
Takes any amount the arguments, after the `$name`.<br>
Does NOT work for functions created in the code.


## Arguments

- `$name` - String with the function name.


## Example

Will display `helloworld`.

```
Show the result of calling &call("hello_world", 0b11111).
```



# `&call_array($name, $arguments)`

Calls the function from the name.<br>
Takes a single array with all the arguments.<br>
Does NOT work for functions created in the code.


## Arguments

- `$name` - String with the function name.
- `$arguments` - Array with the arguments.


## Example

Will display `helloworld`.

```
Show the result of calling &call_array("hello_world", [0b11111]).
```



# `&doc($value, $no_header)`

Returns the documentation string for a function, if it exists, otherwise returns `null`.

If the `$value` is a function, and `$no_header` isn't true, it will show an header like `Documentation for <func>:` with a newline.


## Arguments

- `$value` - Any value to get the document string from.
- `$no_header` - Defines if it is to show or not the header.


## Example

Will display the document string for `&doc`.

```
Show the result of calling &doc(&doc).
```



# `&empty($value)`

Checks if the `$value` is empty.

Empty values are `null`, empty strings (`""`), empty characters (`''`) and empty arrays (`[]`).


## Arguments

- `$value` - The value to check.


## Example

Will display `Yup, it is empty!`.

```
If call &empty(null) then
Begin.
	Show the value "Yup, it is empty!".
End.
```



# `&func_exists($name)`

Checks if the function name exists.

Does **NOT** work for functions created in the code.<br>
Alternatively, check if the function is `null`.


## Arguments

- `$name` - The name of the function to check.


## Example

Will display `Yup, that name can't be used!`, because `"func_exists"` is the name of a function that exists.

```
If call &func_exists("func_exists") then
Begin.
	Show the value "Yup, that name can't be used!".
End.
```



# `&iff($condition, $true_value, $false_value)`

If the `$condition` is `true`, returns `$true_value`, otherwise returns `$false_value`.


## Arguments

- `$condition` - The condition to check.
- `$true_value` - The value to return, if the `$condition` is `true`.
- `$false_value` - The value to return, if the `$condition` is `false`.


## Example

Will display `Yup, it's true!`.

```
Show the result of calling &iff(true, "Yup, it's true!", "No, it's false...").
```
