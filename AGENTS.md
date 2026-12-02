# AGENTS

Root instructions and **repo-wide non-regression invariants** for SpaceshipX (32-bit x86 assembly: MASM 6.11, Irvine32, Windows console API, debugged with WinDbg). Shared terminology, the repository map, everyday workflows, and the only full documentation-ownership map live in [`README.md`](README.md). How `docs/` is classified is described in [`docs/README.md`](docs/README.md).

## Commands

Building needs Windows. Run these inside the toolchain folder ([`windbg/`](windbg/) copied to `C:\WINdbgFolder\`, or `make.bat` paths edited), with `SpaceshipX.asm` copied next to `make.bat`:

```bat
make.bat            :: Assemble (ML /c /coff /Zi) + link -> SpaceshipX.exe; must finish with no errors
SpaceshipX.exe      :: Manual play-test: start with 0, move a/d, shoot Space, quit Esc
```

There is no automated test suite. On macOS/Linux you cannot build here: say so and report that the change is unverified.

## Boundaries

### Always

- Read `README.md` (Terminology, Repository Map, Documentation ownership) before editing. Check `HANDOFF.md` and `git status --short` when resuming work.
- Keep the existing comment style in `SpaceshipX.asm` (section banners, one comment line per prototype) and comment any new procedure or struct field.
- Keep documentation coherent as a whole: read the surrounding sections before editing any doc.
- Report what was verified (build, play-test) and what was not.
- Update `HANDOFF.md` when the in-progress state changes or no work remains (target <= 2,000 tokens, hard limit 6 KiB). Never copy the backlog from `TODO.md` into it.

### Ask first

- Replacing, upgrading or adding binaries in `windbg/` (toolchain, libs, DLLs).
- Pushing, or splitting `SpaceshipX.asm` into several files (this changes `make.bat` and the build flow).

### Never

- Commit build outputs (`SpaceshipX.obj`, `.exe`, `.ilk`, `.pdb`, `.lst`) or secrets.
- Hand-edit the vendored Irvine32 includes/libs in `windbg/` to work around a bug in `SpaceshipX.asm`.
- Treat unassigned items in `TODO.md` or `REVIEW.md` as active work to resume.

## Documentation & Skills

`docs/` currently holds only [`docs/README.md`](docs/README.md), which sets the classification and placement rules to follow when the docs grow. Add a document under the matching `docs/` folder only when there is real content for it. This repo has no `skills/` folder.

## Repo-wide non-regression invariants

- **Single source of truth**: All game code and data live in `SpaceshipX.asm`. `SpaceshipX.exe` is produced only by `make.bat` and is not committed.
- **Entry point**: `main EQU start@0` must stay, together with `LINK … /entry:start`. Irvine32's entry symbol depends on it.
- **Playfield bounds**: Movement and spawn logic must respect `TopBorder`, `BottomBorder`, `LeftBorder`, `RightBorder` and `PlaneWidth`. Change those constants instead of hard-coding coordinates.
- **Game-over rule**: The game ends after 3 meteor hits (`Result.bool == 3` in `main`). Changing it is a design decision (see `TODO.md` Author-driven).
- **Minimal toolchain**: Building needs only the bundled `windbg/` folder. Do not add external dependencies.

## Engineering discipline & tracking

- **Turn repeated mistakes into executable constraints**: If a bug recurs (e.g., a collision edge case), isolate it in a small, reusable `proc` and document its preconditions in the comment above it.
- **Documentation ownership**: `README.md` (Documentation ownership) is the only full map of which file owns what. Elsewhere, link to it in one line.
