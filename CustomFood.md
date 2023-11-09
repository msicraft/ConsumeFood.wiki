**CustomFood can be configured in customfood.yml**

# CustomFood-Disable-Block_Place Configuration
```
If true, prevent block place
```

# CustomFood-Cooldown-Setting Configuration
```
Same as Cooldown-Setting in config.yml
```

# CustomFood Configuration
- How to edit with file (customfood.yml)
```
CustomFood:
  <internalname>:
    Material: apple
    Name: test
    Lore:
    - '&atest lore'
    ...
```

- Description
```
<internalname>: The identifying name of the custom food

Material: material

TextureValue: Texture value to use when the material is player_head
(Example: https://minecraft-heads.com/custom-heads/decoration/62255-health-kit, Use the value Value which can be found in Other in the link)

Name: the name to be displayed on the item

Data: Custom Model Data

Lore: item lore

FoodLevel: food level to recover

Saturation: saturation to recover

Cooldown: Used when Cooldown-Setting is enabled and the type is personal

PotionEffect: Potion effect to be applied (Format: <potionType>:<level>:<duration>:<chance>)
potionType can be found here: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html

Command: command to be executed (Format: <executeType>:<command> | Available executeType = [console, player])
Can use placeholders if 'PlaceholderAPI' compatibility is true

Enchant: enchantment applied to the item (Format: <enchantment>:<level>)

HideEnchant: If true, enchantment display is hidden

DisableCrafting: If true, prevent item craft

DisableSmelting: If true, prevent item smelt

DisableAnvil: If true, prevent item anvil

DisableEnchant: If true, prevent item enchant

Sound: sound to be played (Format: <sound>:<volume>:<pitch>:<category>) 
Category default: master

Souund Category: https://helpch.at/docs/1.16.1/org/bukkit/SoundCategory.html

Action: Mechanic that activates when the trigger is met (Format: <ActionMechanic>{Attributes} @<ActionTrigger>)

```

# Action
```
ActionMechanic (Attributes)
- give (internalname, amount)

ActionTrigger
- leftclick
- shiftleftclick
- rightclick
- shiftrightclick
- consume
```