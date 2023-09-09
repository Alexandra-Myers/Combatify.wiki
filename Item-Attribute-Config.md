# Combatify Items config and you

The Combatify Items config is located in config/combatify-items.json and is used to configure stack size, attack damage, attack speed, attack reach, and attack charged reach.

## The Format

The JSON format for this config is as the following:

```json
{
  "items": [
    {
      "name": "foo:real_item",
      "damage": 2,
      "speed": 3,
      "reach": 3,
      "charged_reach": 1,
      "stack_size": 1,
      "weapon_type": "axe"
    },
    {
      "name": [
        "foo:also_real_item",
        "foo:fake_item"
      ],
      "weapon_type": "sword"
    }
  ],
  "weapon_types": [
    {
      "name": "sword",
      "damage_offset": 3,
      "speed": 3.5,
      "reach": 4,
      "charged_reach": 0.5
    }
  ]
}
```

### Items

The JSON Array `items` is required, but it can be empty.
The JSON Objects in the array include the following elements:
1. `name`: Required for a valid config option, cannot be `minecraft:air` but can be any other value so long as it is a valid resource location for an item (including modded items) 
   * This is the only required element for the config to work
   * Can be a JSON Array containing the names of multiple items, for these items all of the changes made here will apply. Example: making 10 items all have a weapon type of sword
2. `damage`: Defines the total attack damage dealt by the item
3. `speed`: Defines the total attack speed of the item
4. `reach`: Defines the fast hit reach of the item
5. `charged_reach`: Defines the reach gained in a charged hit (200% charge)
6. `weapon_type`: Defines the WeaponType used by the item, as of yet only ones which exist by default can be used (Not case-sensitive, can be SWORD, LONGSWORD, AXE, PICKAXE, HOE, SHOVEL, KNIFE, or TRIDENT)

### Weapon Types

The JSON Array `weapon_types` is required, but it can be empty.
The JSON Objects in the array include the following elements:
1. `name`: Required for a valid config, identifies what weapon type is being customized, can be the name of any valid WeaponType (Not case-sensitive, can be SWORD, LONGSWORD, AXE, PICKAXE, HOE, SHOVEL, KNIFE, or TRIDENT)
   * This is the only required element for the config to work
2. `damage_offset`: The offset of damage which this weapon will deal, added onto the damage bonus from the item's tier (if applicable)
3. `speed`: Attack Speed of all weapons of this type
4. `reach`: Attack Reach of all weapons of this type
5. `charged_reach`: Charged Reach Bonus for all weapons of this type

## Default Config

```json
{
  "items": [
    {
      "name": "minecraft:snowball",
      "stack_size": 64
    },
    {
      "name": "minecraft:egg",
      "stack_size": 64
    },
    {
      "name": "minecraft:potion",
      "stack_size": 16
    }
  ],
  "weapon_types": [
      
  ]
}
```
This is the default config, as it will be when you first launch the mod.
* This can be modified if you want to, but ideally configurations should keep these as is.