# Requirements
1. [SKSE](https://www.nexusmods.com/skyrimspecialedition/mods/30379)
2. [Address Library for SKSE Plugins](https://www.nexusmods.com/skyrimspecialedition/mods/32444)
3. [Custom Console](https://www.nexusmods.com/skyrimspecialedition/mods/113094)

Install like a normal mod.
# Usage
This mod introduces 2 new commands - `sia lup` and `sia tf`, short for `SimpleItemAdder LookupItem` and `SimpleItemAdder ToggleFilter`. The first command is used to look up items, and the second one can toggle filters for easier searching.
## LookupItem
The syntax is `sia lup <name> <category>`. Name is the name, or substring, of the item you want to query. You can instead type is "" to search all items in that category (like this: `sia lup "" <category>). 

Categories:
- weap (weapon)
- armo (armor)
- book (book)
- ingr (ingredient)
- misc (miscellaneous)
- alci (consumables)

Examples:
- `sia lup steel weap` (finds all steel weapons)
- `sia lup "steel sword" weap` (finds all steel sword weapons)
- `sia lup "" ingr` (finds all ingredients)
## ToggleFilter
The syntax is `sia tf <filter>`. Filter is the name of the filter you want to toggle. Filters can be toggled on or off at any point. If you ever want to reset all filters, you can do so by using `sia tf reset`.

Current filters:
- Weapons & Armor
 - Unique (does not allow multiples of the same enchant to show up)
 - Enchanted (does not allow enchanted items to show up)
 - OnlyEnchanted (Only allows enchanted items to show up)
- Books
 - OnlySpellTomes (Only allows spell tomes to show up)
- Consumables
 - OnlyPoisons (Only allows poisons to show up)
 - OnlyPotions (Only allows potions to show up)
 - OnlyFood (only allows food to show up)

Example: `sia tf OnlyEnchanted` -> `sia tf Unique` -> `sia lup "Boots" "Armo"` returns all enchanted boots.