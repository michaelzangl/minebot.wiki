Minebot will chose a tool that is suitable for the block it attempts to destroy.

## Tool use algorithm

To select the tool the bot should use, a factor for each property of the tool is used. The factors are all multiplied. The tool with the highest rating is used.

Properties of the tool include:

| Name  | Description |
|----|----|
| takes_damage | Tools with this property can take damage. The default is to give a factor of .99 to them to prefer undamagable items. |
| matches | Tool matches the material. |
| is_enchanted | The tool is enchanted. We give those tools a factor of .95 to prefer unenchanted tools.|
| depleted | The tool has a damage value of 1 and might be destroyed on the next use.|
| efficiency_present | Applied once if efficiency is present. Only for right tools.|
| efficiency¹ | Applied for each efficiency level. Only for right tools.|
| silk_touch | |
| unbreaking_present | |
| unbreaking¹ | |
| fortune_present | |
| fortune¹ | |

Properties can be given in any boolean formula. We can use depleted&is_enchanted to rate enchanted tools down when they are depleted.

¹ If not used in a boolean formula, the value will be applied as many times as the enchantment has levels.

Default config
```JSON
{
  "takes_damage": { "default" : 0.99 },
  "matches": { "default" : 2 },
  "is_enchanted": { "default" : 0.99 },
  "depleted&is_enchanted": { "default" : 0.2},
  "fortune&matches": { "default" : 0.95,
    "values": { 
      "minecraft:emerald_ore" : 2,
      "minecraft:diamond_ore" : 2,
      "minecraft:quartz_ore" : 2,
      "minecraft:coal_ore" : 1.5,
      "minecraft:redstone_ore" : 1.5,
    }
  },
  "unbreaking&matches": {
    "default": 1.01
  },
  "silk_touch": {
    "default" : 1.0,
    "values": {
      "minecraft:monster_egg" : 100,
      "minecraft:dirt" : [1, 1, 1.5, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1],
    }
  }
}
```