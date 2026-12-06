# Playwright Python UI Automation Framework

A portfolio-grade end-to-end UI automation framework built with **Python, Playwright and pytest**. It demonstrates a maintainable Page Object Model, environment-driven configuration, isolated browser contexts, reusable components, failure screenshots, HTML reporting, and CI execution.

> **AUT is a public practice application:** [Sauce Demo](https://www.saucedemo.com/). The framework does not belong to or claim affiliation with Sauce Labs. Use it for learning and portfolio demonstration only.

## Highlights

- Page Object Model with small, reusable page classes
- Chromium / Firefox / WebKit selection through `BROWSER`
- Isolated browser context and page per test
- Explicit, stable `data-test` selectors
- Environment-based URL, credentials, timeouts and headless mode
- Automatic screenshot on failed test
- pytest markers (`smoke`, `regression`, `checkout`)
- HTML report, logging, and GitHub Actions workflow
- End-to-end checkout flow plus negative login and sorting coverage

## Project structure

```text
01-playwright-python-ui-framework/
├── .github/workflows/ci.yml
├── config/settings.py
├── pages/
│   ├── base_page.py
│   ├── login_page.py
│   ├── inventory_page.py
│   ├── cart_page.py
│   └── checkout_page.py
├── tests/
│   ├── conftest.py
│   ├── test_login.py
│   ├── test_inventory.py
│   └── test_checkout.py
├── utils/logger.py
├── .env.example
├── .gitignore
├── pytest.ini
└── requirements.txt
```

## Prerequisites

- Python 3.10 or newer
- Chromium, Firefox, or WebKit browser binaries installed by Playwright
- Internet access to reach the public demo application

## Quick start

### Windows PowerShell

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
playwright install chromium
Copy-Item .env.example .env
pytest
```

### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
playwright install chromium
cp .env.example .env
pytest
```

The demo credentials are public practice credentials. Keep real credentials in environment variables; never commit `.env` files or production secrets.

## Run options

```bash
pytest -m smoke
pytest -m regression
pytest -m checkout
pytest tests/test_login.py -v
pytest --headed
BROWSER=firefox pytest
BROWSER=webkit pytest
pytest -n auto
```

On PowerShell, set an environment variable with `$env:BROWSER="firefox"` before running pytest.

## Reports and artifacts

After a test run, open `reports/pytest-report.html`. Screenshots for failed tests are written under `reports/screenshots/`. These are generated artifacts and are intentionally excluded from Git.

## Configuration

Copy `.env.example` to `.env` and adjust values when needed:

| Variable | Default | Purpose |
|---|---|---|
| `BASE_URL` | `https://www.saucedemo.com` | Application under test |
| `BROWSER` | `chromium` | `chromium`, `firefox`, or `webkit` |
| `HEADLESS` | `true` | Run without a visible browser |
| `DEFAULT_TIMEOUT_MS` | `10000` | Playwright action/assertion timeout |
| `APP_USERNAME` | `standard_user` | Demo login username |
| `PASSWORD` | `secret_sauce` | Demo login password |

## Test coverage

| Area | Scenarios |
|---|---|
| Authentication | Valid login, invalid password, locked-out user |
| Inventory | Product list, price low-to-high sorting, add item to cart |
| Cart | Added product is visible in cart |
| Checkout | Required details, order completion confirmation |

## Engineering notes

- Tests assert user-visible outcomes rather than implementation internals wherever practical.
- A new browser context is created for each test to prevent state leakage.
- Locators use the demo application's `data-test` attributes where available.
- Public demo services can change or become temporarily unavailable; such failures are external to the framework.

## CI

The GitHub Actions workflow installs Python dependencies and Chromium, runs the suite, and uploads the HTML report even when tests fail. The public demo site must be reachable from the runner.

## License

MIT. See `LICENSE`.
