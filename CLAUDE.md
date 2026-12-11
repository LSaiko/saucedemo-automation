# CLAUDE.md

Guidance for AI assistants working in this repo. Human-facing docs: `README.md`, `overview_architecture.md`.

## What this is

Selenium + pytest UI suite for https://www.saucedemo.com (Page Object Model, headless Chrome, pytest-html, pixel-diff visual regression). 37 tests: 32 pass, 5 xfail (known site bugs on the problem/error/visual personas).

## Commands

```bash
pip install -r requirements.lock      # use a venv; the lock pins exact versions
pytest                                # -n auto --reruns 2 --reruns-delay 3 + HTML report (see pytest.ini)
pytest -n 0 --reruns 0 -k <name>      # serial, no retries: for debugging
pytest tests/visual --update-baselines  # overwrite this OS's visual baselines
```

After editing `requirements.txt`, regenerate the lock (CI's `lock` job fails otherwise):
`uv pip compile requirements.txt --universal --python-version 3.11 -o requirements.lock`

## Layout

- `pages/`: Page Objects (`BasePage` + login/inventory/cart/checkout). Locators are class constants; actions are methods
- `tests/`: tests use page objects only, never raw Selenium. `tests/visual/` holds screenshot-diff tests
- `conftest.py`: `driver` fixture (function-scoped headless Chrome), `--update-baselines` option, failure screenshots, flaky reporting
- `visual/visual_utils.py`: `capture_screenshot`, `compare_screenshots`; baselines in `visual/baselines/<sys.platform>/`
- `docs/`: test cases, results, flaky policy

## Conventions

- Explicit waits only (`BasePage.find/click`); never `time.sleep()`. Clicks go through `retry_wait` to survive React re-renders
- New page behaviour goes in a page object method, then the test calls it
- Validation-error tests that must never be retried get `@pytest.mark.no_rerun`
- Known site bugs are `@pytest.mark.xfail(strict=True, reason=...)` so a fix upstream turns the run red
- Visual baselines are per-OS; do not copy one OS's PNGs to another. Regenerate via the `update_baselines` workflow dispatch
- Keep the test count/numbers in README, `docs/test-results.md` and `TODO.md` consistent with real runs; do not invent results
- Update `Changelog.md` for user-visible changes
