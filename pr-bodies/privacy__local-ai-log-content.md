## Summary

The Local AI log, and so the debug report built from it, held what was said, typed, read on screen and answered. This PR logs the kind of step and lengths instead.

## Change

- Log calls in `RouterCall.swift`, `PhoneEars.swift`, `PhoneMind.swift` and `FlightLive.swift` now record the step kind (from the app's fixed tool list, anything else as "other"), the outcome, timing and a character count through a new `MindLog.size`.
- No longer written: spoken and typed text, control labels, tap coordinates, the front app's name, model answers, and the failure reason of a typing step (it quotes characters of the text).
- The log moves to `on-this-iphone-2.log`, and `MindLog.woke()` deletes the old `on-this-iphone.log` at launch, so text from earlier builds cannot enter a new report.
- The two report footers (`FaultView.swift`, `OnPhonePage.swift`) and `Docs/Architecture.md` describe the new contents.
- `Tests/Flight/policy.sh` gains a source check that fails if a log call in those files interpolates such content. It is a pattern match over known names, not a proof.

Still logged on purpose: fixed Settings page and switch names, "home screen" versus "an app", yes/no answers, system error text.

## iOS and connection states

- The first launch after the update starts a fresh Local log.
- The debug report is less detailed: no words, app names, labels or coordinates.
- What the AI accepts or does in a call is not meant to change.

## How it was checked

- Reviewed by reading only. **It has not been compiled or run**: it was prepared on a machine without Swift or Xcode, so `make test` could not run there. Please run `make test` before merging; I am glad to fix anything it turns up.
- The change was drafted with an AI assistant (Claude) and reviewed against the surrounding code by two further independent passes.
- `bash -n Tests/Flight/policy.sh` passes, and the new check's grep, run by itself on the changed files, flags no line.

## Not done

- No "Clear log" action, and "Copy debug report" under Settings still copies without a preview.
- `Website/public/privacy.html` still says the log holds what the AI "heard, chose and typed". That stays true for installed builds, so I left the timing of that edit to you.

## Note

This touches the same lines of `MindLog.swift` as the log-storage PR (`privacy/local-ai-log-storage`). Whichever merges second needs a rebase; I will do it.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01JekTfX1FUpgkoJESyLScpg
