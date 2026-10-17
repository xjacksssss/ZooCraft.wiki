# Compatibility

ZooCraft has no hard dependency on any animal or storage mod. It works on its own and is tested in **All the Mods 10**.

## Tested setups

| Setup | Result |
|---|---|
| Standalone NeoForge 21.1.251 server, only ZooCraft and SmartBrainLib | Loads; visitors pay and shop; treasury, admission, shop takings and visitors survive a restart exactly |
| Dedicated server with two players (owner and manager) | Both see the same dashboard live; manager permissions match the table in [[Managers and Multiplayer]]; data survives restarts |
| ATM10 8.2 (491 mods) | Loads; visitors, outlines and dashboard work; older zoos upgrade; JourneyMap shows visitors as villagers |

## Modded animals in ATM10

An automated audit spawned every one of ATM10 8.2's **787 mob types** into a zoo: **217 count as zoo animals**, and every
verdict matched a reviewed list.

| Mod | Counted | Not counted |
|---|---|---|
| Twilight Forest | Bighorn sheep, boar, deer, dwarf rabbit, penguin, questing ram, raven, squirrel, tiny bird | Bosses, hostile mobs |
| The Aether | Aerbunny, aerwhale, flying cow, moa, phyg, sheepuff | Bosses, hostiles |
| Aquaculture | All 32 fish, turtles, jellyfish and shroomas | — |
| The Undergarden | Brute, dweller, gloomper, greater dweller, gwib, gwibling, mog, scintling, s'mog | The forgotten guardian, the stoneborn, the mysterious pot, hostiles |
| Productive Bees | All 24 bee types | — |
| Ice and Fire | Amphithere, cockatrice, death worm, hippocampus, hippogryph, pixie, sea serpent, stymphalian bird | Dragons, cyclops, gorgon, siren, hydra, skulls |
| MineColonies | Cavalry horse | Citizens, visitors, mercenaries, raiders |
| L_Ender's Cataclysm | — | Bosses, constructs, hostiles |

Also counted: Living Things (18, including elephants, giraffes, lions and sharks), Eternal Starlight (12), Shiny (38,
merged into the vanilla species), the Bumblezone, Ars Nouveau's wild creatures (starbuncles, drygmies, whirlisprigs…),
Ars Elemental, Auroral, Oh The Biomes We've Gone, Deeper and Darker, Ad Astra, Mahou Tsukai, Dyenamics and Sushi Go
Crafting.

Not counted: familiars and summoned creatures, spirits, golems and animated blocks, drones, pet and passive endermen,
lost souls, guardians and traders. Modpacks can change any verdict; see [[Modpacks and Data Packs]].

## Modded storage and food

- **Shop stock** works with any container offering NeoForge's item handler: vanilla chests and barrels, Sophisticated
  Storage, Functional Storage drawers and others. Hoppers and pipes can restock them.
- **Modded food** is recognised from its food properties. In ATM10, Farmer's Delight's hamburgers and tomatoes sell as
  food and apple cider as a drink, with no setup.

## Known gaps

- **Recognition follows the entity type, not the individual.** Productive Bees uses one entity type for all its
  configurable bees, so they count as one species. A tamed or named mob of a counted type still counts.
- **Zoos only run in loaded chunks**, unless "Keep loaded" is on.
- **The animal census is rebuilt after a restart**, the first time it is needed. Exhibit view counts are saved and
  matched back by the animals' UUIDs; an exhibit whose animals have all been replaced starts again from zero.
- **Litter is an entity, not an item.** Hoppers, magnets and vacuum mods ignore it. Entity-clearing lag tools remove it.
- **Storage without NeoForge's item handler** can't be linked as shop stock.
- **Stock in unloaded chunks** counts as empty until the chunk loads.
- **FTB Chunks claims** weren't tested against visitor movement. Claims protect blocks rather than mob movement, so no
  conflict is expected.

Found a problem with another mod? Please [open an issue](https://github.com/xjacksssss/ZooCraft/issues) with the mod
list and `logs/latest.log`.
