# Configuration

## Server settings

`zoocraft-server.toml` is in each world's `serverconfig` folder (`saves/<world>/serverconfig/` in single player). Values
are read live, so changes apply without a restart.

### visitors

| Setting | Default | Range | |
|---|---|---|---|
| `maxVisitorsPerZoo` | 68 | 0–… | Most visitors in one zoo at once |
| `maxVisitorsTotal` | 140 | 0–… | Most visitors across all zoos. **Lower this first on a weaker server.** |
| `spawnIntervalSeconds` | 10 | 1–600 | How often an open zoo considers spawning a group |
| `maxVisitMinutes` | 15 | 1–120 | Longest a visit can last, in real minutes |

The visitor defaults are half of what the reference machine handled comfortably. Raising them is at your own risk:
see [[Performance and Tuning]].

### animals

| Setting | Default | Range | |
|---|---|---|---|
| `censusIntervalSeconds` | 10 | 1–600 | How often each open zoo counts its animals |
| `viewingRadius` | 6 | 2–32 | How close a visitor must be to see an animal |
| `maxViewingSpots` | 12 | 1–64 | Most places visitors stand to see one exhibit |
| `viewingSpotCapacity` | 2 | 1–16 | Visitors per viewing spot |
| `maxEnclosureArea` | 1024 | 64–16384 | Largest pen floor searched; bigger pens count as open land |
| `enclosureFillsPerTick` | 2 | 1–32 | Enclosure searches per tick, across all zoos |

### boundaries

| Setting | Default | Range | |
|---|---|---|---|
| `minZooArea` | 64 | 1–1,000,000 | Smallest zoo, in square blocks |
| `maxZooArea` | 65,536 | 1–16,777,216 | Largest zoo, in square blocks |
| `maxBoundaryVertices` | 64 | 3–1024 | Most corners a boundary can have |

### shops

| Setting | Default | Range | |
|---|---|---|---|
| `maxShopsPerZoo` | 16 | 1–256 | |
| `maxContainersPerShop` | 4 | 1–32 | |
| `shopLinkRadius` | 6 | 1–32 | How far a stock container may be from its counter |
| `defaultFoodPrice` | 2 | 1–999 | Starting price for food, and the basis of what visitors think is fair |
| `defaultDrinkPrice` | 1 | 1–999 | Same, for drinks |
| `defaultSouvenirPrice` | 3 | 1–999 | Same, for souvenirs |
| `counterCapacity` | 2 | 1–32 | Customers one counter serves at once |

### needs

| Setting | Default | Range | |
|---|---|---|---|
| `needThreshold` | 60 | 1–100 | Hunger or toilet need at which a visitor goes looking |
| `toiletCapacity` | 2 | 1–32 | Visitors one toilet point serves at once |

### litter

| Setting | Default | Range | |
|---|---|---|---|
| `binCapacity` | 32 | 1–10,000 | Pieces a bin holds before it must be emptied |
| `binSearchRadius` | 16 | 1–64 | How far a visitor will walk to a bin |
| `litterChanceWithoutBin` | 0.75 | 0–1 | Chance a visitor with no bin nearby drops rubbish |
| `maxLitterPerZoo` | 48 | 0–1000 | |
| `maxLitterTotal` | 300 | 0–10,000 | |

### budgets

Emeralds each profile brings, as minimum and maximum.

| Setting | Default |
|---|---|
| `budgetConsciousMin` / `budgetConsciousMax` | 4 / 12 |
| `animalEnthusiastMin` / `animalEnthusiastMax` | 6 / 18 |
| `generalMin` / `generalMax` | 5 / 15 |

### chunkLoading

| Setting | Default | |
|---|---|---|
| `allowZooChunkLoading` | true | Lets owners and managers keep a zoo loaded with nobody nearby |
| `maxLoadedChunksPerZoo` | 64 | Cap per zoo (1–4096) |

### simulation

Performance settings. Leave them alone unless you are tuning a server.

| Setting | Default | Range | |
|---|---|---|---|
| `visitorStepTicks` | 10 | 1–40 | How often each visitor decides. Higher is cheaper but less responsive. |
| `viewingIntervalTicks` | 20 | 5–200 | How often each visitor looks for animals |
| `litterCheckIntervalTicks` | 40 | 10–400 | How often each visitor notices litter |
| `visitorFollowRange` | 48 | 16–128 | How far one path search reaches; longer walks use several |
| `offPathCost` | 0.75 | 0–2 | Extra cost of walking off paths. Higher keeps visitors on paths but makes searches dearer. |
| `pathShortcutMode` | `EVERY_NODE` | `EVERY_NODE`, `EVERY_TICK` | When visitors try to cut corners. `EVERY_NODE` is much cheaper and looks the same. |

## Client settings

`config/zoocraft-client.toml`, also editable in game from the Mods list.

| Setting | Default | |
|---|---|---|
| `showVisitorComments` | true | Show what visitors say above their heads |
| `highlightLitter` | true | Make litter glow through walls while you hold a zoo tool |

The dashboard key (`;` by default) is under Controls → ZooCraft.
