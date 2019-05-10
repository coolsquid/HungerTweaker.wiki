# HungerEvents
`mods.hungertweaker.events.HungerEvents`

Event handler are registered through the HungerEvents class. HungerTweaker exposes nearly every AppleCore event, and these events can be used to modify food and hunger more dynamically than HungerTweaker's simplified AppleCore wrapper allows.

## Static Methods
- onGetFoodValues(IEventHandler<GetFoodValuesEvent>)
- onFoodEaten(IEventHandler<FoodEatenEvent>)
- onAllowExhaustion(IEventHandler<AllowExhaustionEvent>)
- onExhausted(IEventHandler<ExhaustedEvent>)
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