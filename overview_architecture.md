# Overview and architecture

Three tiers: **High** (why and what), **Medium** (how it is organised and run), **Low** (file and function notes).

---

## HIGH LEVEL

### Purpose

A portfolio-grade UI regression suite for the public demo shop https://www.saucedemo.com. It demonstrates a maintainable Selenium setup: Page Objects, explicit waits, parallel execution, flaky-test policy and visual regression across three operating systems.

### What is tested

- Login (valid, locked-out, wrong password, empty fields, performance_glitch_user)
- Inventory (add/remove, four sort orders, item detail, logout)
- Cart (contents, remove, continue shopping, empty-cart checkout)
- Checkout (full flow with totals, field validation, cancel paths, back home)
- Persona accounts (problem_user, error_user, visual_user): happy paths plus their known bugs as strict xfails
- Visual regression of login, inventory and cart pages

Case list: `docs/test-cases.md`. Results: `docs/test-results.md`.

### System under test

saucedemo.com, a public React shop with fixed demo accounts. No test data is created server-side; state lives in the browser session, so each test gets a fresh browser.

### Fit in a QA strategy

This is the end-to-end / UI layer of the pyramid: a small number of user-journey checks plus layout checks. It does not cover API, performance or accessibility. Known site bugs are recorded as strict xfails so they stay visible and a fix is noticed.

### CI flow

GitHub Actions (`.github/workflows/ci.yml`) on push, pull request, weekly cron (Monday 06:17 UTC) and manual dispatch.

```
push / PR / cron / dispatch
   |-- lock : uv pip compile; fail if requirements.lock is stale
   `-- test : matrix (Ubuntu x Python 3.11-3.15, Windows 3.14, macOS 3.14)
         pip install -r requirements.lock -> pytest -> upload report.html
         (failure: upload visual/diffs/; dispatch with update_baselines: regenerate + upload baselines)
