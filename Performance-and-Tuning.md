# Performance and Tuning

Smooth play comes before big crowds. The default limits (68 visitors per zoo, 140 on the server) are half of what the
reference machine handled comfortably.

## What to expect

Measured on a Ryzen 5 5600X desktop with a dedicated server, in "Big Park": 240 × 240 blocks, 225 pens, 450 animals of
15 species, 16 shops, 32 toilets, 70 bins and 4 gates.

| Visitors | Average server tick | Added by visitors |
|---|---|---|
| 0 | about 7.5 ms | — |
| 100 | about 10 ms | about 2.6 ms |
| 200 | about 14 ms | about 6–7 ms |

Vanilla's budget is 50 ms a tick. Each visitor costs roughly 0.03 ms a tick. Everything else ZooCraft does (censuses,
viewing, litter, the dashboard) costs well under 1 ms.

Most of a large zoo's cost is the **animals themselves**: 450 vanilla animals take about 8 ms a tick with no visitors at
all, the same as they would outside a zoo.

## Tuning a weaker server

1. **Lower `visitors.maxVisitorsTotal`.** Visitor count is the main cost.
2. **Raise `simulation.visitorStepTicks`** (for example to 20) and `simulation.viewingIntervalTicks` (to 40). Visitors
   decide and look around less often; their needs and interest still change at the same rate.
3. **Keep zoos loaded only where needed.** Every force-loaded chunk ticks its animals whether or not ZooCraft is busy.
   Lower `chunkLoading.maxLoadedChunksPerZoo` or turn `allowZooChunkLoading` off.
4. **Keep animal counts sensible.** Hundreds of animals cost vanilla mob ticking time regardless of ZooCraft.

All settings apply live; see [[Configuration]].

## Measuring

Operators can run `/zoo debug perf "<zoo>"`:

- **Server tick**: the whole tick, average and worst over the last 30 seconds.
- **ZooCraft**: time spent in ZooCraft, and its share of the tick.
- **Slots**: path following, path planning, visitor brain, visitor decisions, animal census, facility census, spawner,
  dashboard, litter, chunk loading. Slots can include each other, so they don't add up to the total.
- **Path plans**: how many per second and how many fall short. Long walks get partial plans by design; near misses
  are the ones worth looking at, listed under "most missed path targets".
- **Stuck visitors**: visitors that haven't got closer to their target for 10 seconds. A few for a moment is normal in
  a crowd; the same ones for a minute is worth reporting.
- **Crowding**: the most visitors at one viewing spot, gate queue slot, counter or toilet.
- **Exhibits**: views per exhibit. Many never-viewed exhibits mean visitors can't reach them or don't choose them.

`/zoo debug perf log <seconds>` writes these numbers once a second to `logs/zoocraft-perf.csv`, and
`/zoo debug perf exhibits "<zoo>"` writes every exhibit to `logs/zoocraft-exhibits.csv`. Attach them to an issue if
you report a performance problem.

The timers measure elapsed time on the server thread. Profilers such as spark sample CPU instead, so expect the numbers
to differ; use the timers to compare before and after a change.
