Welcome to the simply!

# What is it?

simply is a very simple scripting language, with a C-like syntax and a more verbose syntax that resembles natural language.


# Why does it exist?

I wanted to practice writing a language using the [recursive descent parser](https://en.wikipedia.org/wiki/Recursive_descent_parser) technique.

And at the same time, why not make something that can be used to teach others how to write code?

The idea behind it is that I believe it is easier to learn how to program if you think about your [algorithms](https://en.wikipedia.org/wiki/Algorithm) in plain English, like [pseudocode](https://en.wikipedia.org/wiki/Pseudocode).<br>
However, the pseudocode is usually converted to a proper code.<br>
To make it easier, the pseudocode can, for the most part, just be the code of your script.


# How does it work?

This works by reading certain words and trying to infer the meaning from them.

For example, saying `Set the variable $foo to 123` will extract the `Set` word, and then the `$foo` and `123`.

This way, you can say what you want and it **should** be understood.

To make it less verbose, there's a much more terse (compact) syntax.

For example, `$foo=123` does exactly the same, with a size of 8 characters instead of 28 characters (saving 20 characters of typing).