```

Dependabot opens grouped weekly PRs for pip and GitHub Actions.

### Key design decisions

- **Page Objects only in tests**: locators and waits are changed in one place
- **Explicit waits, no sleeps**: all lookups via `WebDriverWait`; clicks retry on stale/intercepted elements
- **Fresh browser per test, chromedriver resolved once per session**: isolation without repeated network calls
- **Retries are visible**: a pass after retry is labelled FLAKY, not passed (`docs/flaky-policy.md`)
- **Strict xfail for known bugs**: documents behaviour and flags unexpected fixes
- **Per-OS visual baselines**: font rendering differs by OS, so each OS compares to its own PNGs
- **Locked dependencies**: `requirements.lock` for reproducible CI, checked by a `lock` job

---

## MEDIUM LEVEL

### Module map

| Path | Role |
|---|---|
| `pages/base_page.py` | Shared waits, `find`, `find_all`, `click` (with retry), `type`, `text_of` |
| `pages/login_page.py`, `inventory_page.py`, `cart_page.py`, `checkout_page.py` | One class per page |
| `tests/test_*.py` | Functional tests per area; `test_personas.py` covers persona accounts |
| `tests/visual/` | Screenshot comparison tests |
| `conftest.py` | `driver` fixture, `chromedriver_path` (session), `--update-baselines`, report hooks |
| `visual/visual_utils.py` | Capture and pixel-diff helpers; `visual/baselines/{win32,linux,darwin}/` |
| `pytest.ini` | `-n auto`, `--reruns 2 --reruns-delay 3`, HTML report, `no_rerun` marker |
| `requirements.txt` / `requirements.lock` | Minimum versions / exact pins |
| `docs/` | Test cases, results, flaky policy |

### Data and fixture flow

1. Session: `chromedriver_path` resolves the driver binary once (webdriver-manager)
2. Per test: `driver` starts headless Chrome (1280x900), stores it on `request.node._driver`, quits on teardown
3. Test builds page objects from the driver and drives the flow. Credentials are saucedemo's public demo accounts, hardcoded in tests
4. `pytest_runtest_makereport` attaches a screenshot and URL to the HTML report on failure or xfail

### Running locally

```bash
python -m venv .venv && source .venv/bin/activate   # .venv\Scripts\activate on Windows
pip install -r requirements.lock
pytest                      # parallel, with retries
pytest -n 0 --reruns 0      # debugging
```

Needs Python 3.11+ and Google Chrome.

### Running in CI

See the CI flow above. To regenerate baselines for all OSes: Actions, CI, Run workflow, tick `update_baselines` (or `gh workflow run ci.yml -f update_baselines=true`), review the uploaded artifacts, commit.

### Reporting

- `reports/report.html`: single-file pytest-html report with Flaky column, Rerun rows, failure screenshots. Uploaded as `pytest-html-report-<os>-py<version>` on every CI job
- `visual/diffs/`: current shot plus `<name>_diff.png` mask; uploaded on failure

---

## LOW LEVEL

### `pages/base_page.py`

- `BasePage(driver, timeout=15)` builds `wait` and `retry_wait`; `retry_wait` ignores `StaleElementReferenceException`, `ElementClickInterceptedException`, `ElementNotInteractableException`
- `find` waits for visibility; `find_all` waits for presence of the first match then returns all
- `click` polls `element_to_be_clickable` and clicks inside the retry wait
- `type` clears then sends keys

### Page objects

- Locators are class-level `(By, value)` tuples, preferring ids and `data-test` attributes (`LoginPage.ERROR`, `CheckoutPage.ERROR`); class names for lists and totals
- `InventoryPage`: `_slug` turns a product name into its button id suffix (`add-to-cart-<slug>`, `remove-<slug>`); `sort_by` takes `az|za|lohi|hilo`; `cart_count` returns 0 when the badge is absent and retries on a stale badge; `logout` re-clicks the burger menu up to 3 times because the first click can be swallowed during hydration
- `CheckoutPage`: `_money` parses summary labels; `subtotal`, `tax`, `total` return numbers for arithmetic checks
- `LoginPage.open` loads `URL` and waits for the login button

### `conftest.py`

- `pytest_collection_modifyitems`: `no_rerun` marker becomes `flaky(reruns=0)`
- `driver`: disables the password-leak popup via Chrome prefs; remove `--headless=new` to watch locally (run serially)
- `pytest_report_teststatus` / `pytest_html_results_table_*`: FLAKY status and Flaky column; duplicate Rerun rows are dropped
- Screenshot capture is wrapped so a hung renderer cannot kill the run

### `visual/visual_utils.py`

- `capture_screenshot(driver, name, baseline=None)`: waits for `document.fonts` and images, then CDP `Page.captureScreenshot` with `captureBeyondViewport`. Writes the baseline if absent, otherwise `visual/diffs/<name>.png`
- `compare_screenshots(baseline, current, threshold=0.02)`: pixel counts as changed if any channel differs by more than `PIXEL_TOLERANCE` (32); size mismatch fails; writes a diff mask
- `check_visual` fixture (in `tests/visual/test_visual_regression.py`): missing baseline is a skip locally and a failure when `CI` is set

### Waits and retries

| Layer | Mechanism |
|---|---|
| Element lookup | `WebDriverWait` + expected_conditions (15 s) |
| Click | `retry_wait` on stale/intercepted/not-interactable |
| Test | pytest-rerunfailures, 2 reruns, 3 s apart, except `no_rerun` |
| Visual capture | wait for fonts/images |

### Environment variables and options

- `CI`: set by GitHub Actions; makes a missing visual baseline fail
- `--update-baselines`: pytest option defined in `conftest.py`
- No other environment variables; credentials are public demo accounts

### Extension points

- New page: subclass `BasePage` in `pages/`, add tests under `tests/`
- New visual check: add a test using `check_visual`, run with `--update-baselines`, review and commit the PNG for each OS (use the CI dispatch for Linux and macOS)
- New known bug: `@pytest.mark.xfail(strict=True, reason=...)`
- New dependency: edit `requirements.txt`, regenerate the lock
