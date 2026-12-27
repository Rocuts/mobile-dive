## Summary

`MindDownload.get(_:)` passed each model part to `URLSession.download` with no upper bound; the listed size fed only the progress figure. A body larger than its part was written to disk whole before `unpack` hashed and rejected it. This PR stops such a transfer early.

## Change

All in `iOS/App/MindDownload.swift`:

- `Watch`, the per-task delegate that already polls for progress, now gets the part's listed size and cancels the task when the announced length or the bytes received exceed it.
- The session sends `Accept-Encoding: identity`, and `Watch` cancels a response with any other `Content-Encoding`, so the counted bytes are the stored bytes.
- A cancel by `Watch` becomes the existing "Part of the AI arrived damaged. Try again." fault, so the five-try limit still applies. A stop by the owner still ends as "download stopped".

## iOS and connection states

None changed for a genuine download: `Tools/pack-mind.py` takes each size from the released file's exact length, so a real part equals the limit and passes.

## How it was checked

- Reviewed by reading only. **It has not been compiled or run**: it was prepared on a machine without Swift or Xcode, so `make test` could not run there. Please run `make test` before merging; I am glad to fix anything it turns up.
- The change was drafted with an AI assistant (Claude) and reviewed against the surrounding code by two further independent passes.
- No test was added: `Tests/Flight/LiveDouble.swift` replaces `MindDownload` with a stub.

## Limits

- The cap is polled every 400 ms, so a part can overshoot by that much traffic.
- A `Content-Length` smaller than listed is not refused up front; the SHA-256 check still rejects it.
- That GitHub serves these `.lzfse` files without a content encoding is my expectation, not something I checked over the network.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01JekTfX1FUpgkoJESyLScpg
