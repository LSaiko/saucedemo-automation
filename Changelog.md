# Changelog

Format loosely follows [Keep a Changelog](https://keepachangelog.com/). Entries before this file existed are reconstructed from `TODO.md` and the README, not from tags.

## [Unreleased]

### Added
- `CLAUDE.md`, `Changelog.md` and `overview_architecture.md` (high / medium / low level documentation)
- README badges (CI, license, Python) and a Documentation section

## [1.0.0]

- Page Object Model suite (`pages/`) for login, inventory, cart and checkout; 37 tests (32 pass, 5 xfail)
- Function-scoped headless Chrome `driver` fixture; pytest-html report with screenshot on failure/xfail
- Parallel runs (pytest-xdist), flaky-test retries (pytest-rerunfailures, `no_rerun` marker)
- Pixel-diff visual regression with per-OS baselines and an `update_baselines` workflow dispatch
- CI matrix (Python 3.11-3.15 on Linux, 3.14 on Windows and macOS), weekly schedule, Dependabot, `requirements.lock` with a `lock` job
- MIT license
