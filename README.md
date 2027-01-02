# HyAtlas

![HyAtlas](screenshots/01.png)

**[Download HyAtlas v0.11-Alpha for Minecraft 26.3](https://github.com/yasinbugra84/HyAtlas/releases/download/v0.11-Alpha/hyatlas-v0.11-Alpha%2Bmc26.3.jar)** · **[Download HyAtlas v0.11-Alpha for Minecraft 26.4](https://github.com/yasinbugra84/HyAtlas/releases/download/v0.11-Alpha/hyatlas-v0.11-Alpha%2Bmc26.4.jar)** (Fabric). Put it in your `mods` folder together with Fabric API.

This is an alpha: expect some rough edges. The mod is free and closed source.

**HyAtlas was called SkyAtlas until v0.10.** If you come from it, delete the old `skyatlas-…jar` from your `mods` folder; your settings are taken over at the first start.

**An all-in-one helper for Hypixel SkyBlock.** Prices, items, profit and progress are shown in the game, where you need them. Every feature can be turned on or off, and everything on the screen can be moved and resized.

- **You play, not the mod.** Every action comes from your own key press or click, and one press is one click.
- **No ESP.** Mobs are outlined only while they are in sight, never through walls. Fixed places, such as waypoints, dungeon doors and secrets, and last seen spots, can also show through walls.
- **Start here:** `/ha` opens the settings, `/ha gui` moves what is on the screen. The keys are in Minecraft's Controls under "HyAtlas keys".

Features marked **(new)** are still being tested in the game. They are in the *Experimental* section of the settings.

**Contents:** [Settings and themes](#settings-and-themes) · [Item tooltip](#item-tooltip) · [Items in slots](#items-in-slots) · [Prices and value](#prices-and-value) · [Bazaar](#bazaar) · [Auction House](#auction-house) · [Museum, accessories and reforges](#museum-accessories-and-reforges) · [Storage](#storage) · [Inventory](#inventory) · [Recipes](#recipes) · [Profit trackers](#profit-trackers) · [Garden](#garden) · [Greenhouse](#greenhouse) · [Shards and fusion](#shards-and-fusion) · [Mining](#mining) · [Foraging](#foraging) · [Fishing](#fishing) · [Hunting](#hunting) · [Critter Safari](#critter-safari) · [Slayer](#slayer) · [Combat](#combat) · [Dungeons](#dungeons) · [The Rift](#the-rift) · [Events](#events) · [Warp map](#warp-map) · [Waypoints and highlights](#waypoints-and-highlights) · [Scoreboard, tab list and bars](#scoreboard-tab-list-and-bars) · [Chat](#chat) · [Profile viewer](#profile-viewer) · [Cosmetics and visuals](#cosmetics-and-visuals) · [Commands](#commands) · [Requirements](#requirements) · [Credits](#credits) · [Bugs and ideas](#bugs-and-ideas)

---

## Settings and themes

![Settings](screenshots/02.jpg)

- Over 500 switches on one screen, sorted into sections. The search finds a setting by its name, its description or its choices, and forgives typing mistakes.
- "Modified" shows what you changed. One button resets a setting, a section or all of them.
- Every highlight, waypoint and warning has its own switch and, where it is drawn, its own color.
- **Screen editor** (`/ha gui`): drag, resize and snap every box to an edge, keep a layout for each island, and hide all but the boxes you choose with one key.

![Themes](screenshots/03.jpg)

- **Themes** for menus, tooltips and the screen: five dragon frames (the Black Dragon's is the newest), a classic one and one without a frame, or your own colors and opacity. Dragon frames can move, with flames, sparks and light.
- **Theme screen** (`/ha theme`): it opens over the game and shows each theme as you pick it. Save, name, copy and paste your own.
- Share a theme with `/ha theme export` and `/ha theme import`.
- **A setup with a live preview** the first time you play, and any time with `/ha setup`: how much is on, what you play and which parts of it, your theme, the place and size of your boxes, items and menus, the chat and alerts, and your keys. Every click is seen at once beside it.
- **Share all your settings** as one text, with the places of the boxes and your highlights: "Copy all my settings" on the first settings page, or `/ha settings copy` and `/ha settings paste`. `/ha settings undo` brings yours back.
- A chat line tells you when a newer HyAtlas is out for your Minecraft, with a click to its page. Nothing is downloaded by itself.
- The question goes to GitHub, says nothing about you, and can be turned off.
- Newer lists of mobs, places and the like are read from HyAtlas's server without a new version. Nothing about you is sent, and it can be turned off.

## Item tooltip

![Tooltip](screenshots/04.jpg)

- Stats, gemstones, enchants, abilities and prices in sections, with the item's picture and price at the top. Stats stand in rows, each bonus in a box of its own color.
- Each section shows always, only with a key (**Shift**, **Alt** or **Control**), or never. `/ha layout` changes their order.
- **Enchants** as tags, colored by level: normal, one below the maximum, maximum and ultimate. The best ones can have a chroma color.
- **A small picture for every enchant**, which shows what it does: a skull for Smite, two presents for Karma, each crop for its Turbo.
- **Missing enchants** and those below their maximum, with book prices.
- **Upgrades:** stars and master stars with the cost of the missing ones, recombobulator, books, gemstone slots, drill and rod parts.
- **Pets:** stats now and at the maximum level, total XP, held item, candy and Pet Score.
- **Museum:** whether the item is donated, and the XP it gives.
- **Aging items:** how long a Bottle of Jyrre, Dark Cacao Truffle or Moby-Duck must still be carried, and which New Year Cakes your bag lacks.
- **Quality** of a dungeon drop, out of 50 **(new)**, and the day the item was created.
- Two styles: **Modern** with boxes and pictures, or **Classic** as plain text, no wider than the game's own lines.
- Stat icons and colors of your own, a rarity-colored background and frame, and long tooltips that scroll.

## Items in slots

![Slots](screenshots/05.jpg)

- Rarity colors behind items in menus, sacks and on the hotbar, as a fill, a border, a gradient or a circle.
- **Labels:** pet level, enchant and its level on books, minion tier, attribute level, HOTM and HOTF perk levels, skill and collection levels, and overflow skill levels.
- **Enchanted books:** a cover in the color of what the enchant goes on, with its picture, a short name and a gold frame at the top level. They work with any resource pack.
- **Marks:** Tier Boost, Exp Share, Pet Candy in the Auction House, and drill fuel as a bar.
- Your arrows on the SkyBlock Menu while you hold a bow, shortened from 1,000 on.
- Museum colors in the salvage menu, and your essence on each slot of the Essence Guide.

## Prices and value

- Bazaar buy and sell, lowest BIN, NPC price, daily sales, and the median over the days you choose, with how far the price is from it. Bazaar and auctions can use different days.
- **Estimated value** of an upgraded item, counted with its enchants, stars, books, gemstones and reforge.
- **Craft cost** and profit, with unit prices, down to the raw materials.
- **Worth of a container:** a chest, a backpack, your inventory or both sides of a trade.
- Coins per bit in the Bits Shop, with all items sold for bits listed beside every page.

## Bazaar

![Bazaar](screenshots/07.jpg)

- **Your orders** colored: first in line, shared or outbid, and gold when filled. Each of the four colors is yours to choose. A chat line tells when one falls behind or is filled, and a click on it opens your orders.
- **Sales history:** what you sold today, in 7 or in 30 days, item by item and day by day, from the Bazaar and the Auction House (`/sales`).
- **Order summary** beside your orders: coins still on sale and ready to claim, and how many orders are first in line or behind.
- **Selling cheap?** A warning before you place a sell offer far under the median price.
- **Your own BINs** marked in Manage Auctions when somebody asks less.
- **Search screen** with item icons, suggestions and recent searches, in place of the sign. It also works for the Auction House and the Museum. Recent searches stay beside the Bazaar, one click away.
- **Number box** in place of the amount and price signs, and a "max order" button.
- The daily limit and what is left of it.

![Flips](screenshots/08.jpg)

- **Flips:** a sortable table of Bazaar flips, craft flips, and flips between the Bazaar and NPC shops, with limits for margin and daily sales. Your Bazaar Flipper tax is counted.
- **Craft flips** can include auction items and count ingredients as crafted too.
- **Kat flips:** level 1 pets worth upgrading at Kat, with the cost, the time, and the profit in all and for a day.

## Auction House

![Auction House](screenshots/09.jpg)

- Auctions you lead or were outbid on are marked.
- Price advice when you list an item: lowest BIN, median and the estimate with its upgrades. One button sets the same price as last time.
- A warning when the lowest BIN is far over its median.
- Pets with candy used carry a mark with the count.

## Museum, accessories and reforges

![Museum](screenshots/10.jpg)

![Accessories and reforges](screenshots/10b.jpg)

- **Museum:** the missing donations that give XP most cheaply, and what the next milestones cost.
- **Accessories:** the cheapest ways to more Accessory Power, up to a target you type in. Upgrades count only the material you still need, and recombobulators can be included.
- **You already have it:** both lists first show what of the missing items lies in your own storage, and take you to it.
- **Power Stones:** the ones you have not learned, with what they cost to learn.
- **Reforges:** what each reforge gives the item, with the price of its stone. Sort them by any stat.

## Storage

![Everything you own](screenshots/11.jpg)

- **Everything you own on one screen** (`/ha items`): sacks, runes, essence, ender chest, backpacks, inventory, pets, shards, accessory bag, museum and island chests. Search it, sort it, see values and where each item is.

![Ender chest and backpacks](screenshots/12.jpg)

- **Ender chest and backpacks together:** all pages on one scrolling screen, with search, your own names and the worth of each page.

![Sacks](screenshots/12b.jpg)

- **Sacks:** the most valuable items beside them. Left-click shows where an item is, right-click takes it out.
- **Tab after `/gfs`:** completes the items in your sacks, then how many.

## Inventory

![Inventory](screenshots/13.jpg)

- Your equipment beside the player, and command buttons of your own around the inventory or every menu, in rows above and below and columns at both sides.
- **Protection:** favorite items that cannot be dropped, sold, traded or salvaged, and locked slots. The drop key still works for class abilities in dungeons.
- **Highlighted items:** the items on your list always glow in your inventory, chests, ender chest and backpacks, each in its own color. Press **Y** over an item to add it or take it off.
- **Stats Tuning:** how many points each stat has, on the stat itself.
- **Restock list:** how many of an item you want on you. One click takes what is missing out of your sacks.
- **Linked slots:** tie a hotbar slot to an inventory slot, then Shift + click swaps the two.
- **Item log:** what came in and went out, with sacks, essence and fusions.
- **Anvil helper:** books that can be combined are marked.
- The mouse stays where it was between menus, and potion effects beside the inventory can be hidden.
- A key to open the Loadouts menu, and one for each loadout in it, written on the loadout.

## Recipes

![Recipes](screenshots/14.jpg)

- **Recipe browser** for every item: recipes, uses and drops in one place, with **R** and **U** on any item. Drops show their chance and one in how many, and all an item drops from is in one list. Tooltips name the collection or level a recipe needs. It opens from the green recipe book too.
- **Item list** beside menus, with categories, search and bookmarks. A double click on the search box highlights the matches in the open menu.
- **Craft helper:** the whole tree of an item, what you own and what is missing. Pin it to the screen. Every missing ingredient says where it is, with a button to your sacks, your storage, the Bazaar or the Auction House.
- After a Supercraft, a chat button takes the item from your sacks.
- `/wiki` opens the page of the item in your hand.

## Profit trackers

![Trackers](screenshots/15.jpg)

Each tracker shows its time, coins per hour, the items with their worth, and a total. It counts the session and the whole profile, and one button switches between Instant Sell, Sell Order and median prices. Trackers can pause while you are AFK, and hide on another island until you gain something there. The Slayer box goes away when you stop fighting. Your own gear is never counted as a drop. All of them count from the same source as the item log, each item in the form it came in, with essence and shards.

| Area | Trackers |
| --- | --- |
| Farming | Crops, pests, Garden visitors |
| Foraging | By tree and grove, on every foraging island |
| Mining | Dwarven Mines, Crystal Hollows, Crystal Nucleus, Glacite Tunnels, gravel, sand, End Stone, Obsidian, Deep Caverns by layer |
| Fishing | Water and lava apart, with sea creatures and Double Hooks |
| Hunting | Shards, honey, Critter Safari |
| Combat | Slayers, each boss apart, Zealots, Ender Nodes, dragons, Ghosts |
| Events and others | Rift, Mythological Ritual **(new)**, Trapper **(new)**, Frozen Treasures **(new)**, gifts |
| Progress | Pet XP, skill XP, collections **(new)**: XP per hour and time to the next level |

## Garden

![Garden](screenshots/16.jpg)

- **Plot map** beside the inventory: every plot with its pests, and a click teleports there.
- **Pest alerts:** the plot in big letters, a sound, borders around infested plots and a key that warps there.
- **Pest gear:** says when to put on your pest loadout and when to go back to your farming one.
- **Pest hunting:** a beam where the vacuum's trail points, a timer for the next pest, and what each spray draws.
- **Farming:** yaw and pitch, blocks per second, the right speed for each crop with an alert at the wrong one, and a mouse lock that can follow your farming tool.
- **Home keys:** one key sets your Garden home where you stand, one takes you back to it.
- **Vinyls** show the crop of the pest they call.
- **Composter:** what is in it, when it runs out, an alert when it is empty, and the cheapest things to fill it with.

- **Visitors:** what they ask for against what you own, the cost of the rest, and the coins per brass.
- **Rare visitor gifts:** a rare gift turns the offer gold, and refusing it takes two clicks.
- **Crop milestones:** when your crop's next milestone comes at your pace.
- Accept Offer turns green or red, by whether the offer is worth it. A recipe button stands in the middle.
- A shopping list beside the Bazaar, with the amount filled in, and a warning when the queue is full.

## Greenhouse

![Greenhouse](screenshots/18.jpg)

![The layout on the Greenhouse](screenshots/18b.jpg)

- Pick one of forty mutations. The layout with the most empty slots it can sprout on is worked out for you.
- See the plants and soil it needs, a map of the layout, and how many sprout each cycle.
- The layout is drawn on the Greenhouse itself: the plant's color on each slot, green for the slots that stay empty, red where the soil is wrong.
- Growing mutations the mod does not know can be named with a key, once for each look.
- The plants still to put down and the mutations that will sprout stand see-through in their places. A slot's box goes away once the right plant is there, a wrong crop turns red, and a counter shows how many are planted.
- **Greenhouse timer:** look at a plant once with the Plant Diagnostics Tool, and a box shows when it is ready, with an alert on any island.
- **Best harvest tool:** beside the Plant Diagnostics menu, the farming tools by the coins they bring out of that plant, with your own tools' Fortune.
- Sort mutations by profit or setup cost, see how soon a layout pays for itself, and use a shopping list that counts your inventory, sacks and what is planted.

- **DNA sequencing solver:** outlines the two strands to swap next, in the fewest moves.

## Shards and fusion

![Fusion](screenshots/20.jpg)

- **Fusion Machine panel:** the most profitable fusions, by profit, profit per shard or price. List only profitable ones, or only those of shards you have.
- **Step by step:** the cheapest way to a shard drawn as a tree, with what to buy, what you have and the cost against buying it.
- **Owned and Missing:** one button lists only what your own shards can make, the other the shards your attributes still need, each with its cheapest way.
- **Repeat key:** one press repeats the previous fusion, the next confirms it.

![Attribute Menu](screenshots/21.jpg)

- **Attribute Menu:** the shards you still need, by cost or by how many are missing, and whether to fuse or buy each.

![Hunting Box](screenshots/21b.jpg)

- **Hunting Box:** all pages in one list, with the worth of each shard. Those above their median are framed, from the worth or the number of shards you choose, and those to sell are tagged.
- Shard tooltips tell whether to keep or sell, and whether the price is good.

## Mining

- **Crystal Hollows map** with the places found, also from coordinates in chat, their waypoints, and treasure chests marked with a line to them.
- **Share Crystal Hollows places** (Experimental, off by default): places other HyAtlas players in your lobby found show on your map, and yours on theirs. While on, HyAtlas's server is told your Minecraft account, the lobby's code and the places' coordinates; the others do not see who found a place.
- **Solvers:** Metal Detector, Wishing Compass, Fossil Excavator, Puzzler and Fetchur.
- **Commissions:** progress on the scoreboard, colors in the menu, an alert when one is done, and waypoints to Emissaries and places.
- **Glacite Mineshafts:** the shaft's kind, corpse places, the profit of each corpse, a shaft counter and a cold warning.
- **Pickobulus:** the blocks it will break, before you use it.
- **Alerts:** low drill fuel, a finished Forge, Golden and Diamond Goblins.
- **Marked in sight:** Raffle Tickets, glowing mushrooms and Ender Nodes.
- Perk levels in the Heart of the Mountain and Heart of the Forest, and treasure chest messages in one line.
- **Perks:** what the next ten levels cost together, and what all levels up to the highest one cost.
- **Breaking bar (new):** a bar on the block you are mining fills as it breaks, with the seconds left. Or the block itself fills from below.

## Foraging

![Foraging](screenshots/23.jpg)

- **Sweep preview:** the logs your next hit takes.
- Tree progress on the screen, and a timber alert with a sound.
- The beacon tuning solver, with clicks on matched buttons held back.
- **Beacon alerts:** when a beacon can be tuned again, and a minute before its bonus ends.
- Short Tree Gift messages, and the pickup sound can be muted.
- Floor Drops of Moonglade and Torrhus are marked.

## Fishing

- A large bobber timer, and a line when the Flash enchant pulls a fish in at once.
- Titles and sounds for rare sea creatures, your own and nearby ones. Choose which.
- **Hotspots:** their edge as a clean ring, the exact place the Hotspot Radar points to, from one use, and a chat line with the buff and a button to share it.
- **Golden Fish:** an alert when one surfaces, and how many more hooks it takes.
- The area of the Totem of Corruption, off at first, and its time left.
- Trophy fish by tier, with those you have never caught.
- Sea creature messages shortened to the name.

## Hunting

- **Lasso:** the stamina of the mob on it, with a REEL sound.
- **Honey trees:** timers and labels over them, with a message on other islands when one is ready.
- Critters highlighted in sight, each in its own color.
- **Trapper (new):** the animal and its place marked, a key to accept, and an alert when the next task is ready.

## Critter Safari

![Safari](screenshots/26.jpg)

- **One box** with the caught and missing critters of each biome, three run modes, biome times, objectives and a history of runs with averages and bests. A biome says when it is done.
- **Critters** in sight in their own colors, how many capsules one has escaped, and a preview of your throw with where it lands.
- **Floor Drops:** each one you see glows, with a guess of what it is, and stays marked through walls until it is picked up **(new)**. If you like, every place one can lie at is marked too, in the shape of the strings or with a box.
- **Hideyho:** a guide with the shortest walk past the hiding places, its last seen place, and a key to accept its game.
- **Hideonwall, Hideonfloor and Duplico:** their places, and where you saw one last.
- **Timers:** Litterbug, Doomspiral throws and Shyworm rests.
- **Marked places:** campfires, beehives, Rockmite mounds with their hits, Scrappy's food, and Snoozle and Troodon walls.
- **Alerts:** a Sparkling critter, a Macaw, an empty Birdfeeder, the cold and a new Starlyn Contest. The Sparkling and Macaw alerts have melodies of their own; text, color, size and volume are yours to set.
- **Sparkling critters:** a gold highlight, a line for the party, and a collection of those you caught (`/ha sparkling`).
- **Worth catching:** the price over each critter in sight, on Moonglade Marsh and Torrhus Canyon too, a glow color of its own for the best one if you want it, and a box with the best of the biome.
- **Critter times:** your best, last and median time for each critter.
- **Party:** who is in which biome and what they finished, shared through party chat. Off at first.
- **Escaped critters (new):** a mark where one that broke out of your capsule was last seen.
- Profit or loss of salvaging each shard, a warning for few capsules, and quiet chat.

## Slayer

- **Boss:** hitbox and a line to it, health bar, kill time and statistics of each fight. Choose whether other players' bosses show.
- **Before it:** kills left, a warning before it spawns, and your own minibosses.
- **Voidgloom:** beams, beacons, Yang Glyphs and Nukekubi skulls made clear, with timers, phases in big letters, and shield, Soulcry and weapon reminders. Other players' beacons, skulls and lasers can be left out, and a timer shows when Soulcry ends.
- **Blaze:** which dagger the Hellion Shield needs, fire pits and fire pillars.
- **Vampire:** Mania timer, Twinclaws warning and Steak Stake reminder.
- **Sven Packmaster V:** which Alpha Chief the boss is in, told by what that Chief does, with a line to the one to hit and big words for when to hit, when to wait and when to use the Pooch or Shaman Sword. Each of its nine alerts has a switch of its own.
- **Tarantula:** Egg Sacs with hits left, hatchlings, when the boss is invincible, and an alert to kill the hatchlings.
- **Revenant:** Atoned Horror TNT timers.
- **Cocoons:** a warning and the time left.
- XP to the next level, the RNG Meter, and the sounds of angry mobs muted.

## Combat

- DPS meter and armor stacks with the time until one is lost.
- **Abilities:** cooldowns on the screen and shaded on the items, with an alert when one is ready.
- **Orbs and flares:** the time left, your own and other players', with a warning when it ends.
- **Etherwarp:** the block you would land on, green or red.
- **Arachne:** the Callings and when she comes, over her altar. Your damage, your place in the last fight and what she dropped are in a box you can switch on.
- **Dojo (new):** a helper for each of Master Tao's seven tests, and a box with the time left, points, rank, your best and the next belt.
- Low arrow warning, with a sound.
- **Bestiary:** families colored by progress, a panel for each island, and kills to the next milestone. Up to three pinned mobs stay on the screen with kills per hour and the time left, and a click takes one off. Mobs not maxed are highlighted in sight. Your kills can be filled in without opening the menus **(new)**.

## Dungeons

- **Map:** room names, doors, secrets left in each room and the party's faces. The Spirit Leap menu shows the same map.
- **Score:** score and rank of the run, crypts, puzzles, deaths, the secrets S+ needs, and alerts at S and S+.
- **Splits:** the Blood Room, the way to the boss and each boss phase.
- **Blood Room:** when the Watcher is out of mobs, when the room is done, and the time since it opened.
- **Doors and keys:** Wither, Blood and Fairy doors, colored by whether you have the key, and dropped keys.
- **In sight only:** starred mobs, bats and the real Livid, with a line to it.
- **Bosses:** a line to Bonzo, and the time until each Terracotta on Floor VI comes back.
- **Secrets (new):** waypoints for the known chests, items, bats, essences and levers of the room you are in.

- **Puzzles:** Three Weirdos, Quiz, Higher Or Lower, Tic Tac Toe, Creeper Beams, Ice Fill, Ice Path, Boulder, Water Board and Teleport Maze. The next step is marked, nothing is clicked.
- **Floor VII:** where the Wither King's dragons come. Terminals and devices **(new)**, with wrong clicks held back.

- **Kuudra helpers (new):** the supply crates in sight and the spots they go to, a small map, a ring for the pearl throw with the moment to throw, which crate is missing and what to take instead, how far the Ballista is built, when to stun, and the time of each phase against your best. Off or on one by one under Experimental > Kuudra.
- **Reward chests:** the profit of each Dungeon and Kuudra chest, with or without the key, and the best one marked.
- **Croesus:** runs colored by whether they are opened or worth a key, with the profit of each chest on hover.
- **Party Finder:** groups as cards with levels and missing classes, colored by whether you can join.

## The Rift

- Enigma Souls you have not found, as waypoints.
- A warning when Rift Time runs low, and the Motes you earned.
- The Dance Room's orders in big letters.

## Events

- **Daily jobs (new):** beside the SkyBlock Menu, what is left to do today: Fetchur, the Puzzler, commissions, Kuudra, Crimson Isle minibosses, Faction Quests, bonus dungeon runs, Starlyn Contests, pets ready at Kat and more. Click one for the way to it. Each can be turned off.
- **Bingo (new):** this month's card on your screen with a tick on what is done, the nearest line in gold, and the goals left with their progress. Your place in each community goal stands on the card.
- **Chocolate Factory:** the best upgrade, production, what was made while you were away, each rabbit's level on it, and alerts for the barn, the Time Tower, stray rabbits and the Rabbit Hitman.
- **Chocolate Factory, more (new):** what to buy next with when you can and when it has paid for itself, and which Chocolate Shop item makes the most coins of your chocolate.
- **Hoppity:** eggs in sight, and the rabbits you are missing.
- **Stonks Auction:** an alert 5 minutes and 1 minute before it ends.
- **Share Hoppity eggs** (Experimental, off by default): the same for the eggs found in your lobby, with the same three things told to the server.
- **Gifts:** players you have not gifted yet, without ironman players if you like.
- **Year of the Seal:** where the Bouncy Beach Ball comes down, and how often you bounced it.
- **Jerry's Workshop (new):** Frozen Treasures highlighted.
- **Diana (new):** burrows in sight, a guess of the next one, and rare creature alerts, also for the party.
- **Carnival (new):** where to dig in Fruit Digging and the bomb risk, Zombie Shootout targets, and yellow fish in Catch a Fish.

- **Experimentation Table:** help for Chronomatron, Ultrasequencer and Superpairs. Wrong clicks can be held back, if you turn that on. Superpairs cards you have turned show their price or XP, and an alert tells when you have the most extra clicks.

## Warp map

![Warp map](screenshots/35.jpg)

- Press **M**: every island painted, each warp a pin. Click one to warp. It can open in place of Fast Travel.

## Waypoints and highlights

- **Waypoints** of your own for each island, as crystals, boxes or beams, with names and distances.
- **Routes** with a line to the next point, a counter, lap times, and recording while you walk.
- Import from Skyblocker, Skytils and ColeWeight codes. Coordinates in chat become waypoints with a click.
- Fairy Souls you have not found, and the walk to any NPC with `/hanav <NPC>`.
- **Highlights:** mobs and blocks by type, name or a key, with outline, fill, hitbox, color, strength and distance. `/highlight` shows them as tiles with a live preview, and changes one, a group or a whole page at once. Variants such as Corrupted and Runic can have colors of their own. Party members too, with their names.
- In `/highlight` every mob is shown as itself with its highlight on it, and each highlight has its own intensity.

## Scoreboard, tab list and bars

![Scoreboard](screenshots/37.jpg)

- **Scoreboard** as a clean panel with icons, progress bars, short numbers and what your purse just changed by.
- **Added lines:** commissions, Forge, Sky Mall, Fetchur and Puzzler, God Potion, Booster Cookie, Century Cakes, mayor and minister, bits still to get, Garden level and crop milestone.
- **Your Greenhouse** on every island: one line with the time until the next growth stage, and an alert when the last of your plants is done.
- **Events:** the next ones with their times, each with a switch of its own, and Jacob's contest with its crops, your pace and the medal you would get.
- **Your party:** each member's head, the leader's crown, and who is in your lobby. Needs the Hypixel Mod API mod.
- Your computer's clock, if you like.
- Alerts when a buff is over or has an hour left.

![Tab list](screenshots/37b.jpg)

- **Tab list** in columns with bars and short numbers, and each player's head before their name. A line in chat tells when a widget that a feature needs is off **(new)**.

![Bars](screenshots/37c.jpg)

- **Bars:** health, mana, XP and air. Hearts, armor and food can be hidden, and health and mana taken out of the action bar.
- **Five looks for health and mana:** bronze, a big heart and drop, a thin line, flame wings and a dragon eye in your theme's colors. The maximum can be hidden.

## Chat

![Chat](screenshots/38.jpg)

- **Tabs:** All, Party, Guild, Private, Co-op and System. They can switch the channel too.
- **Items tab (new):** all that came in and went out since you started the game, one row an item, with what it is worth and the total profit.
- **Hide lines like this (new):** right-click a line and hide it with all that differ only in numbers, times or names. An [Undo] comes with it.
- Repeated messages are merged, and spam such as sack, stash and catch lines can be hidden or shortened. In the Critter Safari each kind of line has its own switch: mounds, walls, Chuckwalla, Shyworm and more.
- Copy a message with a right click, with or without its colors.
- Command shortcuts of your own, ready ones for menus and warps, and **Tab** for the names of friends and players you messaged.
- **Reminders** of your own (`/ha remind`), for Kat with a button to call them, and for your stash.
- Chat size, width and height.
- Smooth scrolling, with a bar you can drag.
- The lines of dashes round Hypixel's messages can be hidden, with a switch for each kind of message.
- The writer's head before their name. Chat Heads, if you use it, keeps drawing its own.
- `/ca`, `/cp` and `/cg` switch to all, party or guild chat, or send one message there.
- **Click a player's name** in the open chat for their profile, as `/pv` shows it.
- Coordinates in chat get a map pin: a click makes a waypoint.
- **Chat commands (off by default):** your party writes `!w` and, if you lead it, your mod warps everyone. Also `!f7`, `!m7`, `!t5`, `!allinvite`, `!dt`, `!coords`, `!ping`, `!tps`, `!cf`, `!8ball` and more, in party, co-op, guild or private chat. You choose which ones others may use; `!help` lists them.
- **Command keys:** a command of your own on a key, as many as you add, up to twenty.
- A sound for private messages, with eight to choose from.
- After a kick from SkyBlock, the 60 seconds until you can join again.

## Profile viewer

- **`/pv`** or **`/pv <name>`** opens a player's SkyBlock profile in the game: net worth and what it is made of, skills, slayers, dungeons, inventories and bags, pets, accessories and those missing, museum, collections, mining, foraging with the Heart of the Forest, bestiary, Crimson Isle and the Rift. Click a skill for what belongs to it; hover a line for its details.
- You need no API key. The data comes from [SkyCrypt](https://sky.shiiyu.moe) through HyAtlas's own server, and a click on "Data from SkyCrypt" opens the player's page there, which also brings a newer copy when the one shown is old.
- If you allow it, your own museum, accessories, bestiary, ender chest, backpacks, pets, equipment and loadouts are filled in the same way when you join, once an hour at most. What the game's own menus show always comes first. Off at first.

## Cosmetics and visuals

Only you see these.

- **Held items:** rarity auras, sword trails, dragon fire, a recombobulated shimmer, Soulcry flames, ultimate enchant effects, and an outline round an enchanted item in your hand.
- **Armor:** auras in the color of its dye, and ultimate enchant effects.
- **Rare drops:** the item's animation, a title and a sound.
- **Hand:** size, place, swing speed, and no reset when the item updates.
- **Clearer view:** fullbright, and no fog in water or in the Nether.
- **Less clutter:** explosions, lightning, falling blocks, damage numbers, block particles, fire and frost overlays, screen distortions, close players and other players' projectiles.
- Always sprint.

---

## Commands

| Command | What it does |
| --- | --- |
| `/ha` | Settings |
| `/ha gui` | Move and resize what is on the screen |
| `/ha layout` | Order of the tooltip's sections |
| `/ha items` | Everything you own |
| `/ha recipe` | Recipe browser |
| `/ha waypoints`, `/ha route` | Waypoints and routes |
| `/ha museum`, `/ha accessories` | Cheapest museum XP and Accessory Power |
| `/pv`, `/pv <name>` | Profile viewer |
| `/ha theme` | Themes |
| `/safarimenu` | Safari history, trips, critter times and Sparkling critters |
| `/ha sparkling` | Your Sparkling critters |
| `/thememenu`, `/hudmenu`, `/tooltipmenu`, `/highlightmenu`, `/waypointmenu`, `/warpmenu`, `/itemsmenu`, `/recipemenu`, `/buttonmenu`, `/remindmenu` | Each opens its menu |
| `/flipsmenu` | Bazaar and NPC flips |
| `/sales` | What you sold, by item and by day |
| `/handmenu`, `/helditemmenu`, `/armormenu` | How your hand, held items and armor look |
| `/ca`, `/cp`, `/cg` | All, party or guild chat |
| `/ha remind` | Reminders |
| `/ha glow`, `/highlight <mob>` | Highlights |
| `/ha theme export`, `/ha theme import` | Share a theme |
| `/ha setup` | The setup, with a live preview |
| `/ha settings copy`, `/ha settings paste`, `/ha settings undo` | Share all your settings, or go back |
| `/hanav <NPC>` | The way to an NPC |

## Requirements

- Minecraft 26.3 or 26.4 (each has its own jar), Fabric Loader, **Fabric API**, Java 25
- Optional: **Mod Menu** (settings button) and **Hypixel Mod API** (exact location and party info)

## Credits

- Player profiles in `/pv`: data from [SkyCrypt](https://sky.shiiyu.moe). Thank you to the SkyCrypt team for the access.
- Price history and sales: [SkyCofl](https://sky.coflnet.com/data)
- Tables of mobs, places and costs: [Hypixel SkyBlock Wiki](https://hypixelskyblock.minecraft.wiki), under its Creative Commons licence (CC BY-NC-SA)
- Item list and recipes: the [NotEnoughUpdates repository](https://github.com/NotEnoughUpdates/NotEnoughUpdates-REPO), MIT
- Shard fusion recipes: [SkyShards](https://github.com/Campionnn/SkyShards), MIT
- Lowest BIN prices: the lists of [Skyblocker](https://hysky.de) and tricked.pro
- Dungeon room names, Creeper Beams pairs and Kuudra's supply places: [Odin](https://github.com/odtheking/Odin), BSD 3-Clause

## Bugs and ideas

Report bugs and share ideas in the [issues](../../issues), with what you were doing and your `latest.log`.

HyAtlas is not affiliated with or endorsed by Hypixel, Mojang or SkyCrypt.
