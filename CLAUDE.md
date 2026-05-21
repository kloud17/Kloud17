# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a personal portfolio repository for an Azure Data Engineer focused on **data engineering pipelines** and **ML projects**. Currently it contains only the profile README. New projects are added as self-contained sub-directories.

Contact: datakloud17@outlook.com

## Repository Structure Convention

As projects are added, each lives in its own top-level directory and is expected to be self-contained with its own dependencies, configuration, and documentation. There is no monorepo build system at the root level.

## Expected Technology Stack

Based on the owner's background, projects in this repository are likely to involve:

- **Azure services** — Azure Data Factory, Azure Databricks, Azure Synapse Analytics, Azure Data Lake Storage (ADLS Gen2), Azure Functions, Event Hubs
- **Python** — primary language for pipelines, transformations, and ML code
- **PySpark / Spark** — large-scale data transformations on Databricks
- **SQL** — T-SQL (Azure SQL / Synapse), or Spark SQL
- **Infrastructure as Code** — Bicep or Terraform for Azure resource provisioning
- **Orchestration** — Apache Airflow or Azure Data Factory pipelines
- **ML frameworks** — scikit-learn, MLflow, or Azure ML SDK

## Working with New Projects

When a new project directory is added, look for:

- A `requirements.txt` or `pyproject.toml` for Python dependencies
- A `Makefile` or `justfile` for common task shortcuts
- A `README.md` inside the project directory for project-specific commands
- A `.env.example` for required environment variables

Install dependencies before running anything:
```bash
pip install -r requirements.txt
# or
pip install -e ".[dev]"
```

Run tests (once a test framework is configured):
```bash
pytest                        # all tests
pytest tests/test_foo.py      # single test file
pytest -k "test_function_name" # single test by name
```

Lint / format (if configured):
```bash
ruff check .
ruff format .
# or
flake8 .
black .
```

## Azure-Specific Guidance

- Credentials for Azure services must come from environment variables or a `.env` file (never hardcoded).
- Use `DefaultAzureCredential` from `azure-identity` for authentication in Python code — it works locally (via `az login`) and in CI/CD (via managed identity) without code changes.
- Connection strings and storage account keys belong in Azure Key Vault; reference them via the SDK rather than embedding them in config files.
- When adding Bicep/Terraform, place it under an `infra/` directory within the project.
