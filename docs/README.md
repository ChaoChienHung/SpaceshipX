# Docs

This page explains how `docs/` is classified. Terminology, folder responsibilities, and what each root file owns are in the root [`README.md`](../README.md). SpaceshipX is a single-file project, so `docs/` has no subfolders yet. Add one only when there is real content to put in it.

## Find by task

- To build, run or play-test the game: root [`README.md`](../README.md) (Quick start, Everyday workflow).
- For repo-wide rules before changing code: root [`AGENTS.md`](../AGENTS.md).
- For open work: [`TODO.md`](../TODO.md); for the latest stopping point: [`HANDOFF.md`](../HANDOFF.md).

## Feature navigation

| Feature / scope | Main folders | Start reading |
| --- | --- | --- |
| Game logic (ship, bullets, meteors, lives) | `SpaceshipX.asm` | `README.md` Terminology; procedure comments in the source |
| Build toolchain | `windbg/` | `README.md` Quick start; comments in `windbg/make.bat` |

## Classification & placement rules

`docs/` is classified by the question a document answers and by whether readers must follow it, never by author or audience.

| Folder | Answers | Binding | Examples |
| --- | --- | --- | --- |
| `specs/` | How the system works exactly: architecture, data layout, behavior | Descriptive; authoritative | game-loop spec, sprite struct spec |
| `rules/` | What must not regress; what to verify before delivery | Must follow | collision rules |
| `workflows/` | How to do one repo task end to end, in order | Follow the steps | Windows build workflow |
| `guide/` | Knowledge for judgment: principles, maintenance and troubleshooting notes | Apply with judgment | MASM / WinDbg debugging guide |
| `templates/` | Fill-in templates used inside this repo | Optional | — |
| `design/` | Why it was designed this way: trade-offs, decisions | Explains; not binding | weapon design |
| `tech/` | Which technologies are used and how they are implemented now | Descriptive | Irvine32 / console API notes |
| `agents/` | Portable agent guardrails, Evals, workflows, failure log | Per file | not created yet |

Placement rules:

- **Procedure vs knowledge vs condition**: A fixed end-to-end sequence goes in `workflows/`. Judgment principles go in `guide/`. Conditions the result must satisfy go in `specs/` or `rules/`.
- **Spec vs rules**: Definitions live only in `specs/`. A rule states what must not regress and links to the spec for the details.
- **Requirement vs origin**: The requirement lives in `rules/` or `guide/`. How it came about lives in `design/`, linked both ways.

## Maintenance

- Update only the documents a change actually affects. Do not maintain a file-by-file index.
- Update this page when routing or classification changes. Update the root `README.md` Repository Map only when a folder's responsibility changes.
- Use kebab-case. File names carry their category suffix (`README.md` excepted): `-spec.md`, `-rules.md`, `-workflow.md`, `-guide.md`, `-templates.md`, `-design.md`. `tech/` has no suffix.
