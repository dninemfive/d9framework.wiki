# ThingClasses

## RangedShieldBelt
A `ThingClass` which applies a shield, like the vanilla shield belt, but which does not block outgoing ranged attacks. Use it by adding this line to your apparel's def:

```xml
<thingClass>D9Framework.RangedShieldBelt</thingClass>
```

# IngredientValueGetters

## IngredientValueGetter_Mass
An `IngredientValueGetter` which values ingredients based on their `Mass` stat, analogous to the vanilla `IngredientValueGetter_Nutrition` and `IngredientValueGetter_Volume`. Use it by adding this line to your `RecipeDef`:

```xml
<ingredientValueGetterClass>D9Framework.IngredientValueGetter_Mass</ingredientValueGetterClass>
```