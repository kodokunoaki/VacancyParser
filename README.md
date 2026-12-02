# HH Vacancy Parser

![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)
![Deps: pip](https://img.shields.io/badge/deps-pip-3775A9)
![Format: ruff](https://img.shields.io/badge/format-ruff-46A758)
[![Lint](https://github.com/kodokunoaki/VacancyParser/actions/workflows/lint.yml/badge.svg)](https://github.com/kodokunoaki/VacancyParser/actions/workflows/lint.yml)
[![Tests](https://github.com/kodokunoaki/VacancyParser/actions/workflows/tests.yml/badge.svg)](https://github.com/kodokunoaki/VacancyParser/actions/workflows/tests.yml)

This Python application uses Selenium to find job listings on [hh.ru](https://hh.ru)
that match your search criteria. It opens each listing and saves the job
description and key skills to a CSV file.

---

## Project structure

```
HHParser/
├── app/
│   ├── __init__.py
│   ├── main.py               # CLI entry point
│   ├── gui.py                # CustomTkinter GUI
│   ├── gui_config.py         # Builds settings from GUI form values
│   ├── gui_controller.py     # Runs the parser in the background and sends typed events
│   ├── hh_parser.py          # Collects job listings and fetches their details
│   ├── schemas.py            # Pydantic data schemas
│   ├── ui/
│   │   ├── components.py    # Reusable form fields and controls
│   │   └── theme.py         # UI colors, typography, and sizing
│   └── core/
│       ├── __init__.py
│       ├── config.py         # Application settings (pydantic-settings)
│       └── utils.py          # Helper functions
├── tests/
│   ├── __init__.py
│   └── test_hh_parser.py
├── .github/
│   └── workflows/
│       ├── lint.yml
│       └── tests.yml
├── .pylintrc
├── .env.example
├── AGENTS.md                 # Guidelines for AI agents and developers
├── README.md
└── requirements.txt
```

---

## Requirements

- Python 3.10+
- Tkinter. Most Windows Python installations include it. On Linux, you may need
  to install the `python3-tk` system package.
- CustomTkinter for the desktop interface.
- Google Chrome or Chromium.
- Selenium Manager selects ChromeDriver automatically when available. If needed,
  set the driver path with `CHROMEDRIVER_PATH`.

---

## Installation

```bash
git clone https://github.com/kodokunoaki/VacancyParser.git
cd VacancyParser
 
python -m venv venv
# Windows
venv\Scripts\activate
# Linux / macOS
source venv/bin/activate
 
pip install -r requirements.txt
```

Copy the example environment file, then edit `.env` as needed.

```bash
cp .env.example .env
```

---

## Run the GUI

```bash
python -m app.gui
```

## Interface

The CustomTkinter interface uses a dark theme. The left column contains the
search settings. The main panel shows progress and the activity log, with a
message when the log is empty. The status bar stays visible at the bottom.

![VacancyParcer interface](docs/screenshots/UI.png)

Use the application window to configure and monitor a search.

- Enter a search query.
- Set a minimum salary in rubles.
- Limit the number of pages to search.
- Name the output file without the `.csv` extension.
- Choose 20, 50, or 100 listings per page.
- Start a search or stop it gracefully using the same button.
- Monitor the current status, progress, and activity log.
- Clear the log using a dedicated button.

`ParserController` runs Selenium in the background, handles stop requests, and
sends typed events to the GUI.

During a search, the button changes to “Stop search”. When you select it,
the application finishes the current operation and closes the browser. If it
has collected any listings, it saves them to a partial CSV file.

The GUI runs Chrome in headless mode by default to keep the browser window out
of the way. To see the browser, set `GUI_FORCE_HEADLESS=false`, `HEADLESS=false`,
and `HIDE_HEADLESS_BROWSER_WINDOW=false`.

---

## Run the CLI

```bash
python -m app.main
```

---

## Configuration

Set these options in `.env` or through environment variables.

| Variable | Default | Description |
|----------|---------|-------------|
| `SEARCH_QUERY` | `Руководитель отдела маркетинга` | Search query |
| `SALARY` | `150000` | Minimum salary (RUB) |
| `AREA` | `1` | Search region on hh.ru |
| `CURRENCY_CODE` | `RUR` | Salary currency |
| `EXPERIENCE` | `doesNotMatter` | Required experience |
| `ORDER_BY` | `relevance` | Sort order for results |
| `SEARCH_PERIOD` | `0` | Filter listings by publication date |
| `ITEMS_ON_PAGE` | `100` | Number of listings per page |
| `MAX_PAGES` | `5` | Maximum number of pages to search |
| `OUTPUT_FILE` | `vacancies.csv` | Output filename |
| `DELAY_MIN` | `1.5` | Minimum delay between requests (seconds) |
| `DELAY_MAX` | `3.2` | Maximum delay between requests (seconds) |
| `PAGE_TIMEOUT` | `30` | Timeout when waiting for page elements (seconds) |
| `SEARCH_CARDS_WAIT_TIMEOUT` | `5.0` | Time to wait for all listing cards to appear after the search page loads (seconds) |
| `HEADLESS` | `true` | Run the browser in headless mode |
| `GUI_FORCE_HEADLESS` | `true` | Force headless mode when launching the browser from the desktop interface |
| `HIDE_HEADLESS_BROWSER_WINDOW` | `true` | Minimize and move the Chrome window off-screen if headless mode opens a visible window |
| `CHROMEDRIVER_PATH` | Empty | Path to ChromeDriver. Leave empty for Selenium to select the driver automatically. |
| `PAGE_LOAD_STRATEGY` | `eager` | Chrome page load strategy (`normal`, `eager`, or `none`) |
| `DISABLE_IMAGES` | `true` | Disable image loading in Chrome |
| `BASE_SEARCH_URL` | `https://hh.ru/search/vacancy` | hh.ru search URL |

---

## Build the Windows executable

Build the executable from an active virtual environment with all project
dependencies installed.

```bash
python -m venv venv
venv\Scripts\activate
python -m pip install -r requirements.txt
python -m PyInstaller --clean HHParser.spec
```

The build creates `dist/HHParser.exe`.

If the executable fails with `ModuleNotFoundError: No module named 'pydantic'`,
the build ran in the wrong environment or the dependencies were missing. Delete
the `build/` and `dist/` directories, activate `venv`, and run the commands
above to install the dependencies and rebuild.

If you see `ModuleNotFoundError: No module named 'selenium.webdriver.chrome.webdriver'`
after updating Selenium, rebuild the executable using the commands above and
replace the old file in `dist/`. The `HHParser.spec` file explicitly includes
the Selenium modules for Chrome that are loaded dynamically.

---

## Output

The parser writes `vacancies.csv` using a semicolon (`;`) as the delimiter and
UTF-8 with a byte order mark (BOM) so you can open it directly in Excel.

```
Вакансия;Компания;Ссылка;Описание вакансии;Ключевые навыки
Руководитель отдела маркетинга;ООО Ромашка;https://hh.ru/vacancy/123456;...;SEO, Аналитика
...
```

---

## Tests

```bash
pytest tests/
```

---

## Linting and formatting

```bash
ruff format app/ tests/
ruff check app/ tests/
pylint app tests
```

---

## requirements.txt

```
selenium>=4.20.0
pydantic>=2.0.0
pydantic-settings>=2.0.0
customtkinter>=5.2.0
pytest>=7.0.0
ruff>=0.5.0
pylint>=3.0.0
pyinstaller>=6.0.0
```
