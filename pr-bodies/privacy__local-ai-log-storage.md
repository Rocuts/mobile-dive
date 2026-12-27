## Summary

Tightens how the Local AI log (`Application Support/on-this-iphone.log`) is stored.

## Change

- `iOS/App/MindLog.swift`: the log is excluded from backups before every open for writing, and nothing is written if the exclusion fails. It is created and trimmed with `completeUnlessOpen` file protection. A new `MindLog.clear()` deletes it.
- `iOS/App/PhoneMind.swift`: `remove()` calls `MindLog.clear()`, so removing the Local AI also removes its log.

## iOS and connection states

- A log that is not already open cannot be opened while the phone is locked.
- After "Remove it", the old log is gone.
- Backups made before this change still hold the old log.

## How it was checked

- Reviewed by reading only. **It has not been compiled or run**: it was prepared on a machine without Swift or Xcode, so `make test` could not run there. Please run `make test` before merging; I am glad to fix anything it turns up.
- The change was drafted with an AI assistant (Claude) and reviewed against the surrounding code by two further independent passes.
- No test was added: no script under `Tests/` compiles `MindLog.swift` or the real `PhoneMind.swift`.

## Note

This touches the same lines of `MindLog.swift` as the log-content PR (`privacy/local-ai-log-content`). Whichever merges second needs a rebase; I will do it.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01JekTfX1FUpgkoJESyLScpg
