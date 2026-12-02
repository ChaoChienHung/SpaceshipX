# SpaceshipX

SpaceshipX is a small 32-bit Windows console game written in x86 assembly with MASM (6.11) and the Irvine32 library, and debugged with WinDbg. The player controls a spaceship that shoots bullets to destroy incoming comets and protect Earth. All the code is in one source file, [`SpaceshipX.asm`](SpaceshipX.asm). The repo also includes the toolchain that builds it ([`windbg/`](windbg/)). Future updates will add new items, more weapon types, and extra lives (see [`TODO.md`](TODO.md)).

## Gameplay

![SpaceshipX_gameplay](https://github.com/user-attachments/assets/5f0d6083-4207-45a3-8915-a2183d5cfbad)

## Features

- Keyboard controls: `A` / `D` to move left/right, `Space` to shoot, `Esc` to quit (press `0` on the intro screen to start).
- Shoot bullets to destroy incoming comets.
- Protect the Earth: the game ends after the ship is hit 3 times.
- Planned enhancements: multiple weapon types, collectibles, and advanced enemy patterns (tracked in [`TODO.md`](TODO.md)).

## Quick start

Requirements: Windows; MASM (`ML.EXE`); the Irvine32 library (`Irvine32.inc`, `Irvine32.lib`); WinDbg (optional, only needed for debugging). The Irvine32 library, MASM, the linker and WinDbg are all provided in the [`windbg/`](windbg/) folder.

1. Clone the repository.
2. Move `SpaceshipX.asm` into the `windbg` folder and open a console there.
3. Edit the default path (`C:\WINdbgFolder\`) in `make.bat` (`INCLUDE`, `LIB`, `PATH`) so it points to that folder.
4. Run `make.bat`. It assembles with `ML /c /coff /Zi` and links into `SpaceshipX.exe` with debug symbols. It is normal for it to report that some files were not found: it first deletes old build outputs.
5. Run `SpaceshipX.exe`, or open it in `windbg.exe` to debug it.

## Terminology

- **Ship / plane (`myplane`, `mylplane`, …)**: The player's ASCII-art sprite: a struct with the lines of art, an `XY` coord, and a color attribute for each line. There are separate sprite variants for moving left and right.
- **Meteor (comet)**: An enemy object. Meteors are spawned by `SpawnMeteor`, moved by `MeteorFly`, and destroyed by `BulletHit`. A collision with the ship is checked in `MeteorHitPlane` and costs one life.
- **Borders**: `TopBorder`, `BottomBorder`, `LeftBorder` and `RightBorder` are the constants that bound the playfield, defined at the top of `SpaceshipX.asm`. `PlaneWidth` is used for collision and drawing.
- **Game loop**: `main` loops `Background → InputKey → BulletFly → SpawnMeteor → MeteorFly → BulletHit → MeteorHitPlane → Life → Explosion` until there have been 3 hits, then calls `Final`.

## Repository Map

```text
SpaceshipX/
├── SpaceshipX.asm   # The entire game (data structs + procedures); single source of truth
├── windbg/          # Bundled toolchain: ML.EXE, link.exe, Irvine32 libs/includes, windbg.exe, make.bat
├── docs/
│   └── README.md    # docs/ classification and placement rules
├── AGENTS.md        # Root agent instructions and repo-wide invariants
├── HANDOFF.md       # Latest stopping point for agent handoff
├── TODO.md          # Unfinished and long-term tasks
├── REVIEW.md        # Completed work awaiting human review
└── README.md        # Project overview, usage instructions, and documentation ownership
```

## Everyday workflow

1. Edit `SpaceshipX.asm`.
2. Copy it into the toolchain folder and run `make.bat`. Fix any assembler or linker errors (the `ML.ERR` messages).
3. Run `SpaceshipX.exe` and play-test the change: movement, shooting, meteor collisions, and the lives counter.

### Common commands

```bat
make.bat            :: Assemble + link SpaceshipX.asm -> SpaceshipX.exe (run inside the toolchain folder)
SpaceshipX.exe      :: Run the game in the console
windbg.exe          :: Debug the built executable with symbols
```

There are no automated tests. Verification is a successful build plus a manual play-test.

## Documentation ownership

This is the only full map of which file owns what. Other files link here in one line instead of copying it. How `docs/` is organized is described in [`docs/README.md`](docs/README.md).

- **Project and documentation entry points**
  - `README.md`: Shared entry point (overview, quick start, terminology, repository map, everyday workflow, this map, credits).
  - `docs/README.md`: `docs/` classification and placement rules.

- **Agent guidance**
  - `AGENTS.md`: What agents need to know, repo-wide invariants, and entry points.

- **Work tracking**
  - `HANDOFF.md`: Latest stopping point.
  - `TODO.md`: Unfinished and long-term tasks.
  - `REVIEW.md`: Completed work awaiting human review.

## Contributors

| Name            | GitHub Link                           |
|-----------------|---------------------------------------|
| Chao Chien Hung | https://github.com/ChaoChienHung      |
| Billy           | https://github.com/Billy152op         |
| Clark           | clarkwu0906@gmail.com                 |

## Acknowledgement

We would like to thank Microsoft WinDbg for providing a powerful debugging tool, and the Professor and TA of the National Central University Assembly Language and System Programming course for their excellent introduction and example files for running assembly programs.
