## Summary

OpenRouter sign-in hands out the callback `http://localhost:1456/callback/<state>`, and `localhost` also names `::1`, but the listener was bound to `127.0.0.1` only. This PR holds both loopback addresses for the length of the sign-in.

## Change

- `iOS/App/BrowserLogin.swift`: for `.openRouter`, listeners on `127.0.0.1:1456` and `[::1]:1456`. `onReady` (which opens the page) runs only once both are ready. If either fails or waits, the flow ends with the existing "Sign-in isn't available…" error. Both are cancelled in cleanup. Most of the diff in `wait` is indentation from the per-listener loop.
- ChatGPT sign-in keeps its single `127.0.0.1:1455` listener. The callback URL, Host check, path check, connection cap, timeout and PKCE are unchanged.

## iOS and connection states

OpenRouter sign-in now ends with that existing error when `[::1]:1456` cannot be held. Before, it went ahead.

## How it was checked

- Reviewed by reading only. **It has not been compiled or run**: it was prepared on a machine without Swift or Xcode, so `make test` could not run there. Please run `make test` before merging; I am glad to fix anything it turns up.
- The change was drafted with an AI assistant (Claude) and reviewed against the surrounding code by two further independent passes.
- No test was added: `Tests/Flight/run.sh` leaves out the live account client, and no script compiles `BrowserLogin.swift`.

## Worth a device run

That iOS lets one app hold port 1456 on both addresses at once (I expect so), and that sign-in completes.

## Not done

A move to `ASWebAuthenticationSession`, which would be a larger change to the flow.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01JekTfX1FUpgkoJESyLScpg
