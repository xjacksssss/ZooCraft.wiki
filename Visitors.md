# Visitors

Visitors are real villagers that walk to your zoo, queue, pay, explore and go home. Use one (right-click) to see its
profile, emeralds left, mood and what it is doing.

## Arriving

While a zoo is open, it considers spawning a group every 10 seconds (`visitors.spawnIntervalSeconds`). The better its
reputation, the more often a group actually comes. Groups arrive 16 to 32 blocks outside a gate.

| Group size | Chance |
|---|---|
| 1 | 45% |
| 2 | 30% |
| 3 | 15% |
| 4 | 10% |

A group follows its leader and stays roughly together.

## Profiles and budgets

Every visitor has one of three profiles and brings their own emeralds, kept separate from your treasury.

| Profile | Cares most about | Emeralds brought | Shop prices they accept |
|---|---|---|---|
| Budget-conscious | Cheap admission, fair shop prices | 4–12 | Lower than default |
| Animal enthusiast | Variety, visible animals, interesting species | 6–18 | Around default |
| General | A pleasant visit, easy navigation, food and toilets | 5–15 | A little above default |

Budgets are configurable (see [[Configuration]]). A higher reputation makes every visitor willing to pay more, for
admission and in shops.

## The visit

These are the phases you see when you use a visitor:

1. **Arriving** — walking to a gate.
2. **Waiting at the gate** — queueing in the slots outside it, then paying admission once at the front.
   A visitor who won't pay is **Turned away** and goes home.
3. **Looking around** — choosing exhibits, shops and toilets, and walking between them.
4. **Heading for the exit** — when they've had enough, run out of money, or the zoo closes.
5. **On the way home** — walking away from the gate and disappearing.

Visitors choose where to go next instead of wandering. They prefer exhibits they haven't seen, species they haven't
seen, and places that aren't crowded. They follow your paths where they can, climb ramps, cross bridges and avoid cliff
edges. A visit lasts at most 15 real minutes (`visitors.maxVisitMinutes`); a large, interesting zoo keeps visitors for
longer than a small one.

Visitors leave early when they run out of money, keep seeing the same animals, can't find food or a toilet, find too
much litter, or keep getting lost.

## Needs

Visitors get hungry and need the toilet over time. When either passes 60 out of 100 (`needs.needThreshold`), they go
looking for a shop or toilet they can reach. See [[Shops and Stock]] and [Toilets, Litter and Bins](Toilets-Litter-and-Bins).

## Comments

Visitors say what they think, above their heads (turn this off on the client with `showVisitorComments`). Comments come
from what actually happened to them:

| Comment | What caused it |
|---|---|
| "That was an amazing exhibit!" | A highly rated exhibit |
| "This place has so many different animals!" | Lots of species |
| "I've seen the same animals three times." | Little variety |
| "We couldn't get close enough to see the animals." | An exhibit they couldn't get near |
| "The ticket was expensive for what we got." | Admission too high for the zoo |
| "There's nowhere to get something to eat." | Hungry, with no food they could reach |
| "I couldn't find a toilet." / "The queue for the toilet is too long." | Toilets missing or too busy |
| "They've sold out!" / "That's far too expensive." | Shop stock or prices |
| "Why is there rubbish everywhere?" | Litter nearby |
| "It's too crowded to see anything." | A busy exhibit |
| "I keep getting lost in here." | Navigation trouble |

The dashboard sums these up, so you don't have to read every one. See [[Dashboard and Reports]].

## Never trapped

Visitors are designed never to get stuck for good. If they can't make progress, they try another route, another
target or another gate. If they still can't get out (for example, you walled in the only gate), they are sent home and
the dashboard says "visitors couldn't find the way out". Visitors in unloaded or non-ticking chunks are released
automatically, so they don't count against the visitor limit forever.

## Limits

At most 68 visitors per zoo and 140 across the whole server, by default (`visitors.maxVisitorsPerZoo`,
`visitors.maxVisitorsTotal`). See [[Performance and Tuning]] before raising them.
