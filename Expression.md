# Expression
An expression is a string that can be interpreted as a mathematical expression. Expressions accept an unknown variable, 'x', which is passed by HungerTweaker whenever the expression is executed.

## Available Operators
- +, -, *, /, ^
- sqrt(value), sin(value), cos(value), tan(value), ceil(value), round(value), nextUp(value), nextDown(value)
- random(bounds)
  - Generates a random integer between 0 (inclusive) and `bounds` (exclusive).
- random()
  - Generates a random number between 0 (inclusive) and 1 (exclusive).
- max(a, b)
  - Returns the larger of the two numbers.
- min(a, b)
  - Returns the smaller of the two numbers.
- clamp(value, min, max)
  - If _value_ is smaller than _min_, the function returns _min_. If _value_ is larger than _max_, the function returns _max_. Otherwise, the function returns _value_.

## Example
`mods.hungertweaker.Hunger.setMaxHunger("x*2");`

Whenever AppleCore fires an event to retrieve the maximum hunger, HungerTweaker returns "x\*2", where 'x' is the previous maximum hunger. In an otherwise Vanilla game instance, "x\*2" would be 40, as the maximum hunger in Vanilla is 20.