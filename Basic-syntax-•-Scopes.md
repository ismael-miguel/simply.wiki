A "scope" is an area of code where local variables and functions are available.

The global scope is where the whole code starts, and each function has it's own scope.

Local variables defined in a scope aren't accessible outside that scope.

There are some exceptions, where a new execution scope isn't created.



# Opening a scope

<sub>Keywords: `{`, `open`, `begin`, `start`</sub>

This begins a new scope, where you can define new variables.



# Closing a scope

<sub>Keywords: `}`, `close`, `end`, `finish`, `finished`</sub>

This closes a previously open scope.



# Considerations

You are **required** to close all open scopes.

Failing to do so will give you a syntax error.

