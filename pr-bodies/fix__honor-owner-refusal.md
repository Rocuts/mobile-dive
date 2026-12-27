## Summary

When a step needs the owner's confirmation and the owner says no, `carryOut` in `iOS/App/RouterCall.swift` still reported the step as allowed. It now returns a failed outcome with "The owner says no. Don't do it.", so the step is not carried out.

## Change

- `iOS/App/RouterCall.swift`: the `.confirm` refusal branch returns `outcome(false, …)`. One line of behaviour, two lines of diff.

## iOS and connection states

None changed. Steps the owner allows behave as before.

## How it was checked

- Reviewed by reading only. **It has not been compiled or run**: it was prepared on a machine without Swift or Xcode, so `make test` could not run there. Please run `make test` before merging; I am glad to fix anything it turns up.
- The change was drafted with an AI assistant (Claude) and reviewed against the surrounding code by two further independent passes.
- No test was added: no script under `Tests/` compiles `RouterCall.swift` today.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01JekTfX1FUpgkoJESyLScpg
