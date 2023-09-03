# Combatify Items config and you

The Combatify Items config is located in configs/combatify-items.json and is used to configure stack size, attack damage, attack speed, attack reach, and attack charged reach.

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
    }
  ]
}
```
The JSON Array `items` is required, but it can be empty.
The JSON Objects in the array include the following:
1. `name`: Required for a valid config option, cannot be `minecraft:air` but can be any other value so long as it is a valid resource location for an item (including modded items) 
   * This is the only required Element for the config to work
2. `damage`: Defines the total attack damage dealt by the item
3. `speed`: Defines the total attack speed of the item
4. `reach`: Defines the fast hit reach of the item
5. `charged_reach`: Defines the reach gained in a charged hit (200% charge)
6. `weapon_type`: Defines the WeaponType used by the item, as of yet only ones which exist by default can be used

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