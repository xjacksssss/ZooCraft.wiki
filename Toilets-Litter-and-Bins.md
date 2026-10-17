# Toilets, Litter and Bins

## Toilets

Visitors need the toilet more the longer they stay. Past 60 out of 100 (`needs.needThreshold`), they look for one.

Designate a toilet with the **Zoo Designation Tool** in **Toilet** mode: use it on the ground inside the zoo where a
visitor should stand. Build the toilet block around it however you like. Sneak and use on a toilet to remove it.

- Each toilet point serves 2 visitors at once (`needs.toiletCapacity`); others queue. Add more points in a busy zoo.
- A toilet only counts if visitors can reach it. One in a sealed building does nothing, and the Advice list says
  "Visitors can't reach the toilet at (x, z)."
- Visitors who can't find one complain ("I couldn't find a toilet.", "I really need a toilet!") and leave sooner.

## Litter

Food and drink leave rubbish: a **Sweet Wrapper**, **Paper Cup** or **Scrap of Paper**. A visitor carrying rubbish walks
up to 16 blocks (`litter.binSearchRadius`) to a bin. If there's none nearby, there is a 75% chance
(`litter.litterChanceWithoutBin`) they drop it on the ground; otherwise they take it home.

Litter on the ground is a small entity you can see. **Hit it or use it to pick it up.** While you hold a zoo tool,
litter glows through walls so you can find it (client setting `highlightLitter`).

Litter is capped: at most 48 pieces per zoo and 300 on the server (`litter.maxLitterPerZoo`, `litter.maxLitterTotal`).
Past the cap, new rubbish piles onto nearby litter rather than adding more entities.

Litter is not an item, so hoppers, magnets and vacuum mods ignore it. Commands that kill all entities remove it.

## Rubbish bins

Rubbish Bins are ZooCraft's only block. Craft one from 7 iron ingots and a green dye (`I I` / `IGI` / `III`) and put
them along paths and near shops.

- A bin holds 32 pieces (`litter.binCapacity`). **Use it to empty it**; the rubbish is thrown away.
- A full bin is useless, and the dashboard says "The bin at (x, z) is full. Empty it."
- Bins reduce litter but don't remove it entirely. Visitors still drop rubbish far from any bin.

## Cleanliness

Cleanliness is measured from what visitors actually see: each one counts the litter around them, and the zoo's rating
moves a small step towards that. It changes gradually and recovers once you clear up.

| Label | Cleanliness |
|---|---|
| Clean | 80 and above |
| A little litter | 50–79 |
| Dirty | below 50 |

Litter lowers visitors' mood ("Why is there rubbish everywhere?"), satisfaction, reputation and how many would
recommend the zoo. The dashboard points at **hotspots**: "Litter is piling up near (x, z). Clear it up or add a bin
nearby."
