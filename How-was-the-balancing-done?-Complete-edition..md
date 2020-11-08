Steam doesn't allow me to put the full explanation in the mod description because of the character limit.

## How was the balancing done?
My idea was to balance around LWM's Deep Storage original balance. The original author put close attention to balancing details, but most mods ignored this and added highly unbalanced stuff, like a shelf capable of holding hundred of stacks with no delay. While it is possible to rebalance those mods to your liking ingame (thanks to Little White Mouse's excellent code), it was really tedious and often some things could get overlooked.

In order to assure a fair balance, I created categories for which all the storage buildings must fall. Specific buildings will have more than one category, but they will always have at least one.

### Storage Categories

The categories are as follows:

- General: Stores anything, but will be often limited in amount and mass. - Big (vanilla) shelves and boxes go here.
- Food: Stores food.
  - Meals: Prepared food - Meal tray.
  - Vegetables: Stores vegetarian food.
  - Corpses: Stores corpses. - Meat Hook
- Loose: Stores items that are tiny per piece and normally used in bulk. - Usually these storages will benefit from not having variety in it.
  - Soft Loose: Dry and Light items like plant matter and kibble - This one is for Hampers and bags.
  - Hard Loose: Humid or Hard items like gold and (modded) compost. Includes soft loose. - This one is for things like pots.
  - Heavy Loose: Heavy items mostly, like gold and jade. These will not include soft loose necessarily. - This one is for things like metal barrels.
- Small items: items that are tiny per piece and not necessarily used in bulk. Food and drugs go here. - This is for small shelves.
- Medical: Medicine and drugs. - This one is for specialized buildings like the medicine cabinet.
- Big items: stone blocks, steel, plasteel. Etc.. These go in pallets.
- Toosable items: Anything that goes into a skip goes here too.
- Apparel: Stores Apparel.
  - Armor: Stores Armor Apparel.
- Weapons: Stores weapons.
- Piles: Stores only one kind of item but in great quantities.
- Drinkable items: Beer and modded drinks. - This one is for wooden barrels
- Chemicals: Chemfuel and modded chemicals. - This one is for tanks.

Mod only categories:
- (Vanilla Books Expanded or A Rimworld Of Magic) Papers: Books, newspapers and blueprints - This one is for bookshelves
- (Combat Extended OR Yayo's Combat 3) Ammo: Ammunition, make sure it doesn't catch fire.

As you can see, it is quite extensive. I added more stuff as I realized that I was facing a different type of storage.

### Research

At start I didn't want to add research projects, but I quickly realized that I needed to balance the progression of the storage buildings. It just doesn't make sense for 95% of the storage solutions to unlock when "Complex Furniture" got researched.

I decided to add 7 research projects of different costs. They are as follow
```
Neolithic               Medieval                Industrial
Neolithic Storage   -> Medieval Storage ->  Modern Storage.
                    -> Storage Boxes    ->  Cardboard Storage
                                            Industrial Storage
                                            Pallets
```

All of the industrial level storage requires Complex Furniture as well.

If, for some reason a research project wouldn't unlock anything, it will be removed.

Most storage buildings will require one (or more) of these research projects. Some will also require specific ones like machining or gun smithing.

### General idea of the new balance.

The rule of thumb for balancing is as follows: The more specific filters the building has, the more stacks it can hold. For example, a Wooden Barrel costs 50 wood and it holds 3 drinkable liquids (like beer), while a Wooden Crate B costs 40 wood but can only store 2 stacks of general items.

Loose type buildings will receive a harsh storing time penalty if there is a variety of items stored inside.

Liquids and Chemical buildings will receive an immense storing time penalty if there is a variety of items stored inside.

Also, the more stacks (per tile) a building can hold, the more expensive it gets. Late game storage like Industrial Shelves cost about 750 steel and 1500 wood to build, but can store a massive amount of items.

Lastly, research requirements are also taken into consideration. Late game storage like Spacer Containers are very powerful, but require Fabrication research.

### Footprint changes

Some items in Simple Storage had problematic footprints. Tall structures would cover the space behind them even if said space was actually empty. This mod modifies the size of these buildings and offsets the texture to fix this and fit properly ingame. In general this meant that they are smaller ingame.

### ThingDefCategories AKA ingame categories

I decided against adding new in game categories, as it would make maintenance and updating very time consuming. I would have to make patches for almost all mods that add items. The only exception are Fertile Field resources. All of the resources in that mod are loose items (fertilizer, dirt, sand, etc), and so all of them went well together. In order to not clutter the description of loose type storage a lot adding all the individual thingDefs from Fertile Fields, I decided to add this category.

### Removed content

Some buildings in some mod were too problematic to balance around. This problem was mostly due to the small size of some buildings, or the redundancy of their existence. In some other cases, these buildings would have no items that fit in a vanilla game, so they are only added if a fitting mod is found. All the remove content has it's argument for removal in the notes inside the patches.