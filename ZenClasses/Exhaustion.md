# Exhaustion
`mods.hungertweaker.Exhaustion`
## Static Methods
- setMaxExhaustionLevel(IData)
  - Accepts a number or an [expression](https://github.com/coolsquid/HungerTweaker/wiki/Expression).
  - Sets the threshold at which exhaustion leads to hunger loss.
- setDeltaExhaustion(IData)
  - Accepts a number or an [expression](https://github.com/coolsquid/HungerTweaker/wiki/Expression).
  - Sets the amount of exhaustion that is added when the player is exhausted (i.e., has reached the maximum exhaustion level).
    - By default, this is the same as the maximum exhaustion level.
- setDeltaHunger(IData)
  - Accepts a number or an [expression](https://github.com/coolsquid/HungerTweaker/wiki/Expression).
  - Sets the amount of hunger that is added when the player is exhausted.
    - This varies, depending on, amongst other things, the current difficulty.
- setDeltaSaturation(IData)
  - Accepts a number or an [expression](https://github.com/coolsquid/HungerTweaker/wiki/Expression).
  - Sets the amount of saturation that is added when the player is exhausted.
    - This varies, depending on, amongst other things, the current difficulty.
- setStatus(int)
  - 0 = deny exhaustion
  - 1 = use the Vanilla conditions
  - 2 = allow exhaustion