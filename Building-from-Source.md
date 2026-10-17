# Building from Source

For developers. ZooCraft uses NeoForge's ModDevGradle.

## Requirements

- JDK 21 (Gradle's toolchain finds it even if `JAVA_HOME` points at an older JDK).
- Git.

```bash
git clone https://github.com/xjacksssss/ZooCraft.git
cd ZooCraft
./gradlew build
```

The jar is written to `build/libs/zoocraft-<version>.jar`. JTS is bundled inside it (jar-in-jar); SmartBrainLib is a
required dependency that isn't bundled.

## Tasks

| Task | What it does |
|---|---|
| `./gradlew build` | Compiles, runs the JUnit tests and builds the jar |
| `./gradlew test` | JUnit tests only (pure logic in `com.zoocraft.core`, no Minecraft classes) |
| `./gradlew runGameTestServer` | Runs every in-world NeoForge GameTest and exits; a non-zero exit means failures |
| `./gradlew runClient` | Development client |
| `./gradlew runClient2` | A second client as player "Manager", for two-player testing |
| `./gradlew runServer` | Development server (RCON on 25575) |
| `./gradlew runClient -PjoinServer` | Client that joins the development server automatically |

`tools/gametest.sh` runs the GameTests and prints only the summary and failures.

## Code layout

| Package | Contents |
|---|---|
| `com.zoocraft.core` | Pure, unit-tested logic: geometry (JTS), ledger, ratings, visitor profiles and choices, recognition rules, exhibit grouping and rating, shop categories and the exactly-once `Sale`, needs, litter, daily reports and advice, performance limits |
| `zoo` | The `Zoo` record, `ZooManager` (the only way to change zoos), saved data, permissions, emeralds, alerts |
| `visitor` | The visitor entity, its state machine, errands, navigation, spawner and tracker |
| `animal` | Recognition, census, exhibits, viewing, animal protection, the recognition audit |
| `shop` | Stock, product catalogue, stock protection, facility census and occupancy |
| `litter` | Rubbish bin block, litter entity and tracker |
| `item` | Boundary and designation tools |
| `dashboard`, `network` | Server-built dashboard snapshots and actions |
| `client` | Screens, renderers, key binding |
| `command` | `/zoo` and `/zoo debug` |
| `perf` | Timers, perf reports and logs |
| `chunk` | Optional chunk loading |

## Design principles

- A zoo is server-side data, separate from the blocks in it. Editing or deleting a zoo never touches buildings.
- "Inside the boundary" and "reachable" are different things. Only reachable facilities and exhibits count.
- Admission and sales move emeralds and stock exactly once; a failed transaction changes nothing.
- Visitors must never be permanently trapped.
- Welfare produces warnings and lower ratings, never animal deaths.
- Performance comes before crowd size: cache decisions, never scan every animal and block per visitor, cap
  accumulation.

## Releases

Pushing a tag such as `v1.0.0` builds the jar on GitHub Actions and attaches it to a release. The tag must match
`mod_version` in `gradle.properties`.
