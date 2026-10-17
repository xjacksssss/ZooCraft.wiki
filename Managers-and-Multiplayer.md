# Managers and Multiplayer

Every zoo has one **owner**, the player who drew it, and any number of **managers**. They share one treasury and see the
same dashboard, live.

## Permissions

| Action | Owner | Manager |
|---|---|---|
| Build and modify the zoo (boundary, gates, shops, toilets) | Yes | Yes |
| Open, close and change settings | Yes | Yes |
| Set admission and shop prices | Yes | Yes |
| Use shop stock containers | Yes | Yes |
| Deposit and withdraw emeralds | Yes | Yes |
| View reports | Yes | Yes |
| Add or remove managers | Yes | No |
| Transfer ownership | Yes | No |
| Delete the zoo | Yes | No |

Other players can walk around a zoo but can't change it or open its stock.

## Adding and removing managers

From the dashboard's Settings tab, or:

```
/zoo manager add <player> "<zoo>"
/zoo manager remove <player> "<zoo>"
```

The player must have joined the server at least once. A removed manager loses access straight away: an open dashboard
closes and their commands are refused. Their past transactions stay in the history.

## Transferring ownership

```
/zoo transfer <player> "<zoo>"
```

or **Give zoo to** on the Settings tab (it asks you to confirm). The treasury goes with the zoo; nothing is duplicated
or lost. The new owner can then add or remove managers, including the previous owner.

## Offline owners

A zoo keeps working while its owner is offline. Visitors keep coming, paying and shopping, as long as the zoo's chunks
are loaded: either a player is nearby, or **Keep loaded** is on (see [Zoos, Boundaries and Gates](Zoos-Boundaries-and-Gates)).

## Consistency

The server holds the one copy of every zoo. Two people changing prices or stock at once both see the result within a
second. Admission and sales are recorded exactly once, a failed purchase changes nothing, and zoo data survives
restarts intact. These are covered by the automated test suite.
