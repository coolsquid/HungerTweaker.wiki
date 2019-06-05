# Starvation
`mods.hungertweaker.Starvation`
## Static Methods
- `setInterval(IData)`
  - Accepts a number or an [expression](https://github.com/coolsquid/HungerTweaker/wiki/Expression).
  - Sets the time, in ticks, between each time starvation applies damage to the player.
- `setDamage(IData)`
  - Accepts a number or an [expression](https://github.com/coolsquid/HungerTweaker/wiki/Expression).
  - Sets the amount of damage that is applied to the player by starvation.
- `setStatus(int)`
  - 0 = deny starvation
  - 1 = use the Vanilla conditions
  - 2 = allow starvation