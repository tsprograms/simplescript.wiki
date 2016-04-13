Syntax in SimpleScript is, well, simple. To call a function, simply specify the function name (or a function itself) followed by a space and then all the space-separated parameters.
For example, the following uses the `+` function to add three numbers together:

`+ 3 5 -2` outputs `6`

To nest a function, simply use parentheses around a function call.
For example, the following adds `3` to `4` divided by `5`:

`+ 3 (/ 4 5)` outputs `3.8`

Any raw value is assumed to be either a number or a string. It is a string if it cannot be a valid integer or float.

To find out how to get other types of variables and what functions are available in SimpleScript, check out [Built-in Functions and Values](Built-in-Functions-and-Values).