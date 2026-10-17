# Installing

## Requirements

| | Version |
|---|---|
| Minecraft | 1.21.1 |
| [NeoForge](https://neoforged.net/) | 21.1.251 or later |
| [SmartBrainLib](https://www.curseforge.com/minecraft/mc-mods/smartbrainlib) | 1.16.11 or later, NeoForge 1.21.1 build (required) |

ZooCraft also uses the JTS geometry library, which is bundled inside the ZooCraft jar; you don't need to download it.

## Steps

1. Install NeoForge 21.1.251 or later for Minecraft 1.21.1.
2. Download SmartBrainLib for NeoForge 1.21.1. **ATM10 already includes it**, so skip this step there.
3. Download `zoocraft-<version>.jar` from the [Releases page](https://github.com/xjacksssss/ZooCraft/releases).
4. Put both jars in your `mods` folder.

On a server, install ZooCraft (and SmartBrainLib) on **the server and every client**. ZooCraft adds items, a block,
entities and screens, so a client without it can't join.

## Adding to an existing world

ZooCraft can be added to a world at any time. Nothing happens until someone draws a zoo boundary. Zoos saved by an
older ZooCraft version load in newer ones.

## Removing ZooCraft

Your buildings are ordinary blocks and stay as they are. ZooCraft's own things disappear: rubbish bins, visitors,
litter and the zoo tools. Emeralds still in a zoo's treasury are lost with the mod, so withdraw them first
(`/zoo withdraw <emeralds> "<zoo>"`).

Next: [[Getting Started]].
