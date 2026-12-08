# AGENTS.md

Use ASCII hyphen-minus (U+002D, `-`) for minus signs in project files. Replace Unicode minus signs (U+2212) with ASCII hyphen-minus when editing.

Assume the current design and data format in code changes and explanations. Omit legacy compatibility, fallbacks, and migration paths unless the user explicitly requests them.

This file provides guidance to AI agents when working with code in this repository.

## Project Overview

ESP32 Configurator is a Python CLI tool that generates C header files from YAML configuration files for ESP32 microcontroller devices. It validates YAML input with Pydantic models, then renders output using Jinja2 templates.

## Commands

```bash
# Install dependencies
make deps

# Run the CLI
make run ARGS="--model <model_name> --source <yaml_path> --destination <output_path>"

# Check types with Pyrefly
make lint

# Audit dependencies
make check

# Run tests
make test

# Build packages
make build
```

Poetry is configured in `poetry.toml` to create an in-project `.venv` and use `/tmp/poetry_cache`.

Use the Makefile commands above for local validation and GitHub Actions.
`make` defaults to `make build`. Pyrefly checks Python types, including unannotated
function bodies; there is no configured linter.

## Architecture

The codebase is small and follows a straightforward pipeline: **YAML input → Pydantic validation → Jinja2 rendering → C header output**.

- `src/__main__.py` — Entry point and all core logic: CLI argument parsing, YAML reading (`read_template`), Pydantic conversion (`parse_yaml`), Jinja2 environment setup (`get_jinja_env`), and file writing (`write_template`)
- `src/models/secrets.py` — shared credential, identity, and connection schema
- `templates/secrets.h` — single Jinja2 secrets template for all device models
- `tests/test_configurator.py` — credential rendering, validation, and CLI regression coverage
- `secrets-template.yaml` — shared credential and connection YAML template for every model
- `pyproject.toml` — Poetry package metadata and the `esp32-configurator` console script entry point

## Tech Stack

- Python 3.12+ with Poetry
- Pydantic for data validation, Jinja2 for templating, PyYAML for parsing
- GitHub Actions CI (`.github/workflows/build.yml`)

## Code Conventions

- Modern Python type hints (union syntax `X | None`)
- `pathlib.Path` for file paths; template loader anchored to `Path(__file__)`, not `Path.cwd()`
- Strict Jinja2 `StrictUndefined` to catch missing variables
- 2-space indentation (per `.editorconfig`)
- `pydantic.SecretStr` for sensitive fields (`wifi_password`, `api_token`, `mqtt_password`); call `.get_secret_value()` in templates
- `Secrets.model_validate()` (not `TypeAdapter`) for idiomatic Pydantic v2 BaseModel validation
- Required fields declared before optional fields in Pydantic models
- Keep model fields and `templates/secrets.h` in sync.

`--model` is device identity. All models use the same secrets template; there is no `--firmware` selection. Hardware settings belong in fixed firmware `config.h` files and must not be processed. The simulator requires no generated secrets. Legacy hardware YAML fields are ignored by Pydantic.

## Supported device target

Generated secrets are used by the nine networked ESP32-S3 Arduino firmwares. ESP32-S3 is the only supported board family; the tool does not select boards or configure GPIOs. Changing a profile API token also requires regenerating deployed firmware credentials and reflashing; backend rotation does not update device secrets automatically.

## Shared device identity contract

Keep identity rules aligned with admission, register, api-devices, and
esp32-configurator, including their tests. MAC addresses must be six
colon-separated hexadecimal octets and must be uppercased before processing,
lookup, or persistence. Model must be 2–50 printable ASCII characters;
manufacturer must be 3–50 printable ASCII characters (spaces and punctuation
are allowed; control characters and non-ASCII text are rejected).
The configurator validates YAML manufacturer and CLI model before writing headers;
invalid input must return a nonzero exit code and preserve existing output.
