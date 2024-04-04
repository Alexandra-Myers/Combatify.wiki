# Combatify Items config and you

The Combatify Items config is located in config/combatify/combatify-items.json and is used to configure stack size, attack damage, attack speed, attack reach, and attack charged reach.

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
      "cooldown": 2,
      "cooldown_after": true,
      "weapon_type": "axe",
      "blocking_type": "sword",
      "damage_protection": 65,
      "block_knockback_resistance": 0.1,
      "enchantment_level": 20,
      "is_enchantable": true,
      "has_sword_enchants": true,
      "use_duration": 100,
      "armor_piercing": 0.6,
      "can_sweep": true,
      "sword_enchants_from_enchanting": true,
      "durability": 250,
      "tier": "wood"
    },
    {
      "name": [
        "foo:also_real_item",
        "foo:fake_item"
      ],
      "weapon_type": "potion",
      "tier": "foo"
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
      "has_sword_enchants": false,
      "armor_piercing": 0.1,
      "can_sweep": false
    },
    {
      "name": "potion",
      "tierable": false,
      "damage_offset": 4,
      "speed": 2.25,
      "reach": 3,
      "has_sword_enchants": true,
      "can_sweep": true,
      "sword_enchants_from_enchanting": true
    }
  ],
  "blocking_types": [
    {
      "name": "foo",
      "class": "net.atlas.combatify.util.TestBlockingType",
      "require_full_charge": false,
      "is_tool": true,
      "can_block_hit": false,
      "can_crouch_block": true,
      "can_be_disabled": false,
      "default_kb_mechanics": false,
      "requires_sword_blocking": false
    }
  ],
  "tiers": [
    {
      "name": "foo",
      "base_tier": "gold",
      "uses": 256,
      "mining_speed": 15.0,
      "damage_bonus": 2,
      "mining_level": 4,
      "enchant_level": 40,
      "repair_ingredient": "foo:great_repair_ingredient"
    }
  ]
}
```

### Items

The JSON Array `items` is required, but it can be empty.
The JSON Objects in the array include the following elements:
1. `name`: Required for a valid config option, cannot be `minecraft:air` but can be any other value so long as it is a valid resource location for an item. (including modded items) 
   * This is the only required element for the config to work.
   * Can be a JSON Array containing the names of multiple items, for these items all of the changes made here will apply. Example: making 10 items all have a weapon type of sword.
2. `damage`: Defines the total attack damage dealt by the item.
3. `speed`: Defines the total attack speed of the item.
4. `reach`: Defines the fast hit reach of the item.
5. `charged_reach`: Defines the reach gained in a charged hit. (200% charge)
6. `weapon_type`: Defines the Weapon Type used by the item, as of yet only ones which exist by default can be used. (Not case-sensitive, can be any existing weapon type)
7. `blocking_type`: Defines the Blocking Type used by the item. Must already be registered. (Blocking Types added through config will be registered at this point)
8. `cooldown`: Defines the cooldown of the item, will apply no matter what.
   * Cannot be used on its own.
9. `cooldown_after`: Defines whether the cooldown will apply upon item use or after the item is released.
   * Required if `cooldown` was modified, unused if cooldown is not applied.
10. `damage_protection`: Defines the damage protection of an item provided it can defend from attacks. Will be in a percentage if the Blocking Type is a percentage, otherwise is an absolute value.
11. `block_knockback_resistance`: Defines the knockback resistance of an item provided it can defend from attacks. Must be between 0 and 1.
12. `enchantment_level`: Defines the power with which an item can be enchanted. For example, Netherite items have 15, while Gold has 22.
13. `is_enchantable`: Defines if the item can be enchanted. If enchantment_level is not set and the item does not already have an enchantment level, the default enchantment level is 14.
14. `has_sword_enchants`: Allows for an item to be enchanted with every sword enchantment if true.
15. `use_duration`: Defines the use duration of an item, or for how many ticks it can be used.
16. `armor_piercing`: Defines the percentage, as a decimal, of which an item will pierce through armour.
17. `can_sweep`: Defines whether or not an item can sweep without needing Sweeping Edge.
18. `sword_enchants_from_enchanting`: Defines whether or not an item can gain sword enchants through enchanting.
19. `durability`: Defines the durability of this item.
20. `tier`: Defines the tier of this item. Can be either one which exists in vanilla (`wood`, `stone`, `gold`, `iron`, `diamond`, or `netherite`) or one added via the items config itself.
 
### Weapon Types

The JSON Array `weapon_types` is required, but it can be empty.
The JSON Objects in the array include the following elements:
1. `name`: Identifies what weapon type is being customized or added (Not case-sensitive). If it is new (Not SWORD, LONGSWORD, AXE, PICKAXE, HOE, SHOVEL, KNIFE, TRIDENT, or MACE), **must** contain `damage_offset`, `speed`, and `reach`.
   * This is the required for the config to work.
2. `damage_offset`: The offset of damage which this weapon will deal, added onto the damage bonus from the item's tier. (if applicable)
3. `speed`: Attack Speed of all weapons of this type.
4. `reach`: Attack Reach of all weapons of this type.
5. `charged_reach`: Charged Reach Bonus for all weapons of this type.
6. `tierable`: Defines whether or not `damage_offset` has a tier apply.
   * This is the required for the config to work.
7. `blocking_type`: Defines the Blocking Type to apply to weapons of this Weapon Type. Must already be registered. (Blocking Types added through config will be registered at this point)
8. `has_sword_enchants`: Allows for every item of this Weapon Type to be enchanted with every sword enchantment if true.
9. `armor_piercing`: Defines the percentage, as a decimal, of which items of this type will pierce through armour.
10. `can_sweep`: Defines whether or not items belonging to this weapon type can sweep without needing Sweeping Edge.
11. `sword_enchants_from_enchanting`: Defines whether or not items belonging to this weapon type can gain sword enchants through enchanting.

### Blocking Types

The JSON Array `blocking_types` is required, but it can be empty.
The JSON Objects in the array include the following elements:
1. `name`: Identifies what blocking type is being added / edited. CANNOT BE "empty" OR "blank". (Not case-sensitive)
   * This is the required for the config to work.
2. `class`: The binary name of the class this Blocking Type inherits the function of. Must extend BlockingType but the functionality is yours to choose.
   * This is required if you are adding a Blocking Type that does not already exist.
3. `require_full_charge`: Whether this Blocking Type will require a charge if the config for that is enabled.
4. `is_tool`: Whether this Blocking Type will be considered a tool. Triggers the sword blocking animation and affects opponent knockback.
5. `can_block_hit`: Whether this Blocking Type can attack blocks while guarding.
6. `can_crouch_block`: Whether this Blocking Type will let you crouch-block.
7. `can_be_disabled`: Whether this Blocking Type can be disabled.
8. `default_kb_mechanics`: Whether this Blocking Type will have the standard Knockback Resistance functionality (adding it onto the base Knockback Resistance) or will instead only apply if the Knockback Resistance granted is greater than the Knockback Resistance you have already.
9. `requires_sword_blocking`: Whether this Blocking Type will require Sword Blocking to be enabled to show its stats.
10. `has_shield_delay`: Whether this Blocking Type will have shield delay if it is above 0

### Tiers

The JSON Array `tiers` is required, but it can be empty.
The JSON Objects in the array include the following elements:
1. `name`: Identifies what tier is being added. (Not case-sensitive)
   * This is the required for the config to work.
2. `base_tier`: Identifies the tier this is based on. Can either be a tier defined prior in the config to this one, or a vanilla one (`wood`, `stone`, `gold`, `iron`, `diamond`, or `netherite`).
   * This is the required for the config to work.
3. `uses`: The durability of items belonging to this tier.
4. `mining_speed`: The speed at which items of this tier mine.
5. `damage_bonus`: The damage items of this tier have on top of the weapon type's damage and base damage.
6. `mining_level`: Chooses both the tag for incompatible blocks of this tier, and impacts formulas for blocking and weapon types.
7. `enchant_level`: Defines the power with which an item of this tier can be enchanted.
8. `repair_ingredient`: Defines the repair item for items of this tier.

## Default Config

```json
{
  "items": [
    {
      "name": [
        "minecraft:snowball",
        "minecraft:egg"
      ],
      "cooldown": 4,
      "cooldown_after": false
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
        "minecraft:honey_bottle"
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
  "tiers": [
    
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
      "cooldown": 4,
      "cooldown_after": false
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
        "minecraft:honey_bottle"
      ],
      "use_duration": 20
    },
    {
      "name": "minecraft:potion",
      "stack_size": 16
    }
  ],
  "weapon_types": [
    {
      "name": "hoe",
      "tierable": true,
      "has_sword_enchants": true
    }
  ],
  "blocking_types": [

  ],
  "tiers": [
    
  ]
}
```
This particular config simply adds sword enchantments to the hoe. Nothing else. This is something which befits the hoe's nature as a weapon in this combat system, and matches the same being true for the axe by default.
```json
{
  "items": [
    {
      "name": [
        "minecraft:snowball",
        "minecraft:egg"
      ],
      "cooldown": 4,
      "cooldown_after": false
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
        "minecraft:honey_bottle"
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
    }
  ],
  "weapon_types": [
    
  ],
  "blocking_types": [

  ],
  "tiers": [
    {
      "name": "better_gold",
      "base_tier": "gold",
      "uses": 512,
      "damage_bonus": 1,
      "mining_speed": 15.0,
      "mining_level": 2
    }
  ]
}
```
This particular config simply gives golden tools a better tier which is balanced around being an alternative to Diamond which is better in some ways and worse in others.