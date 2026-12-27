## Summary

"Paste a key instead" read the pasteboard and saved whatever `sk-or-` key was there, without showing it. Other apps and websites can change the pasteboard, so the owner had no way to see which key was adopted. This PR adds a confirmation that shows the key's ends.

## Change

- `iOS/App/RouterPage.swift`: `add()` now only holds the copied value and shows an alert, "Is this your key?", with the first 12 and last 4 characters. Only "Use this key" passes that same captured string on to the existing check, save and switch; the pasteboard is not read again. Cancel sends and saves nothing.
- `iOS/App/RouterSetup.swift`: `RouterCatalog.ends`, the masking helper.
- `Tests/Flight/Moves.swift`: a check of the masking with a made-up key. `Tests/Flight/policy.sh`: a source check that `add()` does not save directly.

Both screens that offer the button share `RouterButtons`, so both get the alert.

## iOS and connection states

- Pasting a key needs one more tap.
- The request to OpenRouter that checks the key now happens after that tap, not before.

## How it was checked

- Reviewed by reading only. **It has not been compiled or run**: it was prepared on a machine without Swift or Xcode, so `make test` could not run there. Please run `make test` before merging; I am glad to fix anything it turns up.
- The change was drafted with an AI assistant (Claude) and reviewed against the surrounding code by two further independent passes.
- `bash -n Tests/Flight/policy.sh` passes, and the new source check, run by itself, passes on the changed file.
- This is an interface change, and CONTRIBUTING asks for simulator examples. I could not produce one without Xcode; I can add screenshots once I have a Mac at hand.

## Not done

The alert does not show the label and limit from `GET /api/v1/key`, and Your AI does not show the saved key's ends.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01JekTfX1FUpgkoJESyLScpg
