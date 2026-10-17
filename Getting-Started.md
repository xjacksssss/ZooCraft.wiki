# Getting Started

This walks you from an empty field to a zoo with paying visitors. Each step links to a page with the details.

## 1. Craft the tools

| Item | Recipe | Used for |
|---|---|---|
| **Zoo Boundary Tool** | Stick + emerald + string (shapeless) | Drawing and editing the zoo's boundary |
| **Zoo Designation Tool** | Stick + emerald + paper (shapeless) | Gates, shop counters, stock containers and toilets |
| **Rubbish Bin** | 7 iron ingots around a green dye, in a bin shape (`I I` / `IGI` / `III`) | Somewhere for visitors to put their rubbish |

## 2. Draw the boundary

Hold the Zoo Boundary Tool and use it on the ground to place corners. Go round the area you want, then use the
**first corner** again to close the shape. A screen asks for the zoo's name (up to 32 characters).

- Sneak and use to undo the last corner.
- The shape can be anything that doesn't cross itself, with 3 to 64 corners and between 64 and 65,536 square blocks
  (server settings can change these).
- Zoos can't overlap.

See [Zoos, Boundaries and Gates](Zoos-Boundaries-and-Gates).

## 3. Add a gate

Hold the Zoo Designation Tool. It starts in **Gate** mode (sneak and scroll, or sneak and use on the air, to change
mode). Use it on the ground within 3 blocks of the boundary. Visitors queue outside the gate, pay, and walk in.

Leave a two-block-high gap at the gate with room to stand on both sides; the tool warns you if visitors can't. Add a
second gate on another side if you like: visitors pick between them and leave by whichever suits them.

## 4. Build enclosures and paths

- Fence in some animals. Any vanilla animal works, and so do most modded ones (see [[Animals and Exhibits]]).
- Lay paths between the gate and the pens. Gravel, dirt paths, planks, stone bricks, bricks, terracotta, carpet and
  many other blocks count as paths. Visitors prefer them but can cross grass too.
- Visitors see an animal when they get within 6 blocks of it from somewhere they can stand. Put the path close to the
  fence, or build a viewing platform.

## 5. Set a price and open

Press **`;`** (or type `/zoo`) to open the dashboard. On the Settings tab, set the admission price and press
**Open the zoo**. Or use commands:

```
/zoo price 2 "My Zoo"
/zoo open "My Zoo"
```

Visitors start arriving at the gates within a minute or so. Each one pays from their own budget; the money goes into
the zoo's **treasury**, which you can withdraw from at any time.

## 6. Add shops, toilets and bins

As visitors stay longer, they get hungry and need the toilet.

- **Shop:** switch the Designation Tool to Shop mode, use it on the floor where customers should stand to place a
  counter, then use it on up to 4 chests or barrels within 6 blocks to link them as stock. Fill them with food, drinks
  or anything you want to sell. See [[Shops and Stock]].
- **Toilet:** switch to Toilet mode and use it on the floor where visitors should stand. Build the toilet block
  however you like around it.
- **Bins:** place Rubbish Bins along your paths. Empty them by using them when they fill up. See
  [Toilets, Litter and Bins](Toilets-Litter-and-Bins).

## 7. Watch and improve

Open the dashboard regularly. The **Overview** tab lists what needs attention, and the **Advice** list names problems
in plain language ("Visitors couldn't find a toilet (5 today). Designate one they can reach."). Fix them, and
satisfaction and reputation rise, which brings more visitors who will pay more. See [[Dashboard and Reports]].

## Tips

- A small zoo can do well. Price admission for what's there: visitors compare the price with what they get.
- Variety matters more than numbers. Three pens of different species beat ten pens of cows.
- Zoos only run while a player is nearby, unless you turn on **Keep loaded** (see [Zoos, Boundaries and Gates](Zoos-Boundaries-and-Gates)).
- Animals inside a zoo never despawn, so modded mobs that normally wander off stay in their pens.
