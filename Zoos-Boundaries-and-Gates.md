# Zoos, Boundaries and Gates

A zoo is a record kept by the server, separate from the blocks inside it. It holds an owner, managers, a boundary,
gates, a treasury, an admission price, ratings, and its shops, toilets and exhibits. Changing or even deleting a zoo
never touches the blocks you built.

One player can own several zoos, each with its own treasury.

## Drawing a boundary

Use the **Zoo Boundary Tool** on blocks to place corners, then use the first corner again to close the shape and name
the zoo. While you draw, an outline shows the shape so far.

| Action | Effect |
|---|---|
| Use on a block | Add a corner |
| Use on the first corner | Finish the boundary and name the zoo |
| Sneak and use | Undo the last corner |

A boundary is rejected, with a message saying why, when it:

- has fewer than 3 or more than 64 corners (`boundaries.maxBoundaryVertices`);
- crosses itself (the message gives the crossing point);
- is smaller than 64 or larger than 65,536 square blocks (`boundaries.minZooArea`, `boundaries.maxZooArea`);
- overlaps another zoo.

A boundary is a shape on the map: it covers every height from bedrock to sky, so animals on cliffs or in caves inside
it still belong to the zoo.

## Editing a boundary

Use the Boundary Tool inside a zoo you own or manage to start editing it.

| Action | Effect |
|---|---|
| Use on a corner | Pick it up; use again where it should go |
| Sneak and use on an edge | Add a corner there |
| Sneak and use on a corner | Remove it |

Save with `/zoo boundary save`, or throw the edit away with `/zoo boundary discard`. Editing never deletes anything:

- Gates, shops and toilets left outside the new boundary are **kept but not used**, and you get a message saying so.
  Move the boundary back and they work again.
- Visitors caught outside the new boundary are sent home safely.
- The treasury, history and ratings are untouched.

## Gates

Gates are where visitors come in and go out. Place them with the **Zoo Designation Tool** in Gate mode, on the ground
within 3 blocks of the boundary. Sneak and use on a gate to remove it.

- A zoo needs at least one gate to open. Several gates are fine; arriving visitors spread across them, and leaving
  visitors pick a suitable exit.
- Visitors need a two-block-high gap at the gate and somewhere to stand just inside and just outside it. The tool warns
  you when they don't have it.
- A gate is just a designation: build a grand entrance, a ticket hall or a gap in a hedge around it.
- Arriving visitors queue outside the gate and pay once. Leaving by another gate, or walking back in, never charges them
  again.
- If visitors can't get through a gate for two minutes, it is marked **blocked** and they use the others. The
  dashboard shows each gate's state: open, blocked, or not on the boundary.

## Opening and closing

Open or close the zoo from the dashboard's Settings tab or with `/zoo open` and `/zoo close`. When a zoo closes, no
new visitors arrive, and everyone inside makes their way out. Visitors are never trapped: if they can't find a way
out, they are sent home, and the dashboard reports it.

## Admission and the treasury

- **Admission** is 0 to 999 emeralds, set from the dashboard or with `/zoo price`. 0 makes the zoo free.
- Each visitor decides whether the price is worth it, based on their budget, their profile and the zoo's reputation.
  Visitors who refuse are turned away and may complain ("The ticket was expensive for what we got.").
- Admission and shop sales go into the zoo's **treasury**. Every transaction is recorded exactly once, including across
  server restarts.
- There is no starting grant. **Deposit** your own emeralds (`/zoo deposit`) or **withdraw** earnings
  (`/zoo withdraw`) from the dashboard or by command. Emeralds move between your inventory and the treasury.

## Keeping a zoo loaded

Like the rest of Minecraft, a zoo only runs in loaded chunks, normally while a player is nearby. To keep a zoo running
with nobody around, turn on **Keep loaded** on the Settings tab or with `/zoo keeploaded true`. Servers can turn this
off (`chunkLoading.allowZooChunkLoading`) or cap it (`chunkLoading.maxLoadedChunksPerZoo`, 64 by default).

## Renaming and deleting

- `/zoo rename "<new name>" "<zoo>"` renames a zoo. Names are unique on the server.
- `/zoo delete "<zoo>"` (owner only) deletes the zoo record. Its buildings are left alone. A zoo with emeralds in its
  treasury can't be deleted; withdraw them first.
