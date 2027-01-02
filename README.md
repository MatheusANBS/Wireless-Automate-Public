# Wireless Automate

Move items, fluids and energy between machines without pipes. Link your machines to a Router from a distance, and choose what each side sends or receives on one screen.

![An Ultimate Router working with a Chest, a Tank, a Battery and a Resonator around it](https://raw.githubusercontent.com/MatheusANBS/Wireless-Automate-Public/main/media/router.webp)

- **NeoForge 26.1.2**
- **Works with machines from any mod** that take items, fluids or energy (FE).
- **Light on the server:** no block ticks on its own, and the whole mod has a time limit per tick.

## How it works

![A Linker clicking a Router, and then a wall of Furnaces at once](https://raw.githubusercontent.com/MatheusANBS/Wireless-Automate-Public/main/media/linking.webp)

1. Craft a **Router** and a **Linker**, and place the Router anywhere.
2. Click the Router with the Linker, and then click your machines. Sneak to link all the same machines side by side at once.
3. Open the Router, click a side of the machine and choose **Send**, **Receive** or **Store**.

Sides on the same network trade with each other, even between different Routers.

![The Router screen: a Furnace in 3D, with one side being set to receive from a network](https://raw.githubusercontent.com/MatheusANBS/Wireless-Automate-Public/main/media/router-screen.webp)

Machines of the same type share one setup, so 40 Furnaces are one line on the list. The search finds any machine and points at it in the world.

![A Linker clicking a full Barrel, which waits on a line of its own until it gets a network, and then one Furnace being split off from five others](https://raw.githubusercontent.com/MatheusANBS/Wireless-Automate-Public/main/media/splitting.webp)

Any machine can be **split off** from the others like it, to do something else. A chest that already has things inside waits for you, so nothing leaves it by surprise.

![Machines being dragged into groups on the Router screen, and then networks on the Network Tablet](https://raw.githubusercontent.com/MatheusANBS/Wireless-Automate-Public/main/media/groups.webp)

Drag machines into **groups**, one by one or the whole type at once, to let some of them do something else. Networks go into groups the same way, on the Network Tablet.

## Filters

![The filter screen: items and a tag being added, and a sword that only passes when enchanted and almost broken](https://raw.githubusercontent.com/MatheusANBS/Wireless-Automate-Public/main/media/filter.webp)

Filter by item, tag, mod, name, enchantment, durability, or any data from any mod. Each line can also say how much to always leave behind and how much to receive. Copy a filter and paste it on another side, or send it to a friend.

## Chest

![The Chest screen: Redstone and Diamonds being packed into blocks, and an Iron Pickaxe being crafted](https://raw.githubusercontent.com/MatheusANBS/Wireless-Automate-Public/main/media/chest.webp)

One Chest holds any number of item types, and its filter also works on pipes from other mods. Two upgrades fit any tier, and you can take them out or just hide their panels:

- **Crafting:** a crafting table that uses what the Chest holds. Works with the JEI **+** button.
- **Compacting:** click the form you want, like nugget, ingot or block, and the Chest packs or opens everything to match. It reads the game's recipes, so blocks from other mods work too.

There is also a **Tank** for fluids and a **Battery** for energy.

## Backpack

![A Backpack being opened with a key, placed on the floor, opened again and picked up](https://raw.githubusercontent.com/MatheusANBS/Wireless-Automate-Public/main/media/backpack.webp)

A Chest and a piece of leather make a **Backpack**: the same Chest, with the same room and upgrades, to carry with you. Open it with a key (**B**), or sneak and right-click to put it on the floor. With [Curios](https://github.com/TheIllusiveC4/Curios), it goes on your back.

## Collector

![An Ultimate Collector between four small farms: each harvest flies into it and changes its color](https://raw.githubusercontent.com/MatheusANBS/Wireless-Automate-Public/main/media/collector.webp)

A **Collector** picks up items the moment they fall, up to 64 blocks away. Set its range and filter, and link it to a Router to send everything home. The game tells it when something falls, so it does not keep scanning the world and stays light even around big farms.

## Drafting Table

![A Moon Base turning in 3D on the Drafting Table screen, and then being built in the world from the ground up](https://raw.githubusercontent.com/MatheusANBS/Wireless-Automate-Public/main/media/drafting.webp)

A **Drafting Table** builds a whole structure from a file. Drop `.nbt`, `.schem` or `.litematic` files in the `schematics` folder, turn and zoom the model on the screen, pick the place, and press **Build**.

- **It only charges the blocks it uses**, taken from the chests touching it. No energy and no fuel. In Creative it is free.
- **Big builds are fine:** 220 thousand blocks go up in about 30 seconds, with a time limit per tick.
- **Undo** puts back what was there and returns the blocks to the chests.
- **Copy** any building from your world into a new file.

## Tiers

![The five Routers side by side, from Basic to Ultimate](https://raw.githubusercontent.com/MatheusANBS/Wireless-Automate-Public/main/media/tiers.webp)

![Basic Router: 32 items and 8 buckets per second, 1,000 FE per tick, reaches 64 blocks, up to 8 machines. Advanced Router: 512 items and 128 buckets per second, 32,000 FE per tick, reaches 512 blocks, up to 16 machines. Elite Router: 8,192 items and 2,048 buckets per second, 1M FE per tick, reaches the whole dimension, up to 64 machines. Emerald Router: 131K items and 32,768 buckets per second, 16M FE per tick, reaches every dimension, up to 128 machines. Ultimate Router: no limit on items, fluid or energy, reaches every dimension, up to 256 machines.](https://raw.githubusercontent.com/MatheusANBS/Wireless-Automate-Public/main/media/router-table.png)

![Basic: Chest 65K items, Tank 256 buckets, Battery 10M FE, Resonator 500 FE per tick. Advanced: Chest 1M items, Tank 4,096 buckets, Battery 160M FE, Resonator 16K FE per tick. Elite: Chest 16M items, Tank 65,536 buckets, Battery 2.5B FE, Resonator 500K FE per tick. Emerald: Chest 268M items, Tank 1M buckets, Battery 40B FE, Resonator 8M FE per tick. Ultimate: Chest no limit, Tank no limit, Battery no limit, Resonator 1B + the Echo.](https://raw.githubusercontent.com/MatheusANBS/Wireless-Automate-Public/main/media/storage-table.png)

Use an **Upgrade** on any placed block to raise its tier. Nothing inside is lost. With **Allthemodium** installed, three more tiers sit between Emerald and Ultimate: Allthemodium, Vibranium and Unobtainium.

## Progression

![Three Tuners forming crystals between their towers](https://raw.githubusercontent.com/MatheusANBS/Wireless-Automate-Public/main/media/tuner.webp)

Each tier is earned with the one before it. Mine **Signal Ore** deep in the Overworld, **Flare Ore** in the Nether and **Rift Ore** in the End. The **Tuner** turns their shards, some materials and a lot of energy into a crystal, and the crystal makes the next Upgrade.

![Three Sounders calling into their glowing wells](https://raw.githubusercontent.com/MatheusANBS/Wireless-Automate-Public/main/media/sounder.webp)

You only mine the first piece of each ore. Show it to a **Sounder** and it brings more, for energy: Signal, Flare and Rift Shards, and later Diamonds, Echo Shards and Ancient Debris. Packs can add more ores with a data map.

New ores only appear in chunks that were not generated yet.

## Resonator

![An Ultimate Resonator, with a black hole held inside its rings](https://raw.githubusercontent.com/MatheusANBS/Wireless-Automate-Public/main/media/resonator.webp)

A power plant that runs on crystals. Each ring holds a different one, and while they sing, the resonance climbs and so does the energy. Any gem works at first. The top tiers want stronger crystals, and the Ultimate only takes the four best ones from the Tuner.

Every crystal that ends in an Ultimate Resonator leaves an **Echo**, and each Echo makes it stronger forever.

## Network Tablet

![The Network Tablet: a map with the Routers of two dimensions, and the networks being opened and searched](https://raw.githubusercontent.com/MatheusANBS/Wireless-Automate-Public/main/media/tablet.webp)

See every Router and its machines on a map, and open any of them from anywhere. Search your networks, sort them into groups, and give each one an item as its icon.

Your team sees it all the same way. Teams come from [FTB Teams](https://www.curseforge.com/minecraft/mc-mods/ftb-teams-forge) if you have it, or from the game's own `/team`.

![The settings: the lights of the machines and the volume of the hums being turned down and up again](https://raw.githubusercontent.com/MatheusANBS/Wireless-Automate-Public/main/media/settings.webp)

The gear opens the settings: the volume of each group of sounds, how strong the lights are, and where the info panel goes.

## In-game guide

![The Signal Guide changing chapters, with moving 3D scenes](https://raw.githubusercontent.com/MatheusANBS/Wireless-Automate-Public/main/media/guide.webp)

The **Signal Guide** explains everything in short chapters with moving 3D scenes. Craft it with 1 Book and 1 Copper Ingot. An advancement tab shows the way, and with JEI installed every recipe has its own page.

The mod is in English and Brazilian Portuguese.

*The pictures use the Complementary Reimagined shader pack. The station on the lake is just a build. Neither is part of the mod.*
