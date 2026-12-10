
# Project Logbook

# Python Project Structure

```text
project/
│
├── .venv/                      # Python virtual environment
│
├── scripts/                    # Practical exercises
│   ├── ejercicio_pydantic.py   # Session 1: Pydantic
│   └── ejercicio_async.py      # Session 3: Async/Await
│
├── src/                        # Source code
│   └── client/                 # Client module
│       ├── __init__.py
│       ├── config.py           # Session 2: Configuration
│       └── modelos.py          # Pydantic models
│
├── tests/                      # Automated tests
│   └── test_config.py          # Session 2: Configuration tests
│
├── bitacora.md                 # Learning progress log
├── pytest.ini                  # Pytest configuration
├── requirements.txt            # Project dependencies
├── .env                        # Private environment variables
├── .env.example                # Environment variables template
├── .gitignore                  # Files excluded from Git
└── README.md                   # General documentation
```

## Directory Description

| Directory | Purpose |
|---|---|
| `.venv/` | Isolated Python virtual environment |
| `scripts/` | Independent practical exercises |
| `src/client/` | Reusable source code |
| `tests/` | Unit and automated tests |

## Technologies Used

- Python
- Pydantic
- python-dotenv
- Pytest
- Asyncio

## Main Commands

### 1. Create a Virtual Environment

```bash
python -m venv .venv
```

### 2. Activate the Virtual Environment (Windows)

```powershell
.\.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run Tests

```bash
pytest -v
```

### 5. Save Dependencies

Save all installed project dependencies and their versions to `requirements.txt`:

```bash
pip freeze > requirements.txt
```

### 6. Update Dependencies

```bash
pip install -r requirements.txt --upgrade
```

### 7. Check Installed Dependencies

```bash
pip list
```

### 8. Deactivate the Virtual Environment

```bash
deactivate
```

## Development Notes

- Always activate the virtual environment before working on the project.
- Keep sensitive information in `.env`.
- Use `.env.example` as a template without including private credentials.
- Update `requirements.txt` whenever project dependencies change.
- Write automated tests using Pytest.
- Keep reusable application code inside `src/`.
- Keep practical exercises inside `scripts/`.
