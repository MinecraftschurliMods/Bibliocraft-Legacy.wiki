The **Bookcase** is a block that allows you to store up to 16 books and book-like items. It will be shown visually which slots the books sit in. Bookcases come in all wood variants.

Bookcases can be used in enchanting. Every book sitting in the bookcase will contribute 1/8 enchanting power. This means that a half-filled bookcase will count as 1 bookshelf, and a full bookcase will count as 2 bookshelves.

If a Redstone Book is added to the bookcase, it will emit a redstone signal based on the slot the Redstone Book resides in. The first slot will emit no power, the second slot will emit a signal of strength 1, the third slot will emit a signal of strength 2, etc., and the last slot will emit a signal of 15. The redstone signal is "weak", similar to e.g. the chest fill status, meaning it will only be picked up by a comparator.

## Compatibility

For pack developers, the list of accepted books is controlled by the `bibliocraft:bookcase_books` item tag. By default, it will contain the following items:

- All books in the `minecraft:bookshelf_books` and `minecraft:lectern_books` tags, notably:
  - Various books from Minecraft and Bibliocraft themselves
  - Ars Additions: Codex Entries
  - Ars Elemental: Elemental Caster Tomes
  - Ars Nouveau: Spell Books, Caster Tomes
  - Apothic Enchanting: Tomes
  - Computercraft: Printed Book
  - Iron's Spells 'n Spellbooks: Spell Books
  - Occultism: Various books
- Various manuals and guide books from mods such as:
  - Patchouli (and Patchouli-using guidebooks from other mods)
  - Aether
  - Akashic Tome
  - Ars Nouveau
  - Auroral
  - Immersive Engineering
  - Mahou Tsukai
  - Modonomicon
  - Securitycraft
- Miscellaneous books:
  - Chipped: Alchemy Book
  - Cooking for Blockheads: Crafting Book, Recipe Book
  - Corail Tombstone: various books
  - FTB Quests: Quest Book
  - Minecolonies: Ancient Tome
  - Railcraft: Routing Table Book
  - Silent Gear: Blueprint Book
  - Spice of Life Carrot Edition: Food Book

This list may not be complete, as we tend to forget to update this list sometimes. If you want to see an item added by default, feel free to open an [issue](https://github.com/MinecraftschurliMods/Bibliocraft-Legacy/issues).