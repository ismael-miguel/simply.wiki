These functions don't have a single category that defines them.

They perform varied functions.



# `&call($name)`

Calls the function from the name.<br>
Takes any amount the arguments, after the `$name`.<br>
Does NOT work for functions created in the code.


## Arguments

- `$name` - String with the function name.


## Returns

- Any value, or `null`.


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


## Returns

- Any value, or `null`.


## Example

Will display `helloworld`.

```
Show the result of calling &call_array("hello_world", [0b11111]).
```



# `&doc($value, $no_header)`

Returns the documentation string for a function, if it exists, otherwise returns `null`.

If the `$value` is a function, and `$no_header` isn't true, it will show an header like `Documentation for <func>:` with a newline.

This works by checking if there's a `__doc__` attribute, with an array or a string.<br>
The function automatically adds periods (when appropriate) and newlines.


## Arguments

- `$value` - Any value to get the document string from.
- `$no_header` - Defines if it is to show or not the header.


## Returns

- `string` - The documentation string for the `$value`.
- `null` - If there's no documentation string available.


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

## Returns

- `boolean` - `true` if the `$value` is empty, `false` otherwise.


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


## Returns

- `boolean` - `true` if the `$name` exists, `false` otherwise.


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


## Returns

- `$true_value` - if the `$condition` is `true`.
- `$false_value` - if the `$condition` is `false`.


## Example

Will display `Yup, it's true!`.

```
Show the result of calling &iff(true, "Yup, it's true!", "No, it's false...").
```



# `&json_decode($string)`

Parses the `$string` as JSON, returning the resulting value.


## Arguments

- `$string` - The JSON string.


## Returns

- Any value that was parsed.


## Example

The `$array` will be set to `[1, 2, 3, 4, 5]`.

```
Set $array to the result of calling &json_decode("[1, 2, 3, 4, 5]").
```



# `&json_encode($value, $spaces)`

Turns the `$value` into a JSON string.

Optionally, accepts a value into the `$spaces` argument, which will be used to indent the resulting JSON.


## Arguments

- `$value` - The value to encode.
- `$spaces` - It accepts the following values:
    - A `number` between `0` and `10`, which will be used as the number of spaces.
	- A `character`, which will be used as the character to indent.
	- A `string`, in which the first 10 characters will be used as the characters to indent.


## Returns

- The encoded `string`.


## Example

Will display `[1, 2, 3, 4, 5]`.

```
Show the result of calling &json_encode([1, 2, 3, 4, 5]).
```



# `&len($value)`

Calculates the number of elements in `$value`.


## Arguments

- `$value` - The value to get the length of.


## Returns

- `0` or `1` - If `$value` is a `character`.
- A positive `number`, for `array` and `string`.
- `null` - If `$value` isn't a supported type.


## Example

Will display `5`.

```
Show the result of calling &len([1, 2, 3, 4, 5]).
```



# `&random_bytes($length, $use_crypto)`

Generates an `array` of size `$length` (from `1` to `65536`), filled with random bytes.

If `$use_crypto` is set to `true`, then the function will attempt to use a crypto API.


## Arguments

- `$length` - The length, from `1` to `65536`.
- `$use_crypto` - A `boolean` to indicate to use the a crypto API.


## Returns

- `null` - If `$length` is invalid or `$use_crypto` is set and there isn't an available crypto API.
- `array` - Containing all the bytes requested.


## Example

The variable `$array` should have a random array with 10 random bytes, E.g.: `[167, 147, 44, 106, 206, 150, 92, 195, 251, 89]`.

```
Set $array to the result of calling &random_bytes(10).
```
