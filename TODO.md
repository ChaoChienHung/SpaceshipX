# TODO

## Task rules

- Write one task per checkbox with a clear outcome and acceptance criteria.
- Record scope and dependencies only when they affect implementation.
- Keep long-term ideas here until they are accepted, rejected, or completed.
- A task may be a broad direction with optional sub-items nested two spaces under it (`  - [ ]`). Put acceptance on the parent when the sub-items are steps toward it, or on each sub-item when they ship separately.
- Check a parent only after every sub-item is checked or removed; `python3 tools/check_docs.py` flags a checked item with an unchecked sub-item.

## Task classification

- `P0..P4` describe importance and impact, not implementation cost.
- `Agent-friendly`: clear rules and acceptance; can be delegated with little confirmation.
- `Author-driven`: depends on the owner's judgment, taste, naming, direction, or writing intent.
- Quick test: if the core of a task is "build it", it leans Agent-friendly; if it is "decide what it should be or say", it leans Author-driven. High priority does not imply Author-driven.

## Agent-friendly

- [ ] Add detailed code comments to improve readability and maintainability
  - **Context:** Commits `5349a76` and `6b62bcc` added and refactored a lot of comments. Confirm that every procedure is covered before closing this.
  - **Scope:** `SpaceshipX.asm`
  - **Acceptance:** Every `proc` has a header comment (purpose, inputs, registers used, side effects), and non-obvious branches are explained. The file still assembles with `make.bat`.

## Author-driven

- [ ] Implement additional weapon types featuring unique bullet trajectories
  - **Decision needed:** Which weapons, what trajectory each one has, and how the player switches or obtains them.
  - **Acceptance:** Each new weapon can be selected in-game, its bullets follow the specified trajectory within the playfield borders, and its bullets destroy meteors.

- [ ] Highscore feature
  - **Decision needed:** What counts toward the score, whether the high score persists between runs (a file) or only for the session, and where it is shown.
  - **Acceptance:** The best score is tracked and displayed according to that decision. The game still builds with `make.bat`.

## Discussion

- More items (collectibles), extra lives, and advanced enemy patterns are planned for future updates. What they are has not been decided yet.
- An earlier README listed `W` / `S` as movement keys, but `InputKey` only handles `a` / `d`. Should vertical movement be added?
