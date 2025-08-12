**Printing Tables** are blocks that can perform a variety of functions related to books. They come in a normal and an Iron variant. Both are functionally identical, except the Iron variant can also accept XP fluid if a mod adding one is installed (see below).

Right-click a Printing Table to open its GUI. There is a 3x3 input grid, an additional input slot, and an output slot. All of these slots can be filled using hoppers or other item automation systems. In the input grid, slots can also be locked, similar to crafters.

There is also a mode toggle in the GUI that will specify how the Printing Table will operate. Depending on the mode, different recipes can be used:

- Binding Mode: Bind multiple Typewriter Pages (input grid) and a piece of leather (additional input slot) into a Written Book
- Cloning Mode:
  - Clone Typewriter Pages by placing a piece of paper in the input grid and the to-be-copied Typewriter Page in the additional input slot
  - Clone Book & Quills or Written Books by placing a Book & Quill in the input grid and the to-be-copied Book & Quill or Written Book in the additional input slot
  - Clone Big Books or Written Big Books by placing a Big Book in the input grid and the to-be-copied Big Book or Written Big Book in the additional input slot
  - Clone Enchanted Books by placing a Book in the input grid and the to-be-copied Enchanted Book in the additional input slot
- Merging Mode:
  - Merge multiple Book & Quills or Written Books into one by placing the to-be-merged books in the input grid and a Book & Quill in the additional input slot
  - Merge multiple Big Books or Written Big Books into one by placing the to-be-merged books in the input grid and a Big Book in the additional input slot

The cloning of Enchanted Books will also require XP. XP can be added by clicking on the XP bar, or (if an Iron Printing Table is used) by piping in another mod's XP fluid using your favorite mod's fluid pipes.

## Compatibility

### Tags

The accepted XP fluids are determined by the `c:experience` fluid tag. Any modded XP fluid should have this tag already.

The `bibliocraft:printing_table_cloning_blacklist` can be used to blacklist certain enchantments from being copied in the Printing Table. It is empty by default.

### Recipes

The Printing Table introduces a bunch of new recipe types.

The `bibliocraft:printing_table_binding_typewriter_pages` type is used for the binding recipe. Its JSON structure looks as follows:

```json5
{
  "type": "bibliocraft:printing_table_binding_typewriter_pages",
  // The recipe duration, in ticks.
  "duration": 200,
  // The ingredient used in binding.
  "ingredient": {
    "tag": "c:leathers"
  }
  // The page inputs and the result item are defined in code.
}
```

The `bibliocraft:printing_table_cloning` type is used for most cloning recipes. Its JSON structure looks as follows:

```json5
{
  "type": "bibliocraft:printing_table_cloning",
  // The list of data components to be copied during cloning.
  "data_components": [
    "bibliocraft:big_book_content"
  ],
  // The recipe duration, in ticks.
  "duration": 100,
  // The ingredients in the input grid.
  "ingredients": [
    {
      "item": "bibliocraft:big_book"
    }
  ],
  // The result item. Since this is a cloning recipe, this doubles as the additional input item in the right slot.
  // Setting data components here is supported only if the relevant data components are not used in the "data_components" list above.
  "result": {
    "count": 1,
    "id": "bibliocraft:big_book"
  }
}
```

The `bibliocraft:printing_table_cloning_with_enchantments` type is similar to regular cloning, but with a few differences. Its JSON structure looks as follows:

```json5
{
  "type": "bibliocraft:printing_table_cloning_with_enchantments",
  // Setting data components is not supported. However, the experience cost can be specified instead.
  // This is a number provider, meaning you could also use e.g. a constant value or a "minecraft:uniform" type value.
  "experience_cost": {
    "type": "bibliocraft:enchantment_levels",
    "data_component": "minecraft:stored_enchantments",
    // The cost of non-treasure enchantments, per level.
    "normal_cost": 1.0,
    // The cost of treasure enchantments, per level.
    "treasure_cost": 2.0
  },
  // Duration, ingredients and result are like their counterparts in "bibliocraft:printing_table_cloning" recipes.
  "duration": 600,
  "ingredients": [
    {
      "item": "minecraft:book"
    }
  ],
  "result": {
    "count": 1,
    "id": "minecraft:enchanted_book"
  }
}
```

The `bibliocraft:printing_table_merging` type is used for merging recipes. Its JSON structure looks as follows:

```json5
{
  "type": "bibliocraft:printing_table_merging",
  // A list of data component mergers. Specify data components and their respective merge methods here.
  "component_mergers": {
    // A merger for a data component. Each field of that component is merged using a specified merger. Valid values are:
    // - "first": Uses the first input's value.
    // - "last": Uses the last input's value.
    // - "min": Uses the minimum value of all inputs. Only works if the field is a number.
    // - "max": Uses the maximum value of all inputs. Only works if the field is a number.
    // - "append": Merges the values of all inputs into one list. Only works if the field is a list.
    // If "min", "max" or "append" is used for an incompatible type, or if no merger is specified for a field, "append" will be used for list fields, and "first" will be used for non-list fields.
    "bibliocraft:written_big_book_content": {
      "author": "first",
      "current_page": "first",
      "generation": "min",
      "pages": "append",
      "title": "first"
    }
  },
  // The recipe duration, in ticks.
  "duration": 200,
  // The ingredient in the additional input slot.
  "ingredient": {
    "item": "bibliocraft:big_book"
  },
  // The result item. Setting data components here is supported only if the relevant data components are not used in the "component_mergers" list above.
  "result": {
    "count": 1,
    "id": "bibliocraft:written_big_book"
  }
}
```