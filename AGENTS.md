# AGENTS.md

These rules apply to AI agents (Codex, Claude, Cursor, and others) and project
developers. Follow them whenever you change code.

---

## Code style

- Use **[Ruff](https://docs.astral.sh/ruff/)** to format and lint every `.py` file.
- Run `ruff format app/ tests/` and `ruff check app/ tests/` before committing.
- Limit lines to 88 characters, Ruff's default line length.
- Add type annotations to all function parameters and return values.

---

## Project structure

The project is modular. All executable code belongs in `app/`.

```
app/
├── __init__.py
├── main.py          # Точка входа — здесь только оркестрация, логика вынесена в модули
├── schemas.py       # Pydantic-схемы всех сущностей
└── core/
    ├── __init__.py
    ├── config.py    # Настройки через pydantic-settings
    └── utils.py     # Вспомогательные функции (хелперы без побочных эффектов)
```

**Project structure rules**

- Keep business logic out of `main.py`.
- Get approval before creating `.py` files outside `app/` and `tests/`.
- Put shared helpers in `app/core/utils.py` to avoid duplication.

---

## Configuration (`app/core/config.py`)

- Define all settings in the `Settings` model using `pydantic-settings`.
- Read values from `.env` or environment variables.
- Create a single settings instance at the end of the file with `settings = Settings()`.

```python
# Правильный импорт настроек
from app.core.config import settings
```

Keep calls to `os.environ.get(...)` and hardcoded values inside `config.py`.

---

## Data schemas (`app/schemas.py`)

- Define entities passed between modules, such as vacancies and search results,
  as **Pydantic** models in `app/schemas.py`.
- Use a schema in place of a `dict` whenever possible.

---

## Imports

Use absolute imports from the root of the `app` package.

```python
# ✅ Правильно
from app.core.config import settings
from app.core.utils import safe_text
from app.schemas import Vacancy
 
# ❌ Неправильно
from core.config import settings
from .utils import safe_text
import parser
```

---

## Entry point

Run the application with the following command.

```bash
python -m app.main
```

`app/main.py` must include this block.

```python
if __name__ == "__main__":
    main()
```

---

## Tests

- Keep tests in `tests/` and name test files `test_*.py`.
- Write a test for **every new feature**.
- Run the suite with `pytest tests/`.
- Mock Selenium in unit tests with `unittest.mock` or `pytest-mock`. Tests must run offline.

```python
# Пример структуры теста
def test_safe_text_returns_default_when_element_missing():
    ...
```

---

## README

- Update `README.md` in the same commit as **any** change to application
  behavior, configuration, or project structure.
- Keep the README’s “Configuration” section in sync with the fields in `Settings`.

---

## Before finishing a task

- [ ] Format the code with `ruff format app/ tests/`.
- [ ] Run `ruff check app/ tests/` and resolve any lint errors.
- [ ] Check that all functions have type annotations.
- [ ] Cover new features with tests and run `pytest tests/`.
- [ ] Update `README.md` when needed.
- [ ] Use absolute imports of the form `from app.* import ...`.
- [ ] Read configuration values from `settings` instead of hardcoding them.
