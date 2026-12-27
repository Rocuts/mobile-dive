## Summary

iOS deletes an app's files with the app but keeps its Keychain items, so after delete and reinstall the app came up paired and signed in. This PR clears those items on a fresh install.

## Change

- New `iOS/App/FirstLaunch.swift`: `FirstLaunch.settle()` looks for a marker file, `Library/first-launch`, which iOS removes with the app. If it is missing and there is no trace of an earlier build, it clears the pairing record, the ChatGPT session and the OpenRouter key through their existing `clear()` functions, then writes the marker.
- Updates keep their items: if `flight.completedSetup` is set or `Documents/flight-check.json` exists, it only writes the marker.
- It runs in both `ControlHost` initialisers, before either model exists, and in `GlideAccount.restoreIfNeeded()`. On a locked phone or a failed delete it does nothing final and tries again.
- New `Tests/Flight/Reinstall.swift`, run from `policy.sh`: reinstall, restart, update, locked phone, refused delete, unwritable marker, with stand-ins for the Keychain and lock state.

The marker is a file, not a `UserDefaults` key, because defaults can read as empty in a process started before first unlock.

## iOS and connection states

- After delete and reinstall, the owner pairs and signs in again.
- A user updating from a build that left neither trace would be signed out once. I could not check what builds older than this source wrote.

## How it was checked

- Reviewed by reading only. **It has not been compiled or run**: it was prepared on a machine without Swift or Xcode, so `make test` could not run there. Please run `make test` before merging; I am glad to fix anything it turns up.
- The change was drafted with an AI assistant (Claude) and reviewed against the surrounding code by two further independent passes.
- `bash -n Tests/Flight/policy.sh` passes.

## Worth a device run

One real reinstall after signing in and pairing. `settle()` relies on `UIApplication.shared` existing when SwiftUI first evaluates the `@StateObject` values.

## Not done

The control-group Keychain items are not purged; they hold only the call button state and a one-byte marker.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01JekTfX1FUpgkoJESyLScpg
