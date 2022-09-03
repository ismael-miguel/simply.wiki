A module adds extra functionality to the language, as a separated file.

# Available modules

* [[Canvas|Modules • Canvas]]
* [[Table|Modules • Table]]
* [[Regex|Modules • Regex]]


# Using a module

All modules will be added as a constant, with their name in uppercase.

## Example

Verifies if the [[Canvas|Modules • Canvas]] module exists.<br>
If it doesn't exist, returns `null`.

```
Unless !CANVAS then {
	Show "❌ The canvas module is required for this example".
	Return.
}
```


# Creating a module

To add a module, call the compiler method `simply.module_register()` passing the name of the module and an object.


## Attributes

These attributes can all be added to the object.

### `Spec`

Currently does nothing.

### `Exports`

Contains all the properties and methods that will be available in the program.

Please check the [[function &doc|Functions • Miscellaneous#docvalue-no_header]] for an explanation on how to add documentation to your module.

### `Analyze`

Currently does nothing.

### `Compile`

Currently does nothing.

### `Cleanup`

A function that will run after the code is done.

### `Init`

A function that will run before the code starts.

### `CSS`

A string with extra CSS styles for the extension.


## Examples

Creates the module `!MY_MODULE`, with the method `hello`.

```js
simply.module_register("my_module", {
	Exports: {
		hello: function(name){
			return "Hello, " + name + "!";
		}
	}
});
```

You can use it in the code, like this:

```
Display the result of calling !MY_MODULE->hello("World");
```

Should display `Hello, World!`.
