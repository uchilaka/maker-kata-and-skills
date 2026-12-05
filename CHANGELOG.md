# Changelog

Keep a Changelog format. Every entry says what it means for someone running the previous
version, not what the diff did.

## [Unreleased]

### Added

- Encryption baseline: three tiers (public / git-crypt / never-committed), with `log/`
  keyed per year so a key grant is bounded to one year of source material.
- `bin/doctor` — preflight checks, all of them for failures that are otherwise silent.
- `bin/kata` — `--prepare`, interactive run, `--review`, `--dry-run`.
- `bin/mount-skills` — links skills into `~/.claude/skills`, never clobbering.
- `bin/install` / `bin/worktree-init` — machine wiring and git-crypt-safe worktrees.
- `/kata-today` — a run menu that launches each practice block, with catch-ups first.
  It ships a signed Apple Journal Shortcut (`skills/kata-today/shortcuts/`) for voice
  entries: import it once per Mac instead of building it by hand.
- `.githooks/pre-commit` — refuses staged key material and plaintext on a tier-1 path.
- Skills: `pro-voice`, `kata-init`, `kata-release`.
- Skill: `make-design-system` — adapts one of 68 curated `DESIGN.md` inspirations into an
  original design system for Claude Design. The catalog is vendored from
  VoltAgent/awesome-claude-design (MIT) and regenerated with `scripts/build-catalog`;
  `scripts/check-design-md` catches dangling token references, missing sections and
  surviving source brand names offline.
- Katas: `read-a-subsystem`, `explain-it-to-a-twelve-year-old`. Tracks: systems, identity.
- Licensing: Apache-2.0 (code), CC BY 4.0 (prose), all rights reserved (`log/`).
- Markdown linting: one `.markdownlint-cli2.yaml` read by both the CLI and the VS Code
  extension, a warn-only pre-commit check over staged `*.md`, and a `Brewfile` pinning
  `markdownlint-cli2` and `gitleaks`. `.vscode/` settings travel with the clone, so
  lint-on-save needs no per-machine setup. A repo-wide run must name its paths —
  `markdownlint-cli2 "**/*.md"` — because the config sets no `globs:` on purpose: config
  globs are appended to command-line paths, which would widen the hook from the files you
  staged to the whole repo.

### Fixed

- `/make-design-system` asks before it decides: it reads the repo before the brief, a
  named inspiration skips only the shortlist (not the brief), light/dark is asked rather
  than assumed, and a blend's split is stated in the brief, before anything is written.
  Its final report is now three plain-text lines that end at the hand-off, with no
  passing checks listed. Held by tier-2 evals (`evals/run`, 14 scripted multi-turn
  cases in a sandboxed sample project), whose scripted checks self-test in `tests/run`.
- `/make-design-system` treats catalog rows as data. The category, name and *Feel* cells
  are upstream README text that reaches the model, so `--list` now labels its rows as
  data, not instructions, and `SKILL.md` says the same for the shortlist.
  `scripts/build-catalog` refuses a cell that is too long (60 characters, 160 for *Feel*)
  or holds characters outside a small allowlist, as it already did for slugs. A rebuild
  that hits this fails loudly and leaves `catalog.md` cut off at the refused row: restore
  it with git, then widen the allowlist on purpose in its own commit.
- `bin/doctor` no longer reports a loaded launchd agent as missing. The schedule check
  piped `launchctl list` into `grep -q` under `pipefail`, so the producer died of SIGPIPE
  and the pipeline returned 141 rather than grep's 0. `bin/doctor` can now exit 0 on a
  correctly installed machine, which was not previously reachable.
- `/make-design-system`'s `check-contrast` no longer passes translucent colours as if
  they were opaque: `#rrggbbaa` / `#rgba` alpha is composited onto the background (and a
  translucent background onto the canvas) before the ratio is taken, so `#00000010` text
  on white now fails at 1.15:1 instead of passing at 21:1. An `rgb()` value a component
  uses is now a one-line `FAIL colors.x is not a hex colour` rather than a traceback.
- `/make-design-system`'s `check-contrast` warns less when nothing is wrong. A
  transparent `-on-dark` / `-on-light` component in a file with no `canvas-dark` /
  `canvas-light` is now checked on the darkest / lightest canvas instead of every canvas,
  and a `canvas-*` key named for a non-surface colour (`canvas-border`) is no longer
  tried as a background.
- `/make-design-system`'s `check-contrast` reads four front-matter shapes it used to get
  wrong: a quoted component key (`"button-ghost":`) is reported under its own name, an
  empty colour value fails with `has no value` instead of a traceback, `*-disabled-hover`
  is exempt like `*-disabled`, and a file indented four spaces is read in full. Keys
  nested deeper than component properties now print a `warn` rather than vanishing.

### Known gaps

- `bin/kata` does not yet fetch feeds into the Scan block; `sources/feeds.opml` is a stub.
- No eval for `pro-voice`. The plan wants one before a second skill migrates onto it.
