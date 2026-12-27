# Sokoban

The puzzle game **Sokoban**, built with the **Godot Engine** and C#. A study project: the
goal was to learn Godot's scene system and 2D physics by building a complete, playable
game rather than following a tutorial.

## The game

You are the warehouse keeper: push every crate onto a target tile to clear the level. The
catch is that you can only push, never pull — so a crate against a wall can become stuck,
and a wrong move can make the level unsolvable. That constraint is where the puzzle lives.

## How Godot's scene system is used

Each element of the game is its own **scene**, a reusable unit combining nodes, a script
and its assets:

| Scene | Script | Role |
|---|---|---|
| `mapa.tscn` | — | The level: walls, floor and crate placement |
| `jogador.tscn` | `jogador.cs` | The player, with movement and collision |
| `caixa.tscn` | `caixa.cs` | A crate, which can be pushed onto a target |
| `parede.tscn` | — | A wall, which blocks movement |
| `objetivo.tscn` | — | A target tile, which marks where a crate must end up |

Because each is an independent scene, a level is composed by instancing them — the same
crate scene is reused for every crate on the map instead of being duplicated.

## Movement and collision

The player moves on a grid. Movement goes through Godot's physics layer rather than direct
position assignment, so collisions are resolved by the engine: the player cannot walk
through a wall, and pushing a crate into a wall simply fails.

`caixa.cs` handles the crate's own state — whether it is currently on a target — which is
what a win condition needs.

## The graphics

The sprites are hand-made pixel art: a character, a wooden crate, a brick wall and a
target marker. Using original art instead of an asset pack means the tiles share a
consistent palette and scale, which is what makes a grid-based game read correctly.

## How to run

Needs the **Godot Engine** (4.x) with **.NET support** for C#.

1. Install Godot 4 with .NET (the standard build does not run C#)
2. Clone the repository
3. Open `Sokoban/project.godot` in the Godot editor
4. Press F5 to run

```bash
git clone https://github.com/MariahBork/GODOT.git
```

From the command line:

```bash
godot --path Sokoban
```

## Structure

```
Sokoban/
├── project.godot         project configuration
├── Projeto.csproj        C# project file
├── mapa.tscn             the level scene
├── jogador.tscn/.cs      the player
├── caixa.tscn/.cs        a crate
├── parede.tscn           a wall
├── objetivo.tscn         a target
└── imagens sokoban/      pixel-art sprites
```

## What I learned

**Scenes as reusable units.** Coming from writing everything in one script, understanding
that a scene can be instanced many times — and that each instance keeps its own state —
was the main shift. It is the equivalent of a class in code.

**The engine owns the physics.** Assigning a position directly ignores collisions; routing
movement through the physics layer lets the engine decide what is legal, which is more
work to set up and far less work to get right.

## What I would do differently

- **Add a move counter and undo.** Sokoban is a puzzle of mistakes; undo is almost a
  requirement, and a move history is the natural way to implement it.
- **Separate the level data from the scene.** Each level is a hand-built scene today; a
  text or JSON map read at load time would make new levels a data edit instead of scene
  editing.
- **Add a win condition across all crates**, checking each target rather than a single
  crate state.

---

**Author:** Mariah Bork · Computer Science, Univali

## Playable in the browser

> **Play it:** https://mariahbork.github.io/GODOT/Sokoban/

The original runs in the Godot editor with .NET, which nobody can do from a link. So
`Sokoban/index.html` is a **port of the game rules to JavaScript**: same movement rule
(single tile, push only, a crate against a wall stays stuck), same win condition, and it
uses **the original sprites** from `imagens sokoban/`, embedded in the page.

Five levels, undo, move counter and a best score per level.

### About the original level

The map in `mapa.tscn` **cannot be completed**. Two separate problems:

**The win check is a hardcoded position.** `caixa.cs` declares victory at
`Position == new Vector2(320,192)` — the crate's centre on a single tile. It is not
checking whether the crate is on the target, nor whether all crates are. Any level with a
target anywhere else could never be won.

**The target is unreachable.** On a 64 px grid the crate starts at column 1, the target
sits at `Vector2(352,224)` (column 5, row 3), and there is a wall at `Vector2(192,192)` —
column 3 of that same row, directly in the crate's path.

Also worth noting: `mapa.tscn` has six wall nodes, and one position (`128,0`) is repeated
three times, so three of them are stacked invisibly on top of each other.

The five levels in the browser port were each validated by a breadth-first search before
being added: if a level had no solution, it would not be in the game.

## What I would do differently (updated)

- **A win condition that reads the board.** Not a coordinate: check that every crate is on
  a target. That is what the browser port does.
- **Level data in a file**, so a new level is a data edit and can be validated
  automatically — which is exactly how the five levels in the port were checked.
