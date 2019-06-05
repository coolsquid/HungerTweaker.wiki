# Hunger
`mods.hungertweaker.Regen`
## Static Methods
- `setInterval(IData)`
  - Accepts a number or an [expression](https://github.com/coolsquid/HungerTweaker/wiki/Expression).
  - Sets the time, in ticks, between each time health is regenerated.
- `setDeltaExhaustion(IData)`
  - Accepts a number or an [expression](https://github.com/coolsquid/HungerTweaker/wiki/Expression).
  - Sets the amount of exhaustion that is added when health is regenerated.
- `setDeltaHealth(IData)`
  - Accepts a number or an [expression](https://github.com/coolsquid/HungerTweaker/wiki/Expression).
  - Sets the amount of health that is added when health is regenerated.
- `setStatus(int)`
  - 0 = deny regen
  - 1 = use the Vanilla conditions
  - 2 = allow regen