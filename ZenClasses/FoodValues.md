# FoodValues
`mods.hungertweaker.FoodValues`

Can be retrieved from an IIngredient through the "foodValues" getter.
## Methods
- setHunger(IData)
  - Accepts a number or an [expression](https://github.com/coolsquid/HungerTweaker/wiki/Expression).
  - Sets the hunger added by all item stacks that match the IIngredient.
- setSaturationModifier(IData)
  - Accepts a number or an [expression](https://github.com/coolsquid/HungerTweaker/wiki/Expression).
  - Sets the saturation added by all item stacks that match the IIngredient.

## Examples
`<minecraft:apple>.foodValues.setHunger(0);`
`<ore:fruit>.foodValues.setHunger("x*10");` // Fruit is healthy. I have no idea if this ore dict entry actually exists, though.