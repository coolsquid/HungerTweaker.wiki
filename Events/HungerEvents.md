# HungerEvents
`mods.hungertweaker.events.HungerEvents`

Event handlers are registered through the HungerEvents class. HungerTweaker exposes nearly every AppleCore event, and these events can be used to modify food and hunger more dynamically than HungerTweaker's simplified AppleCore wrapper allows.

## Events
- onGetFoodValues(IEventHandler<GetFoodValuesEvent>)
	- Fired every time food values are retrieved to allow player-dependent control over their values.
  - Modifiable variables:
    - hunger
    - saturationModifier
  - Constant variables
    - unmodifiedHunger
    - unmodifiedSaturationModifier
    - food
      - The eatable IItemStack
    - player
      - The IPlayer in question
- onFoodEaten(IEventHandler<FoodEatenEvent>)
  - Fired after a food item has been eaten.
  - Constant variables:
    - hunger
    - saturationModifier
    - hungerAdded
    - saturationAdded
    - food
    - player
- onFoodStatsAddition(IEventHandler<CTFoodStatsAdditionEvent>)
  - Fired when a food item is about to be eaten.
  - Can be canceled, in which case the food will not be eaten.
  - Constant variables:
    - hunger
    - saturationModifier
    - player
- onAllowExhaustion(IEventHandler<AllowExhaustionEvent>)
	- Fired to determine whether the player can become exhausted or not.
	- Methods:
		- allow()
			-	Overrides the Vanilla conditions and makes the player eligible for exhaustion.
		- deny()
			-	Overrides the Vanilla conditions and makes the player ineligible for exhaustion.
		- pass()
			-	Forces AppleCore to use the Vanilla conditions.
  - Constant variables:
    - player
- onExhausted(IEventHandler<ExhaustedEvent>)
	- Fired when the player is exhausted.
	- Modifiable variables:
    - deltaHunger
    - deltaSaturation
	- Constant variables:
		- currentExhaustionLevel
		- player
- onExhaustingAction(IEventHandler<ExhaustingActionEvent>)
- onGetMaxExhaustion(IEventHandler<GetMaxExhaustionEvent>)
- onGetMaxHunger(IEventHandler<GetMaxHungerEvent>)
- onAllowStarvation(IEventHandler<AllowStarvationEvent>)
- onGetStarveTickPeriod(IEventHandler<GetStarveTickPeriodEvent>)
- onStarve(IEventHandler<StarveEvent>)
- onAllowRegen(IEventHandler<AllowRegenEvent>)
- onAllowSaturatedRegen(IEventHandler<AllowSaturatedRegenEvent>)
- onGetRegenTickPeriod(IEventHandler<GetRegenTickPeriodEvent>)
- onGetSaturatedRegenTickPeriod(IEventHandler<GetSaturatedRegenTickPeriodEvent>)
- onPeacefulRegen(IEventHandler<PeacefulRegenEvent>)
- onRegen(IEventHandler<RegenEvent>)
- onSaturatedRegen(IEventHandler<SaturatedRegenEvent>)

## Examples
    mods.hungertweaker.events.HungerEvents.onAllowExhaustion(function(event as mods.hungertweaker.events.AllowExhaustionEvent) {
      if (event.player.name == "me") {
        event.deny();
      }
    });


Full documentation will be added later. Until then, see the [event classes](https://github.com/coolsquid/HungerTweaker/tree/1.12.2/src/main/java/coolsquid/hungertweaker/ct/events). Methods that are marked with @ZenMethod are accessible from scripts, while @ZenProperty fields and @ZenGetter and @ZenSetter methods are accessible from scripts as fields.