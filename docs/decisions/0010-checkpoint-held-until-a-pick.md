---
status: accepted
date: 2026-12-05
---

# The checkpoint holds until a pick, round by round

Supersedes the "one checkpoint" part of [0003](0003-one-checkpoint-then-edit.md). Its other part stands: after the pick, every kit file is an edit of `brand/mark.svg`.

## Context and problem statement

The checkpoint showed three concepts and offered two answers: pick one, or ask for changes to the pick. A user who disliked all three, or who wanted to add context the brief missed, had to start `/brand-create` again, which 0003 had listed as an accepted downside. How should the run respond to feedback at the checkpoint?

## Considered options

- Keep one checkpoint; the user restarts the run
- Hold the checkpoint until a pick, with rounds that refine, combine, redraw or re-brief, sorted from the user's free text
- Hold the checkpoint, but always draw three new concepts per round

## Decision outcome

Chosen option: hold until a pick, with rounds sorted by kind, because it keeps the user on the idea until they agree without making them restart or learn commands.

- Refine and combine draw one concept; "none of these" draws three from unused shortlist lines first; new context updates the brief and the shortlist first.
- Feedback goes to the brief's `## Rounds` section and to the designers, never to the blind reviewer, so the name test (`brd:CNC-03`) stays blind.
- Each round has its own folder, `brand/concepts/r<n>/<x>`, and any earlier concept can still be picked. `finish` deletes `brand/concepts/`: concepts are scratch; the brief keeps the text record.
- No round limit. After `rounds_before_brief_nudge` rounds (3, an assumption) the run suggests revisiting the brief.

### Consequences

- Good, because a user who dislikes all three concepts stays in the run, and the brief records what they asked for, which matters for authorship (`brd:LGL-04`, A14).
- Good, because refine and combine rounds cost one agent, not three.
- Bad, because a long run spends more agent time, and a misread feedback kind costs one round.
