# Shops and Stock

A shop is a **counter** (where customers stand) and up to four ordinary **stock containers** near it. Build the shop
itself however you like: a wooden stall, a café, a gift shop.

## Setting up a shop

1. Hold the **Zoo Designation Tool** and switch to **Shop** mode (sneak and scroll, or sneak and use on the air).
2. Use it on the ground inside the zoo where customers should stand. This places the counter and names the shop.
3. Use it on chests, barrels or other containers within **6 blocks** of the counter to link them as stock (up to 4 per
   shop).
4. Put things to sell in the containers.

| Action (Shop mode) | Effect |
|---|---|
| Use on the ground | Place a counter |
| Use on a container near a counter | Link it as stock |
| Sneak and use on a container | Unlink it (its items stay) |
| Sneak and use on a counter | Remove the shop (its stock stays in its containers) |

A zoo can have up to 16 shops (`shops.maxShopsPerZoo`). Any container that offers NeoForge's item handler works:
chests, barrels, Sophisticated Storage, Functional Storage drawers and so on. Hoppers and pipes can fill linked
containers, so you can automate restocking.

**Stock is protected.** Only the zoo's owner and managers can open a linked container or break it.

## Product categories

Every item in stock is sorted into a category automatically:

| Category | What goes in it | Default price |
|---|---|---|
| **Drink** | Items tagged `c:drinks` or `zoocraft:shop_drinks` (honey bottles, milk, modded drinks) | 1 emerald |
| **Food** | Anything edible, or tagged `zoocraft:shop_food` | 2 emeralds |
| **Souvenir** | Everything else that can be sold | 3 emeralds |
| **Not for sale** | Emeralds, spawn eggs, items holding other items (shulker boxes, bundles), operator blocks, ZooCraft tools, and anything tagged `zoocraft:unsellable` | — |

Food that visitors shouldn't eat (rotten flesh, spider eyes, pufferfish, potions…) is tagged
`zoocraft:not_visitor_food` and sells as a souvenir instead. Modded food is recognised from its food properties,
so most mods' food works with no setup. See [[Modpacks and Data Packs]] to change any of this.

## Prices

Each item gets its category's default price the first time it appears in a shop. Change it on the dashboard's Shops tab
or with:

```
/zoo shop price "<shop>" <item id> <emeralds> "<zoo>"
```

For example `/zoo shop price "Snack Bar" minecraft:bread 3 "My Zoo"`.

Prices are 1 to 999 emeralds. Whether a visitor accepts a price depends on:

- the category's default price (`shops.defaultFoodPrice` and so on);
- their profile: budget-conscious visitors accept about 80% of the default, enthusiasts 100%, general visitors 120%;
- a personal factor, so visitors differ;
- the zoo's reputation: at 0 they accept half the default, at 100 one and a half times it.

One emerald is always acceptable.

## Sales

A visitor who wants something walks to the counter, waits if it is busy (2 customers at once,
`shops.counterCapacity`), chooses something they want and can afford, and buys it. A sale only happens when:

1. the shop is open and inside the boundary;
2. the item is in stock;
3. the visitor can afford it and thinks the price is fair.

On a sale, exactly one item leaves the stock and its price goes into the treasury, once. A sale that fails for any
reason changes nothing. Food and drink satisfy hunger; souvenirs are bought by visitors with emeralds to spare ("I'll take this home as a
souvenir!"). Eating and drinking leave
rubbish (see [Toilets, Litter and Bins](Toilets-Litter-and-Bins)).

## Managing shops

The dashboard's **Shops** tab lists each shop with its stock, prices and sales, and lets you rename, open or close it.
Commands do the same:

```
/zoo shop list "<zoo>"
/zoo shop open "<shop>" "<zoo>"
/zoo shop close "<shop>" "<zoo>"
/zoo shop rename "<shop>" "<new name>" "<zoo>"
```

## Things to know

- Containers in unloaded chunks count as empty; the Shops tab says "Some stock is in an unloaded area".
- A shop left outside an edited boundary is kept but not used until the boundary is moved back.
- When a shop sells out, the Advice list says what ran out and how many visitors left without buying.
