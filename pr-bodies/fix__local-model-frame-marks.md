## Summary

Text the Local model did not write (on-screen control names, History lines, the owner's request) is joined with the real prompt frame and tokenized in one call. Only "<|" was broken there, so a control named with marks such as `<think>` or `<tool_call>` reached the model intact. This PR breaks every such mark.

## Change

- New `iOS/Mind/Sources/DiveMind/Marks.swift`: `Marks.broken` puts a space after every "<", working on Unicode scalars so a joining character before the "<" cannot hide it.
- `Mind.swift`: `prompt` applies it to the whole request (replacing the "<|" rule), and `weigh` applies it to each candidate name so the list and the candidates still match. The mapping is one-to-one, so two labels cannot become the same candidate.
- `Tests/Flight/Moves.swift` and `policy.sh`: a check with a forged label.

## iOS and connection states

None changed. Text without "<" is encoded exactly as before. Text with "<" reaches the model with one extra space after it ("a<b" as "a< b").

## How it was checked

- Reviewed by reading only. **It has not been compiled or run**: it was prepared on a machine without Swift or Xcode, so `make test` could not run there. Please run `make test` before merging; I am glad to fix anything it turns up.
- The change was drafted with an AI assistant (Claude) and reviewed against the surrounding code by two further independent passes.

## Assumption to confirm

The fix assumes every added token of the downloaded tokenizer begins with "<". That fits the token ids used in the code, but `tokenizer.json` is not in the repository, so I could not check it.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01JekTfX1FUpgkoJESyLScpg
