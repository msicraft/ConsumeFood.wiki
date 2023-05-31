# Main
- **VanillaFood can be configured in config.yml**

# CustomSetting Configuration
- This does not change the in-game hunger bar
```
Enabled-CustomFoodLevel: Enable custom food level

Sync-CustomFoodLevel: Synchronizes player hunger with custom food level 
(Example. If customfoodlevel is 10/40(value/max) player food level set to 5. 20/40 sets player food level to 10)

Max-FoodLevel: Maximum value of custom food level

Sprint-FoodLevel: Minimum custom food level the player can sprint

Return-BowlOrBottle: If true, return the bottle or bowl after consuming food (stew, bottle of honey, etc.)
```

# Max-Consumable Configuration
```
If 'Max-Consumable' is true, the player can eat food even if the player's hunger bar is full.
But this doesn't play the food eating animation.
```

# Cooldown-Setting Configuration
```
Available Type values: [global, personal, disable]

global: all food cooldown is applied as global_cooldown value
personal: the cooldown is applied for each food
disable: cooldown is disabled
```

# Food Configuration
```
FoodLevel: food level to recover

Saturation: saturation to recover

Cooldown: Used when Cooldown-Setting is enabled and the type is personal

PotionEffect: Potion effect to be applied (Format: <potionType>:<level>:<duration>:<chance> | chance: 1 = 100%, 0.1 = 10%)
potionType can be found here: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html

Command: command to be executed (Format: <executeType>:<command> | Available executeType = [console, player])
Can use placeholders if 'PlaceholderAPI' compatibility is true

```