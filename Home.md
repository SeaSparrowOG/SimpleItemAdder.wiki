# Description
Simple Item Adder is an SKSE plugin that enables simple searching and retrieval of objects for Skyrim SE v1.6.1130+.
# Usage & Requirements
## Searching
There is no custom UI for this, as everything is handled through the console. Searches are conducted by writing the following console command: `sia lu <name> <type>`. Name is the name (or sub-name) of the form you want to find. Type is the type of the form you want to query. The following types are supported:

- WEAP
For weapons.
- ARMO
For armors.
- BOOK
For books.
- MISC
For misc objects.
- INGR
For ingredients.
- ALCI
For consumables, like potions, poisons, and foods.

Examples:
- `sia lu "iron" "weap"`              -> Finds all playable weapons with "iron" in the name.
- `sia lu "steel plate h" "Armo"` -> Finds all playable armor with "Steel Plate H" in the name.
- `sia lu "" "INGR"`                    -> Finds ALL ingredients.
##Filters
Filters are a neat way to narrow down results further. Filters are only applied BEFORE a search.  The syntax is `sia tf <filter>`. Filter is the name of the filter you want to toggle. If you ever want to reset all filters, you can do so by using sia tf reset.

Current filters:
- Weapons & Armor
 - Unique (does not allow multiples of the same enchant to show up)
 - Enchanted (does not allow enchanted items to show up)
OnlyEnchanted (Only allows enchanted items to show up)
- Books
OnlySpellTomes (Only allows spell tomes to show up)
- Consumables
 - OnlyPoisons (Only allows poisons to show up)
 - OnlyPotions (Only allows potions to show up)
 - OnlyFood (only allows food to show up)

Example: 
`sia tf OnlyEnchanted` -> `sia tf Unique` -> `sia lup "Boots" "Armo"` -> Finds all enchanted boots.
## Requirements
1. [SKSE](https://www.nexusmods.com/skyrimspecialedition/mods/30379)
2. [Address Library for SKSE Plugins](https://www.nexusmods.com/skyrimspecialedition/mods/32444)
3. [Custom Console](https://www.nexusmods.com/skyrimspecialedition/mods/113094)
## Updating inventory counts
The amount of each item added to the container may be changed at any point by running the `sia uc <num>` command, where num is the new number. Note that only values from 1 to 100 are valid.