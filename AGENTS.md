# AGENTS

Root instructions and **repo-wide non-regression invariants** for SpaceshipX (32-bit x86 assembly: MASM 6.11, Irvine32, Windows console API, debugged with WinDbg). Shared terminology, the repository map, everyday workflows, and the only full documentation-ownership map live in [`README.md`](README.md). How `docs/` is classified is described in [`docs/README.md`](docs/README.md).

## Related

- `README.md`: terminology, repository map, everyday workflow, and the full documentation-ownership map.
- `docs/`: contracts, procedures, guides, and implementation notes; enter through `docs/README.md`.
- `skills/`: portable task procedures (none yet); check triggers as described in Documentation & Skills below.

## Commands

Building needs Windows. Run these inside the toolchain folder ([`windbg/`](windbg/) copied to `C:\WINdbgFolder\`, or `make.bat` paths edited), with `SpaceshipX.asm` copied next to `make.bat`:

```bat
make.bat            :: Assemble (ML /c /coff /Zi) + link -> SpaceshipX.exe; must finish with no errors
SpaceshipX.exe      :: Manual play-test: start with 0, move a/d, shoot Space, quit Esc
```

There is no automated test suite. On macOS/Linux you cannot build here: say so and report that the change is unverified.

## Boundaries

### Always

- **Enter through the indexes first (unconditional)**: before any non-trivial task, do both steps in Documentation & Skills (`docs/README.md` routes, `skills/` triggers) and read `README.md` (Terminology, Repository Map, Documentation ownership). When resuming work, read `HANDOFF.md` and check `git status --short`.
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

This file holds no task-to-document routes: they live in one place so they can grow without growing this file. No agent loads these folders automatically, so before any non-trivial task:

1. **`docs/`**: read `docs/README.md` and open every document it routes the task to. To add a route, edit `docs/README.md`, not this file.
2. **`skills/`**: this repo has none yet. Once added, list triggers with `grep -H '^description:' skills/*/SKILL.md`; when a description's `Use when ...` matches, read that `SKILL.md` in full and follow it.

Repo-specific procedures go in `docs/workflows/`; portable, self-contained ones go in `skills/` (placement rules in `docs/README.md`).

## Repo-wide non-regression invariants

- **Single source of truth**: All game code and data live in `SpaceshipX.asm`. `SpaceshipX.exe` is produced only by `make.bat` and is not committed.
- **Entry point**: `main EQU start@0` must stay, together with `LINK … /entry:start`. Irvine32's entry symbol depends on it.
- **Playfield bounds**: Movement and spawn logic must respect `TopBorder`, `BottomBorder`, `LeftBorder`, `RightBorder` and `PlaneWidth`. Change those constants instead of hard-coding coordinates.
- **Game-over rule**: The game ends after 3 meteor hits (`Result.bool == 3` in `main`). Changing it is a design decision (see `TODO.md` Author-driven).
- **Minimal toolchain**: Building needs only the bundled `windbg/` folder. Do not add external dependencies.

## Engineering discipline & tracking

- **Turn repeated mistakes into executable constraints**: If a bug recurs (e.g., a collision edge case), isolate it in a small, reusable `proc` and document its preconditions in the comment above it.
- **Documentation ownership**: `README.md` (Documentation ownership) is the only full map of which file owns what. Elsewhere, link to it in one line.
