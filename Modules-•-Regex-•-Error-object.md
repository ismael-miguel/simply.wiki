This object results from any errors when calling `!REGEX->create( ... )`.

It contains the following:

# `error` property

This property will *always* be `true`, in case of **failure**.

# `name` property

The name of the error that occurred.<br>
Usually should be [`"SyntaxError"`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/RegExp#exceptions).

# `message` property

Contains a simple message describing the error that occurred.

# `pattern` property

Contains the pattern passed to the `!REGEX->create( ... )` method.

# `flags` property

Contains the flags passed to the `!REGEX->create( ... )` method.
