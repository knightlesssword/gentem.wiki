# Gentem Wiki

Welcome to the Gentem documentation! 
This wiki provides comprehensive information about using Gentem, a Python CLI boilerplate generator for quickly scaffolding Python projects.

---

## Table of Contents

1. [Home](#home)
2. [Installation](#installation)
3. [Quick Start](#quick-start)
4. [Commands Reference](#commands-reference)
5. [Project Templates](#project-templates)
6. [FastAPI Projects](#fastapi-projects)
7. [Interactive Wizard](#interactive-wizard)
8. [Configuration](#configuration)
9. [Examples](#examples)
10. [Development Guide](#development-guide)
11. [FAQ](#faq)
12. [Troubleshooting](#troubleshooting)

---

## Home

Gentem is a powerful Python CLI tool that generates production-ready project boilerplates. It helps developers quickly scaffold Python projects with best practices baked in, including library packages, CLI tools, scripts, and FastAPI applications.

### Key Features

- **Multiple Project Types**: Library, CLI tool, script, and FastAPI templates
- **Interactive Wizard**: Guided project creation with presets
- **Best Practices**: Opinionated structure following Python packaging standards
- **FastAPI Support**: Pre-configured FastAPI templates with database options
- **Dry Run Mode**: Preview generated files before creation
- **Flexible Licensing**: Support for MIT, Apache, GPL, and BSD licenses
- **Modern Tooling**: Uses `pyproject.toml` for configuration

### Requirements

- Python 3.7 or higher
- pip (Python package installer)

---

## Installation

### Install from PyPI (Recommended)

```bash
pip install gentem
```

### Install from Source

```bash
# Clone the repository
git clone https://github.com/knightlesssword/gentem.git

# Navigate to the directory
cd gentem

# Install in editable mode
pip install -e .
```

### Verify Installation

```bash
gentem --version
```

### Upgrade to Latest Version

```bash
pip install --upgrade gentem
```

---

## Quick Start

### Create Your First Project

```bash
# Create a library project
gentem new mylib --type library

# Navigate to the project
cd mylib

# Install in development mode
pip install -e .
```

### Run Tests

```bash
pytest
```

### Create a FastAPI Project

```bash
# Create a basic FastAPI application
gentem fastapi myapi

# Navigate to the project
cd myapi

# Install dependencies
pip install -r requirements.txt

# Run the application
uvicorn app.main:app --reload
```

---

## Commands Reference

### `gentem new`

Create a new Python project with a specified template.

**Syntax:**
```bash
gentem new <project_name> --type <template_type> [OPTIONS]
```

**Arguments:**
- `project_name`: Name of your project (required)

**Options:**
- `--type`: Template type (required)
  - `library`: Python library package
  - `cli`: Command-line tool
  - `script`: Simple Python script
- `--author`: Author name (default: uses git config)
- `--description`: Project description
- `--license`: License type (`mit`, `apache`, `gpl`, `bsd`)
- `--dry-run`: Preview files without creating them

**Examples:**
```bash
# Basic library
gentem new mylib --type library

# CLI tool with metadata
gentem new mycli --type cli --author "John Doe" --description "My CLI tool"

# With license
gentem new mylib --type library --license mit

# Preview without creating
gentem new mylib --type library --dry-run
```

---

### `gentem fastapi`

Create a FastAPI project with optional database support.

**Syntax:**
```bash
gentem fastapi <project_name> [OPTIONS]
```

**Arguments:**
- `project_name`: Name of your FastAPI project (required)

**Options:**
- `--async`: Enable async mode with lifespan management
- `--db`: Database type
  - `asyncpg`: PostgreSQL with asyncpg
  - `sqlite`: SQLite with aiosqlite
- `--author`: Author name
- `--description`: Project description
- `--dry-run`: Preview files without creating them

**Examples:**
```bash
# Basic FastAPI project
gentem fastapi myapi

# With async and PostgreSQL
gentem fastapi myapi --async --db asyncpg

# With SQLite
gentem fastapi myapi --db sqlite

# Full options
gentem fastapi myapi --async --db sqlite --author "Jane Doe" --description "My API"
```

---

### `gentem init`

Interactive project creation wizard with presets.

**Syntax:**
```bash
gentem init [OPTIONS]
```

**Options:**
- `--preset`: Use a preset configuration
  - `minimal`: Minimal Python project
  - `cli-tool`: Command-line tool
  - `fastapi`: FastAPI application
- `--skip-prompts`: Skip interactive prompts and use defaults
- `--dry-run`: Preview without creating files

**Examples:**
```bash
# Start interactive wizard
gentem init

# Use preset
gentem init --preset fastapi

# Quick setup with defaults
gentem init --preset cli-tool --skip-prompts

# Preview preset
gentem init --preset minimal --dry-run
```

---

## Project Templates

### Library Template

A Python library package template for creating reusable Python libraries.

**Structure:**
```
mylib/
├── app/
│   └── __init__.py
├── tests/
│   ├── __init__.py
│   └── test_mylib.py
├── pyproject.toml
├── README.md
├── LICENSE
└── .gitignore
```

**Features:**
- Package structure with `app/` directory
- Test suite with pytest
- Modern `pyproject.toml` configuration
- README with installation instructions
- License file
- Git ignore file

**Use Cases:**
- Creating reusable Python packages
- Building libraries for PyPI
- Developing internal company libraries

---

### CLI Tool Template

A command-line interface application template.

**Structure:**
```
mycli/
├── app/
│   ├── __init__.py
│   ├── cli.py       # CLI argument parsing
│   └── main.py      # Main application logic
├── pyproject.toml
├── README.md
├── LICENSE
└── .gitignore
```

**Features:**
- CLI entry point configuration
- Argument parsing setup
- Console script installation
- Modular structure

**Use Cases:**
- Building command-line tools
- Creating developer utilities
- System administration scripts

---

### Script Template

A simple Python script template for standalone scripts.

**Structure:**
```
myscript/
├── app/
│   ├── __init__.py
│   └── main.py
├── pyproject.toml
├── README.md
└── .gitignore
```

**Features:**
- Simple, flat structure
- Quick execution setup
- Minimal boilerplate

**Use Cases:**
- One-off automation scripts
- Quick prototypes
- Simple utilities

---

## FastAPI Projects

### Basic FastAPI Template

A production-ready FastAPI application template.

**Structure:**
```
myapi/
├── app/
│   ├── __init__.py
│   ├── main.py              # FastAPI app initialization
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py        # Settings and configuration
│   │   └── exceptions.py    # Custom exceptions
│   ├── deps/
│   │   └── __init__.py      # Dependency injection
│   ├── utils/
│   │   └── __init__.py      # Utility functions
│   ├── v1/
│   │   ├── __init__.py
│   │   └── apis/
│   │       ├── __init__.py
│   │       └── routes.py    # API endpoints
│   ├── services/
│   │   └── __init__.py      # Business logic layer
│   ├── schemas/
│   │   └── __init__.py      # Pydantic models
│   └── models/
│       └── __init__.py      # Database models
├── .env                      # Environment variables
├── requirements.txt
├── .gitignore
└── README.md
```

---

### FastAPI with Database

When using `--db asyncpg` or `--db sqlite`, additional database components are included:

**Additional Files:**
- `app/core/database.py`: Database session management
- `app/models/`: SQLAlchemy models
- Database URL configuration in `.env`

**PostgreSQL (asyncpg):**
```bash
gentem fastapi myapi --db asyncpg
```

Database URL format:
```
DATABASE_URL=postgresql+asyncpg://user:password@localhost/dbname
```

**SQLite (aiosqlite):**
```bash
gentem fastapi myapi --db sqlite
```

Database URL format:
```
DATABASE_URL=sqlite+aiosqlite:///./database.db
```

---

### FastAPI Async Mode

Using `--async` enables lifespan management for startup/shutdown events:

```bash
gentem fastapi myapi --async
```

**Features:**
- Lifespan context manager
- Proper startup/shutdown handling
- Resource management
- Connection pooling support

---

## Interactive Wizard

The `gentem init` command provides an interactive wizard for project creation.

### Wizard Flow

1. **Project Name**: Enter your project name
2. **Project Type**: Select template type
3. **Author Name**: Enter author name (auto-detected from git)
4. **Description**: Enter project description
5. **License**: Choose license type
6. **Additional Options**: Template-specific options

### Available Presets

#### Minimal Preset
```bash
gentem init --preset minimal
```
- Basic Python project structure
- Minimal dependencies
- Quick start template

#### CLI Tool Preset
```bash
gentem init --preset cli-tool
```
- Command-line application
- Argument parsing setup
- Console script entry point

#### FastAPI Preset
```bash
gentem init --preset fastapi
```
- FastAPI application
- Optional database configuration
- API versioning structure

---

## Configuration

### pyproject.toml

Gentem generates projects using `pyproject.toml` for configuration:

```toml
[build-system]
requires = ["setuptools>=45", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "myproject"
version = "0.1.0"
description = "My project description"
authors = [
    {name = "Author Name", email = "author@example.com"}
]
license = {text = "MIT"}
requires-python = ">=3.7"
dependencies = []

[project.optional-dependencies]
dev = [
    "pytest>=7.0",
    "black>=22.0",
    "ruff>=0.0.260",
]
```

### Environment Variables (.env)

For FastAPI projects:

```env
# Application
APP_NAME=MyAPI
DEBUG=True

# Database (if using --db)
DATABASE_URL=sqlite+aiosqlite:///./database.db

# API Settings
API_V1_PREFIX=/api/v1
```

---

## Examples

### Example 1: Python Library

Create a library for data processing:

```bash
# Create project
gentem new dataprocessor --type library --author "Your Name" --license mit

# Navigate to project
cd dataprocessor

# Add your code to app/
# Write tests in tests/

# Run tests
pytest

# Install locally
pip install -e .
```

---

### Example 2: CLI Tool

Create a command-line tool:

```bash
# Create project
gentem new mytool --type cli --description "My awesome CLI tool"

# Navigate to project
cd mytool

# Edit app/cli.py for argument parsing
# Edit app/main.py for main logic

# Install
pip install -e .

# Run your CLI
mytool --help
```

---

### Example 3: FastAPI with PostgreSQL

Create a REST API with database:

```bash
# Create project
gentem fastapi userapi --async --db asyncpg

# Navigate to project
cd userapi

# Update .env with your database URL
echo "DATABASE_URL=postgresql+asyncpg://user:password@localhost/userdb" > .env

# Install dependencies
pip install -r requirements.txt

# Run the API
uvicorn app.main:app --reload

# Access at http://localhost:8000
# API docs at http://localhost:8000/docs
```

---

### Example 4: Quick Script

Create a simple automation script:

```bash
# Create project
gentem new backup_script --type script

# Navigate to project
cd backup_script

# Edit app/main.py with your logic

# Run directly
python -m app.main
```

---

## Development Guide

### Setting Up Development Environment

```bash
# Clone the repository
git clone https://github.com/knightlesssword/gentem.git
cd gentem

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install with development dependencies
pip install -e ".[dev]"
```

### Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=gentem

# Run specific test file
pytest tests/test_generator.py
```

### Code Quality

```bash
# Format code
black .

# Lint code
ruff check --fix .

# Type checking
mypy .
```

### Project Structure

```
gentem/
├── .github/
│   └── workflows/       # CI/CD workflows
├── docs/                # Documentation
├── src/gentem/          # Source code
│   ├── __init__.py
│   ├── cli.py           # CLI commands
│   ├── generator.py     # Template generation
│   └── templates/       # Project templates
├── tests/               # Test suite
├── pyproject.toml       # Project configuration
├── README.md
└── LICENSE
```

---

## FAQ

### Q: What Python versions are supported?
A: Gentem supports Python 3.7 and higher.

### Q: Can I customize the generated templates?
A: Yes! After generating a project, you can modify any files to suit your needs. The generated structure is just a starting point.

### Q: How do I add more dependencies?
A: Edit `pyproject.toml` and add dependencies under `[project.dependencies]`. For FastAPI projects, edit `requirements.txt`.

### Q: Can I use Gentem in CI/CD pipelines?
A: Yes! Use the `--skip-prompts` flag with `gentem init` to run non-interactively.

### Q: Does Gentem support other databases besides PostgreSQL and SQLite?
A: Currently, only PostgreSQL (asyncpg) and SQLite (aiosqlite) are supported. You can manually add other databases after project creation.

### Q: How do I publish my project to PyPI?
A: After creating your project:
1. Build: `python -m build`
2. Upload: `twine upload dist/*`
3. See [Python Packaging Guide](https://packaging.python.org/) for details

### Q: Can I create multiple projects with different configurations?
A: Yes! Run `gentem new` or `gentem fastapi` multiple times with different options.

### Q: What's the difference between `gentem new` and `gentem init`?
A: `gentem new` requires command-line arguments, while `gentem init` is interactive with wizard-style prompts.

---

## Troubleshooting

### Issue: Command not found after installation

**Solution:**
```bash
# Ensure pip bin directory is in PATH
python -m pip install --user gentem

# Or install in virtual environment
python -m venv venv
source venv/bin/activate
pip install gentem
```

---

### Issue: Import errors in generated project

**Solution:**
```bash
# Install the project in editable mode
cd your-project
pip install -e .

# Or install dependencies explicitly
pip install -r requirements.txt  # For FastAPI projects
```

---

### Issue: Tests failing in generated project

**Solution:**
```bash
# Ensure pytest is installed
pip install pytest

# Run tests from project root
pytest

# Check test file imports
# Ensure __init__.py files exist in test directories
```

---

### Issue: FastAPI database connection errors

**Solution:**
1. Check `.env` file has correct `DATABASE_URL`
2. Ensure database server is running
3. Verify credentials and database name
4. Check if required database driver is installed:
   ```bash
   # For PostgreSQL
   pip install asyncpg
   
   # For SQLite
   pip install aiosqlite
   ```

---

### Issue: License file not generated

**Solution:**
```bash
# Ensure you specified a valid license
gentem new myproject --type library --license mit

# Valid licenses: mit, apache, gpl, bsd
```

---

### Issue: Dry run not showing output

**Solution:**
```bash
# Check command syntax
gentem new myproject --type library --dry-run

# Ensure --dry-run is the last flag
```

---

### Getting Help

If you encounter issues not covered here:

1. Check the [GitHub Issues](https://github.com/knightlesssword/gentem/issues)
2. Search for similar problems
3. Create a new issue with:
   - Gentem version (`gentem --version`)
   - Python version (`python --version`)
   - Command you ran
   - Error message or unexpected behavior
   - Operating system

---

## Contributing

We welcome contributions! Here's how to contribute:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new features
5. Run tests and linters
6. Submit a pull request

See [CONTRIBUTING.md](https://github.com/knightlesssword/gentem/blob/master/CONTRIBUTING.md) for detailed guidelines.

---

## License

Gentem is licensed under the MIT License. See [LICENSE](https://github.com/knightlesssword/gentem/blob/master/LICENSE) for details.

---

## Links

- **GitHub Repository**: https://github.com/knightlesssword/gentem
- **PyPI Package**: https://pypi.org/project/gentem/
- **Issue Tracker**: https://github.com/knightlesssword/gentem/issues
- **Changelog**: https://github.com/knightlesssword/gentem/blob/master/CHANGELOG.md

---

*Last updated: January 2026*