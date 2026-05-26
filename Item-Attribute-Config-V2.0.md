# Combatify Items config and you

The Combatify Items config is located in `config/combatify/combatify-items.json` and is used to configure stack size, attack damage, attack speed, attack reach, and attack charged reach.

## The Format

The JSON format for this config is as the following:

```json
{
  "items": [
    {
      "name": "foo:real_item",
      "weapon_information": {
        "damage": 2,
        "speed": 3,
        "reach": 3,
        "charged_reach": 1,
        "armor_piercing": 0.6,
        "can_sweep": true,
        "weapon_type": "axe"
      },
      "stack_size": 1,
      "cooldown": {
        "seconds": 0.1
      },
      "blocking_information": {
        "blocking_type": "sword",
        "damage_protection": 65,
        "block_knockback_resistance": 0.1
      },
      "enchantable": {
        "value": 20
      },
      "use_duration": 100,
      "tier": "wood",
      "armor_information": {
        "durability": 250,
        "armor": 8,
        "armor_toughness": 1,
        "armor_knockback_resistance": 0.05
      },
      "tool_tag": "#foo:bar",
      "item_attribute_modifiers": [
          {
              "type": "minecraft:generic.attack_damage",
              "amount": 20,
              "operation": "add_multiplied_total",
              "id": "cool:amazing_modifier",
              "slot": "mainhand"
          },
          {
              "type": "minecraft:player.entity_interaction_range",
              "amount": 4,
              "operation": "add_multiplied_total",
              "id": "cool:amazing_reach_hax",
              "slot": "mainhand"
          },
          {
              "type": "minecraft:player.sweeping_damage_ratio",
              "amount": 1,
              "operation": "add_value",
              "id": "cool:sweeper",
              "slot": "mainhand"
          }
      ]
    },
    {
      "name": [
        "foo:also_real_item",
        "foo:fake_item"
      ],
      "tag": "foo:some_items",
      "weapon_type": "potion",
      "tier": "foo",
      "armor_information": {
        "durability": {
          "helmet": 275,
          "chestplate": 400,
          "leggings": 375,
          "boots": 325,
          "body": 550,
          "any": 500
        },
        "armor": {
          "helmet": 3,
          "chestplate": 8,
          "leggings": 6,
          "boots": 3,
          "body": 12,
          "any": 8
        }
      }
    }
  ],
  "weapon_types": [
    {
      "name": "sword",
      "damage_offset": 3,
      "speed": 3.5,
      "reach": 4,
      "charged_reach": 0.5
      "tierable": true,
      "blocking_type": "foo",
      "armor_piercing": 0.1,
      "can_sweep": false
    },
    {
      "name": "potion",
      "tierable": false,
      "damage_offset": 4,
      "speed": 2.25,
      "reach": 3,
      "can_sweep": true
    }
  ],
  "blocking_types": [
    {
      "name": "foo",
      "factory": "combatify:test",
      "require_full_charge": false,
      "can_block_hit": false,
      "can_crouch_block": true,
      "can_be_disabled": false,
      "default_kb_mechanics": false,
      "has_shield_delay": false
    }
  ],
  "tiers": {
    "foo": {
      "uses": 256,
      "mining_speed": 15.0,
      "attack_damage_bonus": 2,
      "mining_level": 4,
      "enchant_level": 40,
      "repair_items": "foo:great_tag",
      "incorrect_blocks": "foo:uncorrect_blocks"
    },
    "foolington": {
      "base_tier": "gold",
      "uses": 534,
      "damage_bonus": 1,
      "mining_speed": 15.0,
      "mining_level": 2
    }
  },
  "entities": [
    {
      "name": "foo:cool_entity",
      "tag": "#foo:bar",
      "is_misc_entity": true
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
3. `weapon_information`: See [Weapon Information](https://github.com/Alexandra-Myers/Combatify/wiki/Item-Attribute-Config-V2.0#weapon-information) for details.
4. `blocking_information`: See [Blocking Information](https://github.com/Alexandra-Myers/Combatify/wiki/Item-Attribute-Config-V2.0#blocking-information) for details.
5. `armor_information`: See [Armor Information](https://github.com/Alexandra-Myers/Combatify/wiki/Item-Attribute-Config-V2.0#armor-information) for details.
6. `stack_size`: Defines the default stack size for an item.
7. `cooldown`: Defines the default `minecraft:use_cooldown` component for the item.
8. `enchantable`: Defines the default `minecraft:enchantable` component for the item.
9. `use_duration`: Defines the use duration of an item, or for how many ticks it can be used.
10. `tier`: Defines the tier of an item. Can be either one which exists in vanilla (`wood`, `stone`, `gold`, `iron`, `diamond`, or `netherite`) or one added via the items config itself.
11. `repair_items`: Defines the repair tag for an item.
12. `tool_tag`: Defines the tag used for what a tool can mine.
13. `tool`: Defines the default `minecraft:tool` component for the item.
14. `item_attribute_modifiers`: Defines the default `minecraft:item_attribute_modifiers` component for the item.
   * The nuclear option, use this if you want to control the exact item attribute modifiers for the item.

#### Weapon Information

Controls aspects connected to how an item acts as a weapon.
1. `damage`: Defines the total attack damage dealt by the item.
2. `speed`: Defines the total attack speed of the item.
3. `reach`: Defines the fast hit reach of the item.
4. `charged_reach`: Defines the reach gained in a charged hit. (200% charge)
5. `weapon_type`: Defines the Weapon Type used by the item. The weapon type given must exist.
6. `armor_piercing`: Defines the percentage, as a decimal, of which an item will pierce through armor.
7. `can_sweep`: Defines whether an item can sweep without needing Sweeping Edge.

#### Blocking Information

Controls aspects connected to an item's ability to block attacks.
1. `blocking_type`: Defines the Blocking Type used by the item. Must already be registered. (Blocking Types added through config will be registered at this point)
2. `damage_protection`: Defines the damage protection of an item provided it can defend from attacks. Will be in a percentage if the Blocking Type is a percentage, otherwise is an absolute value.
3. `block_knockback_resistance`: Defines the knockback resistance of an item provided it can defend from attacks. Must be between 0 and 1.

#### Armor Information

Controls certain aspects that are either controlled by equipment slots, or are directly connected to armor.
1. `durability`: Defines the durability of an item. Can be represented as an integer or as a JSON Object formatted on the [Armor Object Format](https://github.com/Alexandra-Myers/Combatify/wiki/Item-Attribute-Config-V2.0#armor-object-format).
2. `armor`: Defines the armor value of an item. Can be represented as an integer or as a JSON Object formatted on the [Armor Object Format](https://github.com/Alexandra-Myers/Combatify/wiki/Item-Attribute-Config-V2.0#armor-object-format).
3. `armor_toughness`: Defines the armor toughness of an item.
4. `armor_knockback_resistance`: Defines the knockback resistance of an item. Must be between 0 and 1.

#### Armor Object Format

In objects which use this format, this is how it is used:
1. `helmet`: Armor items which represent the type `helmet` will choose what this is set to over other options
2. `chestplate`: Armor items which represent the type `chestplate` will choose what this is set to over other options
3. `leggings`: Armor items which represent the type `leggings` will choose what this is set to over other options
4. `boots`: Armor items which represent the type `boots` will choose what this is set to over other options
5. `body`: Armor items which represent the type `body` will choose what this is set to over other options
6. `any`: Chosen for any item which is not armor already.
 
### Weapon Types

The JSON Array `weapon_types` is required, but it can be empty.
The JSON Objects in the array include the following elements:
1. `name`: Identifies what weapon type is being customized or added (Not case-sensitive). If it is new (Not SWORD, LONGSWORD, AXE, PICKAXE, HOE, SHOVEL, KNIFE, TRIDENT, or MACE), **must** contain `damage_offset`, `speed`, and `reach`.
   * This is the only required element for the config to work.
2. `damage_offset`: The offset of damage which this weapon will deal, added onto the damage bonus from the item's tier. (if applicable)
3. `speed`: Attack Speed of all weapons of this type.
4. `reach`: Attack Reach of all weapons of this type.
5. `charged_reach`: Charged Reach Bonus for all weapons of this type.
6. `tierable`: Defines whether or not `damage_offset` has a tier apply.
7. `blocking_type`: Defines the Blocking Type to apply to weapons of this Weapon Type. Must already be registered. (Blocking Types added through config will be registered at this point)
8. `armor_piercing`: Defines the percentage, as a decimal, of which items of this type will pierce through armor.
9. `can_sweep`: Defines whether or not items belonging to this weapon type can sweep without needing Sweeping Edge.

### Blocking Types

The JSON Array `blocking_types` is required, but it can be empty.
The JSON Objects in the array include the following elements:
1. `name`: Identifies what blocking type is being added / edited. CANNOT BE "empty" OR "blank". (Not case-sensitive)
   * This is the required for the config to work.
2. `factory`: The resource location for the factory of the specific base type you wish to use. (ONLY required if defining a new type, but will override the defaults otherwise)
   * Must be added in code, currently existing are: `combatify:sword`, `combatify:original_sword`, `combatify:shield`, `combatify:shield_no_banner`, `combatify:current_shield`, `combatify:new_shield`, and `combatify:test`
3. `require_full_charge`: Whether this Blocking Type will require a charge if the config for that is enabled.
4. `can_block_hit`: Whether this Blocking Type can attack blocks while guarding.
5. `can_crouch_block`: Whether this Blocking Type will let you crouch-block.
6. `can_be_disabled`: Whether this Blocking Type can be disabled.
7. `default_kb_mechanics`: Whether this Blocking Type will have the standard Knockback Resistance functionality (adding it onto the base Knockback Resistance) or will instead only apply if the Knockback Resistance granted is greater than the Knockback Resistance you have already.
8. `has_shield_delay`: Whether this Blocking Type will have shield delay if it is above 0

### Tiers

The JSON Map `tiers` is required, but it can be empty.
The JSON Objects in the map have a key of their name, and have an associated object that includes the following elements:
1. `base_tier`: Identifies the tier this is based on. Can either be a tier defined prior in the config to this one, or a vanilla one (`wood`, `stone`, `gold`, `iron`, `diamond`, or `netherite`).
   * This is the required for a tier.
2. `uses`: The durability of items belonging to this tier.
3. `mining_speed`: The speed at which items of this tier mine.
4. `attack_damage_bonus`: The damage items of this tier have on top of the weapon type's damage and base damage.
5. `mining_level`: Impacts formulas for weapon types.
6. `enchant_level`: Defines the power with which an item of this tier can be enchanted.
7. `repair_items`: Defines the repair tag for items of this tier.
8. `incorrect_blocks`: Defines the incorrect blocks tag for items of this tier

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
    {
      "name": [
        "minecraft:snowball",
        "minecraft:egg"
      ],
      "cooldown": {
        "seconds": 0.2
      }
    },
    {
      "name": "minecraft:snowball",
      "stack_size": 64
    },
    {
      "name": [
        "minecraft:mushroom_stew",
        "minecraft:rabbit_stew",
        "minecraft:beetroot_soup",
        "minecraft:suspicious_stew",
        "minecraft:potion",
        "minecraft:splash_potion",
        "minecraft:lingering_potion",
        "minecraft:milk_bucket",
        "minecraft:honey_bottle",
        "minecraft:ominous_bottle"
      ],
      "use_duration": 20
    },
    {
      "name": "minecraft:potion",
      "stack_size": 16
    }
  ],
  "weapon_types": [

  ],
  "blocking_types": [

  ],
  "tiers": {
    
  },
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
    {
      "name": [
        "minecraft:snowball",
        "minecraft:egg"
      ],
      "cooldown": {
        "seconds": 0.2
      }
    },
    {
      "name": "minecraft:snowball",
      "stack_size": 64
    },
    {
      "name": [
        "minecraft:mushroom_stew",
        "minecraft:rabbit_stew",
        "minecraft:beetroot_soup",
        "minecraft:suspicious_stew",
        "minecraft:potion",
        "minecraft:splash_potion",
        "minecraft:lingering_potion",
        "minecraft:milk_bucket",
        "minecraft:honey_bottle",
        "minecraft:ominous_bottle"
      ],
      "use_duration": 20
    },
    {
      "name": "minecraft:potion",
      "stack_size": 16
    },
    {
      "name": [
        "minecraft:golden_sword",
        "minecraft:golden_shovel",
        "minecraft:golden_axe",
        "minecraft:golden_pickaxe",
        "minecraft:golden_hoe",
        "combatify:golden_knife",
        "combatify:golden_longsword",
        "combatify:golden_shield"
      ],
      "tier": "better_gold"
    },
    {
      "name": [
        "minecraft:golden_helmet",
        "minecraft:golden_chestplate",
        "minecraft:golden_leggings",
        "minecraft:golden_boots",
        "minecraft:golden_horse_armor"
      ],
      "armor_information": {
        "armor": {
          "helmet": 2,
          "chestplate": 6,
          "leggings": 5,
          "boots": 2,
          "any": 7
        },
        "armor_toughness": 2,
        "durability": {
          "helmet": 320,
          "chestplate": 496,
          "leggings": 380,
          "boots": 336,
          "any": 556
        }
      }
    },
    {
      "name": [
        "minecraft:iron_helmet",
        "minecraft:iron_chestplate",
        "minecraft:iron_leggings",
        "minecraft:iron_boots",
        "minecraft:iron_horse_armor"
      ],
      "armor_information": {
        "armor_toughness": 1
      }
    }
  ],
  "weapon_types": [
    
  ],
  "blocking_types": [

  ],
  "tiers": {
    "better_gold": {
      "base_tier": "gold",
      "uses": 536,
      "damage_bonus": 1,
      "mining_speed": 15.0,
      "mining_level": 2,
      "incorrect_blocks": "#minecraft:incorrect_for_iron_tool"
    }
  },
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
  ]
}
```
This particular config gives golden tools a better tier which is balanced around being an alternative to Diamond which is better in some ways and worse in others, as well as giving golden and iron armor better stats.
```json
{
  "items": [
    {
      "name": [
        "minecraft:snowball",
        "minecraft:egg"
      ],
      "cooldown": {
        "seconds": 0.2
      }
    },
    {
      "name": "minecraft:snowball",
      "stack_size": 64
    },
    {
      "name": [
        "minecraft:mushroom_stew",
        "minecraft:rabbit_stew",
        "minecraft:beetroot_soup",
        "minecraft:suspicious_stew",
        "minecraft:potion",
        "minecraft:splash_potion",
        "minecraft:lingering_potion",
        "minecraft:milk_bucket",
        "minecraft:honey_bottle",
        "minecraft:ominous_bottle"
      ],
      "use_duration": 20
    },
    {
      "name": "minecraft:potion",
      "stack_size": 16
    }
  ],
  "weapon_types": [

  ],
  "blocking_types": [

  ],
  "tiers": {
    
  },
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
  "armor_calculation": "div[min(P,max(div[P/5],mul[P*sub{1-div[mul[2*D]/add{mul[7*T]+max(mul[4*P],30)}]}]))/min(mul[25*max(div[P/20],1)],add{add{P+div[P/8]}+2.5})]enchant:pow<0.945^E>"
}
```
This config simply adds new armor calculations I made myself, which balance out lower tiers by making them better than they were before while making higher tiers worse than they were before.