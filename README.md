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
