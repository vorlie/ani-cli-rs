# ani-cli-rs 0.12.1

## Fixed

- Handle `Esc` and `Ctrl+D` (EOF on empty input) in interactive text prompts (`Search anime` and `Search anime release schedule`) so users can exit cleanly without `Ctrl+C` (#48).

## Changed

- Replaced `dialoguer::Input` with a custom `dialoguer::console`-backed text prompt preserving `ColorfulTheme` styling and standard line editing (`Backspace`, `Del`, `Home`/`End`, `Ctrl+A`/`Ctrl+E`, `Ctrl+U`, `Ctrl+W`, and `Ctrl+D` delete-at-cursor on non-empty input).
- Updated documentation provider paths, clarified macOS release support, and reorganized MkDocs stylesheets.

## Verification

- Verified formatting (`cargo fmt --check`), linting (`cargo clippy --all-targets`), the full test suite (`cargo test --all-targets`: 103/103 passing), and PTY smoke tests for `Esc` and `Ctrl+D` exit behavior.
