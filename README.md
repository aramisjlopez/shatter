# SHATTER: Tile Battlegrounds

**A Roblox arena game where the floor breaks wherever you step.** The last fighter standing wins.

**[Play it on Roblox](https://www.roblox.com/games/120515731250554)** · up to 16 players

| Golden Tile | Lights Out |
|---|---|
| ![A floor of patterned tiles above the clouds, with one tile glowing gold](assets/golden-tile.jpg) | ![The same kind of floor at night, lit only around the players](assets/lights-out.jpg) |
| **Spring Tiles** | **Sea Gale** |
| ![A floor with glowing pads that launch players](assets/spring-tiles.jpg) | ![Arrows across the floor warning which way the wind will push](assets/sea-gale.jpg) |

*Four of the twists that can change a round.*

## How it plays

- Every tile you step on cracks and then falls, so you can't stand still.
- **Dash** rams people toward the edge, **Wave** pushes back everyone near you, and **Quake** breaks the tiles around you once it's charged.
- The floors come from real tile traditions, including Lisbon's azulejos, Marrakech's zellige and Puebla's Talavera.
- Players vote for the next arena.
- Between rounds there's a hillside town to explore, with a race across the rooftops to the castle bell.
- If you're alone, you can practice against porcelain dummies.

## How it's built

- **The server decides.** Hits, falls and rewards are settled on the server, so a cheating client can ask for anything and gets nothing. In one test, a real client sent 17,000 junk calls and gained nothing.
- **Fights stay fair.** Nothing for sale changes speed, knockback, cooldowns or trophies. You can buy a revive, but everyone is limited to one a round.
- **It fits small screens.** Menus and controls are tested on phone and tablet sizes.
- **Several AI coding agents worked in one shared place.** A task board decides who may edit which script and who may press Play, so they don't overwrite each other.

Written in Luau with Roblox Studio.

## Source

The code is private on purpose. This page is here to show the game, not how to copy it.
