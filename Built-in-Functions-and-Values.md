In SimpleScript, there are many built-in functions. There are also a few standard values that are set as reserved variables.

Note that all values must be accessed via the `:` function when the raw value is desired.
When calling functions, this is not necessary.

Here are some of the most useful variables and functions:
 * `(= identifier value)` - This function sets a variable (with a string identifier) to the specified value. It returns `true` on success and `false` on failure (if the variable name is reserved). 
 * `(: identifier)` - This function returns the value for a variable with identifier `identifier`.
 * `(+ val1 val2 val3 ... valN)` - This function takes any number of strings/numbers and adds them all together. Note that they must all be the same type.
 * `(- num1 num2 num3 ... numN)` - This function takes any number of numbers and subtracts them from one another. For example, `(- 3 5)` would return `-2`.
 * `(/ dividend divisor)` - This function divides `dividend` by `divisor`.
 * `(% dividend divisor)` - This function returns the remainder after dividing `dividend` by `divisor` (also known as the modulus).
 * `(* num1 num2 num3 ... numN)` - This function multiplies all the specified parameters together. See below for an alternate form of this function.
 * `(* string numberOfTimes)` - This function returns `string` repeated `numberOfTimes` times. See above for an alternate form of this function.
 * `(^ number power)` - This function returns `number` raised to `power`.
 * `(√ number degree)` - This function returns the `degree` root of `number`, or the square root of `number` if `degree` is not specified.
 * `(! value)` - This function converts `value` to a boolean and returns the boolean's logical opposite.
 * `(? condition funcIfTrue funcIfFalse)` - If neither `ifTrue` nor `ifFalse` are passed, this function converts `condition` to a boolean and returns it. Otherwise, `ifTrue` is executed if `condition` is truthy, and `ifFalse` (if it exists) is executed if `condition` is not truthy.
 * `(?.. conditionFunction whileFunction)` - This function evaluates `conditionFunction` (`conditionFunction` is passed the loop count). If it is truthy, `whileFunction` is executed (with the evaluated condition passed to it) and the process is repeated. Otherwise, the function ends.
 * `(>> output)` - This function outputs `output`.
 * `(<< inputMessage)` - This function prompts the user for input by displaying `inputMessage`. It returns the user's input.
 * `(++ val1 val2 val3 ... valN)` - This function returns the last value of all those passed.
 * `(" val1 val2 val3 ... valN)` - This function converts each value to a string. It then returns all those strings joined with spaces.
 * `(== val1 val2 val3 ... valN)` - This function checks whether all specified values are equal. If they are, it returns `true`. Otherwise, it returns `false`.
 * `(!= val1 val2 val3 ... valN)` - This function checks whether all specified values are unique. If they are, it returns `true`. Otherwise, it returns `false`.
 * `(> num1 num2)` - This function returns whether `num1` is greater than `num2`.
 * `(< num1 num2)` - This function returns whether `num1` is less than `num2`.
 * `(>= num1 num2)` - This function returns whether `num1` is greater than or equal to `num2`.
 * `(<= num1 num2)` - This function returns whether `num1` is less than or equal to `num2`.
 * `(& val1 val2 val3 ... valN)` - This function returns whether all the specified values are truthy.
 * `(| val1 val2 val3 ... valN)` - This function returns whether any of the specified values are truthy.
 * `(' value)` - This function returns a new function that evaluates and returns `value` when called.
 * `(:: argumentIndex)` - This function returns the argument passed at index `argumentIndex`. When used not inside a function (a `'` call), this returns arguments passed to the whole runtime, if any.
 * `([] el1 el2 el3 ... elN)` - This function creates a list with the specified elements.
 * `true` - This value is the boolean truth value.
 * `false` - This value is the boolean not-truth value.
 * `nil` - This value is the error value, or the value when there isn't a result. For example, `√ -1` returns `nil` since imaginary numbers are not implemented in SimpleScript.