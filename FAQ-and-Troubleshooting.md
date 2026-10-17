# FAQ and Troubleshooting

### No visitors are coming.

- Is the zoo **open**? Check the dashboard or `/zoo info`.
- Does it have a **gate** that isn't blocked? The Settings tab shows each gate's state. Visitors need a two-block-high
  gap and room to stand on both sides.
- Is anyone **nearby**? Zoos only run in loaded chunks. Turn on **Keep loaded** to run it while you are away.
- Is the server at its **visitor limit**? Other zoos may be using `maxVisitorsTotal`.
- A low reputation means groups come less often, but they still come.

### Visitors are turned away at the gate.

The admission price is too high for their budget or for what the zoo offers. Lower it, or add more to see. Reputation
raises what visitors will pay.

### My animals aren't showing on the Animals tab.

- Are they inside the boundary? The boundary covers every height, but only its own columns.
- Run `/zoo debug recognise <mod namespace>` (operators) to see whether the type counts and why. Bosses, villagers,
  traders, golems, summons and monsters don't count by default. A modpack can tag animals in with
  `zoocraft:exhibit_animals`; see [[Modpacks and Data Packs]].
- The census runs every 10 seconds; give it a moment after the zoo opens.

### "Visitors can't get close enough to see the animals."

Visitors have to stand within 6 blocks of an animal, somewhere they can walk to. Bring a path up to the fence, use glass
or fences instead of solid walls, or build a platform or gallery over the pen (visitors can see up to 8 blocks down
through glass or air). For a deep pond, make sure the middle is within reach of a bank or a glass-floored walkway.

### A visitor is standing still.

Use it (right-click) to see its phase, mood and needs. Brief pauses are normal in crowds. Visitors that make no progress try another route or
target, and if that fails they leave. Operators can see stuck visitors with `/zoo debug perf "<zoo>"`.

### The shop isn't selling anything.

- Is the shop **open** and inside the boundary? Check its status on the Shops tab.
- Is the counter somewhere visitors can stand and reach?
- Are the containers **linked** (within 6 blocks of the counter) and **loaded**?
- Is the stock sellable? The Shops tab shows each item's category; "Not for sale" items are skipped.
- Are the prices fair? The Advice list says when visitors thought something too expensive.
- Visitors only buy food when hungry, or souvenirs when they have emeralds to spare.

### A player opened my shop's chest.

They can't unless they are the owner or a manager. If they could, the container probably isn't linked to a shop.

### I edited the boundary and a gate stopped working.

It is now outside the boundary. It has been kept: move the boundary back over it, or remove it and place a new gate.

### Will animals die if my exhibit is poor?

No. Poor exhibits get lower ratings and warnings, never deaths or damage. Animals inside a zoo also never despawn.

### Can I play ZooCraft in single player?

Yes. Everything works in single player; managers only matter on servers or LAN.

### How do I report a bug?

[Open an issue](https://github.com/xjacksssss/ZooCraft/issues) with your ZooCraft, NeoForge and modpack versions,
what happened, and `logs/latest.log`. For performance problems, add `logs/zoocraft-perf.csv` (see
[[Performance and Tuning]]).
