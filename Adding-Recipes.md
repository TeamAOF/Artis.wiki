There are two primary ways of adding recipes: through recipe JSONs and through LibCD tweakers. Each work similar to vanilla crafting table recipes, but with key differences to account for the catalyst slot.

## About Catalysts

Catalysts are placed in a special slot of an Artis table, right below the arrow in the gui. These can be used to give an additional cost to the recipe outside the actual pattern. This cost can be in a number of a certain item, durability from a certain tool, or something else entirely. Catalysts are made up of both an ingredient and a number of the cost to be extracted. This cost can be extracted in various ways. For a cost of 5:
- if the item is a basic item, the table will consume 5 of that item.
- if the item has durability, the table will consume 5 durability from that item.
- mods may define their own behavior for costs, so a battery catalyst may consume 5 energy from that battery

## JSON
The `type` field in a recipe JSON will be the ID of the table immediately appended with `_shaped` or `_shapeless`, depending on which type of recipe you would like to create. Patterns and keys are set up as normal, but patterns have width and height limits based on the dimensions of the table instead of the standard 3x3.

The key difference in an Artis recipe is the existence of the `catalyst` and `cost` fields. The `catalyst` field takes a standard ingredient, and `cost` takes a number. These are used for the catalyst and its cost as described above.

## LibCD (**_Removed in versions past 1.4.0. LibCD has been discontinued, do NOT rely on it._**)
Tables are accessed through the LibCD import system, with separate imports for each table. The import string must be `artis.ArtisTweaker@` followed by the ID of the table. For a table named `artis:test_table`, you would create a variable `var TableTweaker = libcd.import("artis.ArtisTweaker@libcd:test_table");`. After that, you can call that table's tweaker `addShaped`, `addDictShaped`, and `addShapeless` methods, like the standard `RecipeTweaker.addShaped`, `RecipeTweaker.addDictShaped`, and `RecipeTweaker.addShapeless` methods. Each of the methods have an additional `Object` ingredient and `int` cost parameter to set catalyst requirements. The catalyst ingredient and cost are used as described above.

## Sample Code
Both of these sample code sets will be for a table registered as `artis:test_table`.

At file `data/artis/recipes/crafting_test.json`:
```json
{
   "type": "artis:test_table_shaped",
   "pattern": [
     "####",
     "####"
   ],
   "key": {
     "#": {
       "item": "minecraft:iron_ingot"
     }
   },
   "result": {
     "item": "minecraft:iron_block",
     "count": 2
   },
   "catalyst": {
     "item": "minecraft:diamond_pickaxe"
   },
   "cost": 10
 } 
```

At file `data/artis/tweakers/tweaker_test.js`:
```js
var TableTweaker = libcd.require("artis.ArtisTweaker@artis:test_table");

TableTweaker.addShaped([["minecraft:iron_ingot", "minecraft:iron_ingot"],
                        ["minecraft:diamond", "minecraft:diamond"]],
                        "minecraft:diamond@4", "minecraft:diamond_pickaxe", 3);
```