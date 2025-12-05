## Python Development Guidelines

### Core Practices

- **Documentation**: Include docstrings in module/class/function headers describing:
- **Naming conventions**: Follow Python conventions (snake_case for functions/variables, PascalCase for classes)
- **API information**: Use context7 MCP server (if available) to get API and library information
- **Linting**: Run `ruff` after development and fix all issues
- **Error handling**: Implement proper exception handling and exit codes
- **Logging**: Use the `logging` module for meaningful output and error messages
- **Security**: Never hardcode credentials; use environment variables or secure credential stores

### Package Management & Virtual Environment

**Tool**: `uv`
**Run scripts**: `uv run script.py`

There is one Python virtual environment (venv) defined for the whole repository managed by `uv`.

To set up the environment and install dependencies:

```bash
uv sync
```

To activate the virtual environment:

```bash
source .venv/bin/activate
```

To add a new dependency:

```bash
uv add <package-name>
```

To install dependencies manually:

```bash
uv pip install <package-name>
```

### Preferred Libraries

- **AWS services**: `boto3`
- **CLI arguments**: `argparse`
- **Terraform/HCL**: `python-hcl2`
- **HTTP requests**: `requests`
- **JSON/YAML**: `json` (stdlib), `pyyaml`
- **Testing framework**: `pytest` for unit/integration tests

### Style Guide & Resources

- [PEP 8 - Style Guide for Python Code](https://pep8.org/)
- [PEP 257 - Docstring Conventions](https://peps.python.org/pep-0257/)
