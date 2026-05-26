 Combatify Items config and you

The Combatify Items config is located in `config/combatify/combatify-items.json` and is used to configure stack size, attack damage, attack speed, attack reach, and attack charged reach.

## The Format

The JSON format for this config is as the following:

```json
{
  "items": [
    {
      "name": "foo:real_item",
      "use_seconds": 5,
      "cooldown_seconds": 1
    }
  ],
  "entities": [
    {
      "name": "foo:cool_entity",
      "tag": "#foo:bar",
      "is_misc_entity": true
    }
  ],
  "blocking_types": [
    {
      "name": "foo",
      "require_full_charge": false,
      "can_block_hit": false,
      "can_crouch_block": true,
      "can_be_disabled": false,
      "default_kb_mechanics": false,
      "has_shield_delay": false
    }
  ]
}
```

### Items

The JSON Array `items` is required, but it can be empty.
The JSON Objects in the array include the following elements:
1. `name`: Either this or `tag` must be present for a valid config option, cannot be `minecraft:air` but can be any other value so long as it is a valid resource location for an item. (including modded items) 
   * This is the only required element for the config to work.
   * Can be a JSON Array containing the names of multiple items, for these items all of the changes made here will apply. Example: making 10 items all have a weapon type of sword.
2. `tag`: Either this or `name` must be present for a valid config entry, must be a valid item tag.
   * This is the only required element for the config to work.
   * Can be a JSON Array containing the names of multiple tags, for all items in each tag, this will apply.
3. `use_seconds`: Defines the use duration of an item, or for how many seconds it can be used.
3. `cooldown_seconds`: Defines the use cooldown of an item, or for how many seconds it will be put on cooldown for after it is used (1.21.1 ONLY).

### Entities

The JSON Array `entities` is required, but it can be empty.
The JSON Objects in the array include the following elements:
1. `name`: Either this or `tag` must be present for a valid config option, can be any value so long as it is a valid resource location for an entity. (including modded items) 
   * This is the only required element for the config to work.
   * Can be a JSON Array containing the names of multiple entities, for these entities all of the changes made here will apply.
2. `tag`: Either this or `name` must be present for a valid config entry, must be a valid entity type tag.
   * This is the only required element for the config to work.
   * Can be a JSON Array containing the names of multiple tags, for all entities in each tag, this will apply.
3. `attack_interval`: Defines the attack interval for melee-attacking entities here.
4. `shield_disable_time`: Defines the base shield disable time for the entity, overriding the general config's value for the given entity, if present.
5. `is_misc_entity`: Determines if the config option `improvedMiscEntityAttacks` applies to the given entity when enabled.

### Blocking Types

The JSON Array `blocking_types` is required, but it can be empty.
The JSON Objects in the array include the following elements:
1. `name`: Identifies what blocking type is being added / edited. CANNOT BE "empty" OR "blank". (Not case-sensitive)
   * This is the required for the config to work.
3. `require_full_charge`: Whether this Blocking Type will require a charge if the config for that is enabled.
4. `can_block_hit`: Whether this Blocking Type can attack blocks while guarding.
5. `can_crouch_block`: Whether this Blocking Type will let you crouch-block.
6. `can_be_disabled`: Whether this Blocking Type can be disabled.
7. `default_kb_mechanics`: Whether this Blocking Type will have the standard Knockback Resistance functionality (adding it onto the base Knockback Resistance) or will instead only apply if the Knockback Resistance granted is greater than the Knockback Resistance you have already.
8. `has_shield_delay`: Whether this Blocking Type will have shield delay if it is above 0

### Armor Calculations

The JSON Element `armor_calculation` is NOT required, and shouldn't be set if not used.
This is split into two formulas, the armor formula, which represents `a(D,P,T)` inside of the formula `D(1 - a(D,P,T))` and is adjusted for the effect of Breach accordingly, and the enchantment formula, which represents `e(D,E)` inside of the formula `D * e(D,E)`.
The armor formula has the following parameters:
1. `D`: The amount of damage which was dealt.
2. `P`: The amount of armor the entity has.
3. `T`: The amount of armor toughness the entity has.

The enchant formula has the following parameters:
1. `D`: The amount of damage which was dealt.
2. `E`: The total enchant level the entity has.

The format of this is a string which expresses an equation using several operations, which are the following:
1. `min(x,y)`: Chooses the smallest between two numbers, which are separated by the comma.
2. `max(x,y)`: Chooses the largest between two numbers, which are separated by the comma.
3. `pow<b^e>`: Raises a base to an exponent, the base is the left of the `^` while the exponent is the right.
4. `mul[x*y]`: Multiplies the left and the right numbers.
5. `div[x/y]`: Divides the left number by the right number.
6. `add{x+y}`: Adds the left and the right numbers.
7. `sub{x-y}`: Subtracts the right number from the left number.
8. `enchant:`: Denotates the end of the armor formula and beginning of the enchant formula.
    * Everything done before this represents the armor formula. Everything done after this represents the enchantment formula.
Alternatively, rather than using the single-line formula, you can instead have the formulas split in two, example:
```json
  "armor_calculation": {
    "armor_protection": "div[min(P,max(div[P/5],mul[P*sub{1-div[mul[2*D]/add{mul[7*T]+max(mul[4*P],30)}]}]))/min(mul[25*max(div[P/20],1)],add{add{P+div[P/8]}+2.5})]",
    "enchantment_protection": "pow<0.945^E>"
  }
```

## Default Config

```json
{
  "items": [
    
  ],
  "entities": [
    {
      "name": [
        "minecraft:end_crystal",
        "minecraft:item_frame",
        "minecraft:glow_item_frame",
        "minecraft:painting",
        "minecraft:armor_stand",
        "minecraft:interaction",
        "minecraft:shulker_bullet"
      ],
      "tag": [
        "#c:boats",
        "#c:minecarts",
        "#minecraft:redirectable_projectile"
      ],
      "is_misc_entity": true
    }
  ],
  "blocking_types": [
    
  ]
}
```
This is the default config, as it will be when you first launch the mod.
* This can be modified if you want to, but ideally configurations should keep these as is.

## Recommended Configs

These are configs which I suggest using for casual players, but due to the nature of this config being very versatile, no one config will be perfect for everyone, and these are simply as a basis for changes I recommend using. Feel free to mix and match as you like.
```json
{
  "items": [
    
  ],
  "entities": [
    {
      "name": [
        "minecraft:end_crystal",
        "minecraft:item_frame",
        "minecraft:glow_item_frame",
        "minecraft:painting",
        "minecraft:armor_stand",
        "minecraft:interaction",
        "minecraft:shulker_bullet"
      ],
      "tag": [
        "#c:boats",
        "#c:minecarts",
        "#minecraft:redirectable_projectile"
      ],
      "is_misc_entity": true
    }
  ],
  "blocking_types": [

  ],
  "armor_calculation": "div[min(P,max(div[P/5],mul[P*sub{1-div[mul[2*D]/add{mul[7*T]+max(mul[4*P],30)}]}]))/min(mul[25*max(div[P/20],1)],add{add{P+div[P/8]}+2.5})]enchant:pow<0.945^E>"
}
```
This config simply adds new armor calculations I made myself, which balance out lower tiers by making them better than they were before while making higher tiers worse than they were before.