# Design: DEM-7

## Approach
Test-only change. `addTodo` in `src/todo.js` already does `String(title ?? "").trim()` and throws `BAD_TITLE` on empty. Add tests that lock this in. No production code changes.

## Alternatives considered
- Inventing a feature: rejected, since the issue gives no requirements.

## Testing
`node --test` must pass, including the new test cases.
