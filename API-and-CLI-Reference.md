# API and CLI Reference

## Overview

This page documents the repository's command-line and automation entry points.

## Common Development Commands

### Clone

```bash
git clone https://github.com/kongali1720/awesome-appsec-web3-security.git
```

### Install Dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Run Tests

```bash
python -m pytest -q
```

### Inspect Repository

```bash
git status
git branch --show-current
```

## Scripts

Automation scripts are maintained in the `scripts/` directory.

Consult each script's help output or source code for supported arguments.

## Configuration

| File | Purpose |
|---|---|
| requirements.txt | Python dependencies |
| sbom-policy.json | SBOM policy configuration |
| sbom-quality-policy.json | SBOM quality configuration |

This page does not claim a stable public API unless one is explicitly implemented and documented in the repository.
