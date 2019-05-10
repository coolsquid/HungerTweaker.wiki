# Expression
An expression is a string that can be interpreted as a mathematical expression. Expressions accept an unknown variable, 'x', which is passed by HungerTweaker whenever the expression is executed.

For example:
  mods.hungertweaker.Hunger.setMaxHunger("x*2");

Whenever AppleCore fires an event to retrieve the maximum hunger, HungerTweaker returns "x*2", where 'x' is the previous maximum hunger. In an otherwise Vanilla game instance, "x*2" would be 40, as the maximum hunger in Vanilla is 20.