# Demoblaze POM Test Suite

A Python and Selenium automated test suite for the [Demoblaze](https://www.demoblaze.com/) e-commerce demo site. The project uses the Page Object Model (POM) to separate browser actions, element locators, and test scenarios, and produces HTML reports after each run.

## Test Coverage

The suites cover the main customer journeys and UI components on Demoblaze:

- Home page navigation and carousel controls
- Header navigation
- Contact form validation
- About Us video controls
- Sign-up and login behavior
- Product category browsing and cart operations
- Checkout, order validation, and purchase confirmation
- Session behavior, including login, logout, and cart persistence

Separate suites are included for Chrome, Firefox, and Microsoft Edge.

## Technology

- Python
- Selenium WebDriver
- `unittest`
- HTMLTestRunner
- webdriver-manager

## Project Structure

```text
.
|-- test_demoblaze_chrome.py
|-- test_demoblaze_firefox.py
|-- test_demoblaze_edge.py
|-- packages/
|   |-- pages/
|   |   |-- blaze_pages.py
|   |   `-- blaze_pages1.py
|   |-- constructors/
|   |   |-- blaze_locators.py
|   |   `-- blaze_locators1.py
|   `-- utilities/
|       `-- blaze_driver.py
`-- reports/
```

- `test_demoblaze_*.py` contains the browser-specific `unittest` suites.
- `packages/pages/` contains reusable page objects.
- `packages/constructors/` contains grouped Selenium locators.
- `packages/utilities/` provides browser driver setup and shared imports.
- `reports/` stores generated HTML test reports.

## Prerequisites

- Python 3.10 or later
- Google Chrome, Mozilla Firefox, or Microsoft Edge
- A compatible browser driver available through PATH or managed by webdriver-manager
- Internet access for the Demoblaze website

## Installation

From the project root, create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

Install the required Python packages:

```bash
python -m pip install selenium webdriver-manager html-testRunner
```

On Windows, activate the virtual environment with:

```powershell
.venv\Scripts\activate
```

## Running the Tests

Run the complete suite in the browser of your choice:

```bash
python test_demoblaze_chrome.py
python test_demoblaze_firefox.py
python test_demoblaze_edge.py
```

Each script starts its browser, executes all test classes in that suite, closes the browser in each test teardown, and writes an HTML report to the `reports/` directory.

To run a specific test class or test method, use Python's unittest discovery syntax:

```bash
python -m unittest test_demoblaze_chrome.TestBlazeLogIn
python -m unittest test_demoblaze_chrome.TestBlazeCart.test_add_product_to_cart_3_1
```

Replace `chrome` with `firefox` or `edge` to use another browser suite.

## Reports

HTML reports are generated under `reports/` and include test status, execution details, and environment information provided by HTMLTestRunner.

Open a report in a browser:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/reports/`.
