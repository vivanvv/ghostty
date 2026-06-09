# Ghostty #2526 Notes

Date: 2026-06-08

## Summary

This change handles macOS standard scrolling keybindings in `SurfaceView_AppKit.doCommand(by:)`.
When AppKit emits the standard scroll selectors, Ghostty now maps them to existing scroll actions:

- `scrollToBeginningOfDocument` -> `scroll_to_top`
- `scrollToEndOfDocument` -> `scroll_to_bottom`
- `scrollPageUp` -> `scroll_page_up`
- `scrollPageDown` -> `scroll_page_down`

The implementation also prevents the same key event from being sent to the PTY after Ghostty has handled it as a scroll action.

## Files Changed

- `macos/Sources/Ghostty/Ghostty.Surface.swift`
  - Adds `canonicalMode`, which reads the PTY termios state and returns whether `ICANON` is enabled.
- `macos/Sources/Ghostty/Surface View/SurfaceView_AppKit.swift`
  - Tracks when `doCommand(by:)` handled the current key event.
  - Maps standard AppKit scroll selectors to Ghostty scroll actions.
  - Skips handling if the key is explicitly bound by Ghostty config.
  - Skips handling in raw mode so apps like vim, less, and full-screen TUIs still receive Home/End/PageUp/PageDown.

## Prior Issue Context

- [#2526](https://github.com/ghostty-org/ghostty/issues/2526) asks Ghostty to respond to macOS standard scrolling keybindings, especially Fn-arrow behavior exposed through AppKit's `doCommand(by:)`.
- [#10003](https://github.com/ghostty-org/ghostty/pull/10003) previously added native macOS movement support and was merged, but it was related to hard-coded key behavior.
- [#12245](https://github.com/ghostty-org/ghostty/pull/12245) later fixed a regression where Super+Up/Super+Down could not be rebound, identifying the earlier hard-coded behavior as the cause.

This patch tries to satisfy #2526 without repeating that regression: it handles AppKit standard selectors, respects existing Ghostty keybindings, and only claims the key while the PTY is in canonical mode.

## Verification

Automated checks passed:

- `swiftlint lint --strict`
- `git diff --check`
- `./build.nu --action build`
- `./build.nu --action test`
- `zig build test -Demit-macos-app=false`

Runtime confirmation:

- In normal shell/canonical mode, Home, End, Page Up, and Page Down reached the AppKit selector path and triggered the expected Ghostty scroll actions.
- Screenshots confirmed Home moved to `LINE-001`, End returned to the bottom, and page scrolling moved through scrollback.
- In raw mode, the patch saw the same selectors but did not scroll; the foreground raw-mode Python process received the expected escape bytes:
  - Page Up: `ESC [ 5 ~`
  - Home: `ESC [ H`
  - End: `ESC [ F`
  - Page Down: `ESC [ 6 ~`

Limit: synthetic Fn-arrow injection on this machine did not reproduce the real hardware Fn-arrow AppKit selector path, so the direct runtime confirmation used the equivalent standard selectors from Home/End/PageUp/PageDown.
