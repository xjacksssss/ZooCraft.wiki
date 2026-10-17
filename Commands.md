# Commands

Commands take the zoo's name **last**, in double quotes if it contains spaces. Leave it out to mean the zoo you are
standing in. Most players never need commands: the dashboard does the same things.

## Player commands

| Command | Who | What it does |
|---|---|---|
| `/zoo` | Anyone | Opens the dashboard (same as the `;` key) |
| `/zoo list` | Anyone | Lists the zoos you own or manage |
| `/zoo info [zoo]` | Owner, managers | Owner, managers, admission, treasury, attendance, ratings, gates and their state |
| `/zoo open [zoo]` | Owner, managers | Opens the gates (needs at least one gate) |
| `/zoo close [zoo]` | Owner, managers | Closes the gates; visitors inside leave |
| `/zoo price <emeralds> [zoo]` | Owner, managers | Sets admission, 0–999 |
| `/zoo deposit <emeralds> [zoo]` | Owner, managers | Moves emeralds from your inventory to the treasury |
| `/zoo withdraw <emeralds> [zoo]` | Owner, managers | Moves emeralds from the treasury to your inventory |
| `/zoo keeploaded <true\|false> [zoo]` | Owner, managers | Keeps the zoo running with nobody nearby, if the server allows it |
| `/zoo rename "<name>" [zoo]` | Owner, managers | Renames the zoo (1–32 characters, unique) |
| `/zoo boundary save` | Owner, managers | Saves the boundary you are editing |
| `/zoo boundary discard` (or `cancel`) | Anyone | Throws away the boundary you are drawing or editing |
| `/zoo manager add <player> [zoo]` | Owner | Makes a player a manager |
| `/zoo manager remove <player> [zoo]` | Owner | Removes a manager |
| `/zoo transfer <player> [zoo]` | Owner | Gives the zoo to another player |
| `/zoo delete [zoo]` | Owner | Deletes the zoo record (the treasury must be empty; buildings are kept) |

### Shops

| Command | What it does |
|---|---|
| `/zoo shop list [zoo]` | Shops, their containers and takings, and toilets |
| `/zoo shop price "<shop>" <item id> <emeralds> [zoo]` | Sets an item's price, 1–999 |
| `/zoo shop open "<shop>" [zoo]` | Opens a shop |
| `/zoo shop close "<shop>" [zoo]` | Closes a shop |
| `/zoo shop rename "<shop>" "<name>" [zoo]` | Renames a shop |

## Operator commands

`/zoo debug` needs permission level 2 (operators). These are for testing, scripting and diagnosing performance.

| Command | What it does |
|---|---|
| `/zoo debug create "<name>" <from> <to>` | Creates a rectangular zoo between two corners |
| `/zoo debug gate <pos>` | Adds a gate at a position |
| `/zoo debug shop <pos>` / `link <pos>` / `toilet <pos>` | Same as the Designation Tool's clicks |
| `/zoo debug spawn [zoo]` | Spawns a visitor group now |
| `/zoo debug visitors [zoo]` | Lists visitors with profile, phase, budget and mood |
| `/zoo debug needs <hunger> <toilet> [zoo]` | Sets every visitor's needs (0–100) |
| `/zoo debug census [zoo]` | Counts animals, species and exhibits now |
| `/zoo debug facilities [zoo]` | Lists shops, toilets, bins and their fill, and litter |
| `/zoo debug litter <count>` | Drops litter around you (1–200) |
| `/zoo debug sell "<shop>" <item id> [zoo]` | Sells one item to a pretend visitor and reports the result |
| `/zoo debug recognise [namespace]` | Lists which entity types count as animals, and why |
| `/zoo debug recognise audit` | Spawns every mob type into a temporary zoo and records whether it is counted (see [[Compatibility]]) |
| `/zoo debug perf` | ZooCraft's cost per tick across the server |
| `/zoo debug perf "<zoo>"` | One zoo's cost, path plans, stuck visitors, crowding and exhibit coverage |
| `/zoo debug perf log <seconds>` | Writes the numbers once a second to `logs/zoocraft-perf.csv` |
| `/zoo debug perf exhibits "<zoo>"` | Writes every exhibit's numbers to `logs/zoocraft-exhibits.csv` |

How to read `/zoo debug perf` is explained in [[Performance and Tuning]].
