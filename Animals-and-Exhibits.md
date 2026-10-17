# Animals and Exhibits

ZooCraft finds the animals in your zoo by itself. You never register a species or place a special block.

## Which animals count

An entity counts as a zoo animal when it is:

- a vanilla `Animal` or `WaterAnimal` (or a modded mob built on them), **or**
- registered in the creature, water creature, water ambient, underground water creature or axolotl spawn categories, **or**
- tagged `zoocraft:exhibit_animals`.

It is never counted when it is:

- a boss (tagged `c:bosses`);
- a villager or trader (anything that trades, whatever its spawn category);
- a monster, unless tagged in;
- tagged `zoocraft:not_exhibit_animals`: villagers, wandering traders, iron and snow golems, ZooCraft visitors, and in
  ATM10 a list of familiars, summons, golems and constructs.

Modpacks can change any of this with the two tags. See [[Modpacks and Data Packs]].

## Species

Variety comes from **species**, not entity count. Babies and adults are the same species, and so are trivial variants.
Separate entity types that are really one animal can be merged with the `zoocraft:species` data map; ZooCraft ships
merges for Shiny's variants (into the vanilla species), Dyenamics' sheep and Sushi Go Crafting's tuna.

## Exhibits

Animals near each other form an **exhibit**. ZooCraft looks at the floor around them to find the enclosure: the area the
animals can walk on, up to its fences or walls. Pens larger than 1,024 floor blocks (`animals.maxEnclosureArea`) count
as **open land**, with visitors viewing the animals themselves rather than the pen edge.

Each exhibit gets up to 12 **viewing spots** (`animals.maxViewingSpots`): places just outside the enclosure, on ground
visitors can reach, where they stand to look in. Each spot holds 2 visitors (`animals.viewingSpotCapacity`), so a
popular exhibit with few spots gets crowded.

Viewing spots can be up to 4 blocks above or below the enclosure floor, so pond banks and sunken pits work.

## Viewing

An animal counts as viewed when a visitor gets within **6 blocks** of it (`animals.viewingRadius`) from somewhere they
can stand. Full line of sight isn't checked, but:

- animals behind walls, in other rooms, or far from the visitor's route don't count;
- visitors can see animals **up to 8 blocks below** them through glass or open air, so galleries, bridges and terrace
  overlooks work. A solid floor blocks the view.

**Reachable is not the same as inside the zoo.** An enclosure on an island visitors can't get to doesn't count, and the
exhibit carries a warning.

## Ratings

Each exhibit is rated from 0 to 100:

| Part | Weight | How to score well |
|---|---|---|
| Viewing access | 40% | Visitors who set out for it reach its viewing spots and see the animals |
| Variety | 20% | 1 species 60%, 2 species 85%, 3 or more full marks |
| Space | 25% | 12 floor blocks per animal for full marks (very large animals count double) |
| Surroundings | 15% | Natural ground (grass, dirt, sand, snow, moss, mud…), with a bonus for water or leaves |

| Grade | Score |
|---|---|
| Excellent | 80 and above |
| Good | 60–79 |
| Fair | 40–59 |
| Poor | below 40 |

A new exhibit counts as fully accessible until visitors have tried to reach it.

## Warnings

Ratings are guidance, not penalties. **Animals never die or get hurt because of a poor exhibit.** Warnings name the
problem:

| Warning | Means | Fix |
|---|---|---|
| "The pig exhibit looks cramped." | Fewer than 6 floor blocks per animal | A bigger pen or fewer animals |
| "The pig exhibit has bare ground." | Little natural floor | Grass, dirt, sand, plants, water |
| "Visitors can't get close enough to see the pigs." | After 10 or more attempts, few visitors reached the spots or saw the animals | A path or platform within 6 blocks, glass instead of solid walls, a gallery over a pond |

Species with unusual needs are not given invented requirements: the same general rules apply to every animal.

## Protection

Exhibit animals inside a zoo **never despawn** and take no entity-cramming damage. Every animal the census counts is
made persistent, as if it had a name tag, so it unloads and reloads with its chunk. The mark stays if the animal later
leaves the zoo.

## The census

Each open zoo counts its animals every 10 seconds (`animals.censusIntervalSeconds`). The census searches only the
zoo's own columns, at any height. Operators can see the result with `/zoo debug census`.
