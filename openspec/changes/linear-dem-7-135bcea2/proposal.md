# Proposal: DEM-7 testing eksperiment

## Why
DEM-7 ("testing eksperiment", label `autopilot`) has no requirements beyond its title. It is an experiment to exercise the autopilot flow end to end. `openspec/specs/` is empty, so there is no product baseline to change.

## What Changes
- Make no user-visible behavior change.
- Add one regression test that pins current title handling in `addTodo` (inner whitespace is preserved, `null`/`undefined` titles are rejected with `BAD_TITLE`).
- Add a baseline `todo-list` capability spec delta that records this existing behavior.

## Impact
- Files: `src/todo.test.js` only (plus this change directory).
- No dependencies, no API or UI changes.
- Assumption: the issue is a pipeline smoke test. If real behavior was intended, the issue needs clarification before implementation.
