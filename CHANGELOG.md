# Changelog

All notable changes to this project are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the plugin uses [semantic versioning](https://semver.org/). A release is a change to `plugin/.claude-plugin/plugin.json`'s `version`; installed copies update only when it rises.

## [Unreleased]

## [0.7.1] - 2026-12-05

### Fixed

- The live page's tab shows the brand-studio mark; while a question is open the mark gets a red dot. Before, the tab showed only a bare dot while a question was open and no icon otherwise.

## [0.7.0] - 2026-12-05

### Changed

- The concept checkpoint holds until you pick. Instead of picking, you can say what to change, on the page or in the terminal: refine one concept, combine two, ask for new directions ("none of these") or add context to the brief. `/brand-create` says which it heard and draws the next round; you can still pick a concept from an earlier round. After three rounds without a pick it suggests revisiting the brief ([0010](docs/decisions/0010-checkpoint-held-until-a-pick.md)).
- Concepts live in one folder per round, `brand/concepts/r<n>/<x>`, with ids such as `r1-a`; `brdlive.py recommend` takes an id. The brief gains a `## Rounds` section with your feedback; the blind reviewer never reads it.
- `brdlive.py finish` deletes `brand/concepts/` once a concept is picked: concepts are scratch files, and the pick lives on as `brand/mark.svg`. A run stopped at the checkpoint keeps them.
- A brand folder from 0.6.0 or earlier (`brand/concepts/a`) no longer shows its concepts on the live page after `refresh`.

### Fixed

- `brdrender.py` renders a concept into its own folder at any depth, so concepts in one round no longer share a `renders/` folder.

## [0.6.0] - 2026-11-28

### Added

- `brdlive.py say "<text>"` puts a progress message on the step in progress, and `/brand-create` posts every message it gives you in the terminal there too, so the live page's "Working on" card tells the same story as the terminal.
- Every question is asked in both places: `ask` prints the question, its suggestion and options for the terminal, and `/brand-create` records a terminal answer with `answer` so the page shows it as recorded. You can answer in either place.

### Changed

- The live page shows work from the start: a new run opens with the brief in progress, and finishing a step (or picking a concept) starts the next one at once, so there is no idle gap between steps.
- The live sections of the page carry a green "LIVE" label instead of a dot.
- Pending steps in Progress are shown in a readable grey, so they no longer look gone while a later step runs.
- The last three steps (story and brand sheet, exports, final review) are one step, "Brand sheet, exports and final review", and `/brand-create` starts it when it reaches the brand sheet. They ran inside the kit and were ticked off together at the end, so they never showed as in progress.
- The "Working on" card says "Got it" only for the step in progress when your answer arrived; a later step reads "Claude is working on this step now".

## [0.5.3] - 2026-11-28

### Added

- When you answer on the live page, the button shows "Sending…", then the answer appears in a green "✓ Recorded" list at the top, saying whether you kept the suggestion or changed it. The list comes from what the server stored, so it confirms the answer was recorded. A failed send shows an inline message instead of a browser alert.
- While the run works, the live page says on what: after you answer, a card with a spinner reads "Working on: <step>" where the question was, and the top bar and tab title name the same step, so it is clear the plugin has moved on and nothing is needed from you.
- When a question is waiting, the live page says so: the tab title reads "● Your turn", the tab icon gets a dot, and the page scrolls to the question once. Before, only the link in the terminal pointed you there.

### Fixed

- `brdrender.py` renders a file inside `brand/concepts/<x>/` into that concept's own `renders/` folder by default. All three concept files are named `concept.svg`, so renders that fell back to the shared `brand/renders/` overwrote each other, the name test and render rules could judge one concept's images as another's, and the live page, which reads each concept's own folder, showed no renders. The designer and reviewer instructions no longer pass `--out` for concepts ([#1](https://github.com/zepedrosilva/brand-studio/issues/1)).
- The live page shows the Pick A/B/C buttons. They need a live connection, but the first successful poll only redrew the page when the state had changed, so the page stayed in snapshot mode and the buttons never appeared.
- The own-word question on the live page explains the term, with an example, before the suggested answer ([#2](https://github.com/zepedrosilva/brand-studio/issues/2)).

## [0.5.2] - 2026-11-27

### Fixed

- The author name is written with its accent: José Silva.

## [0.5.1] - 2026-11-27

### Fixed

- The plugin homepage points at the new site address, zepedro.com/plugins/brand-studio/.

## [0.5.0] - 2026-11-27

First public release. Five private iterations (0.1.0 to 0.4.0, 2026-11-18 to 2026-11-19) were folded into this one.

### Added

- `brand-core` skill: eight principles, the `brd` rule catalogue in twelve families (DEC, CNC, CTR, CAP, CRF, TYP, SET, SEC, EVD, LGL, PAL, POS), severities, statuses, evidence levels and source labels, the brief declaration, thresholds, legal notes (US-centred, warnings only), and colour, type and positioning references.
- `brand-create` skill: narrative to brief, a metaphor shortlist, three greyscale concepts drawn in parallel, one checkpoint with a recommendation, then the kit (variants, palette roles with OKLCH ramps, outlined wordmark, lockups, optional icon set, brand sheet), at scope A, B or C. It runs a live page on 127.0.0.1 that becomes the final brand design brief.
- `brand-review` skill: SVG review with rule IDs and an evidence level per finding; vision-only, provisional review for PNG or JPG.
- `brand-designer` and `brand-reviewer` agents on different models, so the reviewer does not grade its own work.
- Optional scripts: `brdcheck` (deterministic SVG checks), `brdrender` (renders and the export set), `brdtext` (shaped, kerned wordmark outlines), `brdinuse` (the kit placed in applications, every colour pair measured) and `brdlive` (the live page). Python 3 standard library, except `brdtext`, which needs `fontTools`.
- `install-deps.sh` and a tool check at the start of `/brand-create` and `/brand-review`: missing tools are listed, the user is asked once whether to install them (the renderer through the system package manager, `fontTools` and `uharfbuzz` in a private venv under the plugin's data folder), and the run degrades to `judgment` evidence only on a no.
- `brd:CNC-03`, the name test: a reviewer guesses what each mark means with no text beside it. Added after a full run in which abstract concepts passed every check and still meant nothing next to the name.
- Research behind every rule and number: `plugin/research/`, 81 cited sources with check and recheck dates.
