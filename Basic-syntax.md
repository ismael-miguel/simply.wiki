The syntax is pretty easy to follow.<br>
Just write what you want in plain English.

# Example
```
Create a variable called $foo and set the value to "bar".
Show the contents of $foo.
```

This will create a variable called `$foo` and will have the value of `"bar"`.

The code doesn't require any specific capitalization, except when annotated.

You can have multiple statements in a single line, separated by semi-colon  - `;`) or on a new line.<br>
To make it closer to plain English, you can use a period (`.`) at the end of the line.

# How does this work?

Certain keywords are detected within the text, then they are processed and handled accordingly.<br>
Each action has certain keywords that will be detected, and each will be explain below.


The following words are always ignored:
 - `a`
 - `an`
 - `and`
 - `as`
 - `by`
 - `called`
 - `cons`
 - `constant`
 - `content`
 - `contents`
 - `fn`
 - `func`
 - `function`
 - `global`
 - `into`
 - `it`
 - `me`
 - `method`
 - `name`
 - `named`
 - `of`
 - `proc`
 - `procedure`
 - `result`
 - `results`
 - `string`
 - `takes`
 - `that`
 - `the`
 - `then`
 - `this`
 - `to`
 - `value`
 - `values`
 - `var`
 - `variable`
 - `which`
 - `with`

While not intended, it is possible to write full sentences that are completely made of ignored word, with no negative consequences.<br>
Instead, please use comments, as they visually indicate that something is supposed to not be part of the code.