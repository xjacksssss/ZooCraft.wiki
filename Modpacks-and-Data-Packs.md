# Modpacks and Data Packs

ZooCraft's judgements about animals, paths and shop products come from ordinary tags and a data map, so a modpack or
data pack can change them without code. Put files under `data/<namespace>/...` in a data pack (or KubeJS's data
folder) as usual. Tags are merged with ZooCraft's own unless you set `"replace": true`.

## Animals

| Tag or map | Type | Effect |
|---|---|---|
| `zoocraft:exhibit_animals` | Entity type tag | Always counts as a zoo animal (unless also tagged out or a boss) |
| `zoocraft:not_exhibit_animals` | Entity type tag | Never counts |
| `c:bosses` | Entity type tag | Never counts (most boss mods already use it) |
| `zoocraft:species` | Entity type data map | Merges an entity type into another species |

Example: count a modded creature that uses its own spawn category, and stop a summoned pet from counting.

`data/zoocraft/tags/entity_type/exhibit_animals.json`
```json
{ "values": [ { "id": "examplemod:sky_whale", "required": false } ] }
```

`data/zoocraft/tags/entity_type/not_exhibit_animals.json`
```json
{ "values": [ { "id": "examplemod:spirit_fox", "required": false } ] }
```

Use `"required": false` for entries from mods that might not be installed.

### Merging species

`data/zoocraft/data_maps/entity_type/species.json` maps an entity type to the species it should count as, so variants
don't inflate variety:

```json
{
  "values": {
    "examplemod:golden_cow": {
      "neoforge:conditions": [ { "type": "neoforge:mod_loaded", "modid": "examplemod" } ],
      "species": "minecraft:cow",
      "name": "entity.minecraft.cow"
    }
  }
}
```

`name` is the translation key shown on the dashboard. The condition skips the entry when the mod isn't loaded.

Check the result in game with `/zoo debug recognise <namespace>`, which lists each entity type with its verdict and the
reason.

## Paths and ground

| Tag | Type | Effect |
|---|---|---|
| `zoocraft:visitor_paths` | Block tag | Blocks visitors prefer to walk on. Ships with dirt paths, gravel, planks, wooden slabs, stone bricks, bricks, mud bricks, smooth stone, cobblestone, polished stones, sandstone, packed mud, terracotta, deepslate bricks and tiles, blackstone bricks, carpets and `c:cobblestones`. |
| `zoocraft:natural_floor` | Block tag | Ground that counts as natural surroundings in exhibit ratings. Ships with grass, dirt variants, podzol, mud, moss, sand, gravel, snow, clay, mycelium, leaves, `c:sands` and `c:gravels`. |

Add your modpack's decorative path blocks to `zoocraft:visitor_paths` and its natural soils to `zoocraft:natural_floor`.

## Shop products

| Tag | Type | Effect |
|---|---|---|
| `zoocraft:shop_drinks` | Item tag | Sold as drinks. Includes `c:drinks`, honey bottles and milk buckets. |
| `zoocraft:shop_food` | Item tag | Sold as food even without food properties (empty by default) |
| `zoocraft:not_visitor_food` | Item tag | Edible but not given to visitors as food; sells as a souvenir. Ships with rotten flesh, spider eyes, poisonous potatoes, pufferfish, chorus fruit, suspicious stew, potions and ominous bottles. |
| `zoocraft:unsellable` | Item tag | Can't be sold at all. Ships with operator blocks, bedrock, emeralds, emerald blocks and the zoo tools. |

Spawn eggs and items that hold other items (shulker boxes, bundles) are never sellable.
