Lists all the values available in the `!REGEX` module.



# `version` property

Contains the current module version, as a string.

Current version is `"1.0"`.



# `create($regex, $flags)` method

Returns a regex object or an error object.

In case there's a syntax error, an error object will be returned, with the `error` property set to `true`.


## Example of success

This returns a [Regex object](https://github.com/ismael-miguel/simply/wiki/Modules-•-Regex-•-Regex-object).

```
Set $regex to the result of calling !REGEX->create("^abc", 'i').
// Alternatively: $regex = !REGEX->create("^abc", 'i');
```

This value should be stored in a variable, for later use.


## Example of failure

This returns an [Error object](https://github.com/ismael-miguel/simply/wiki/Modules-•-Regex-•-Error-object).

```
Set $regex to the result of calling !REGEX->create(".\\^abc", 'i').
// Alternatively: $error = !REGEX->create(".\\^abc", 'i');
```

This value should be stored in a variable, for later use.


## Checking for failure

On errors, the `error` property is set to `true`, so, errors can be handled like this:

```
Set $regex to the result of calling !REGEX->create("^abc", 'i').

In case of $regex->error then {
	Show "Invalid regular expression: ", $regex->message;
	Return false.
}

// Continue with the code...
```

It is important to return out of the function or out of the main scope, to avoid trying to use an `Error` object as a `Regex` object.
