# Getting Started

## Prerequisites

- Git
- Python 3.12 or compatible version
- GitHub access
- Ubuntu or another supported development environment

## Clone Repository

```bash
git clone https://github.com/kongali1720/awesome-appsec-web3-security.git
cd awesome-appsec-web3-security
```

## Python Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Run Tests

```bash
python -m pytest -q
```

## Repository Structure

| Directory | Purpose |
|---|---|
| .github/ | GitHub Actions workflows |
| artifacts/ | Generated artifacts |
| docs/ | Technical documentation |
| reports/ | Security and quality reports |
| scripts/ | Automation scripts |
| tests/ | Automated tests |

## Next Steps

- [[Architecture]]
- [[Security-Pipeline]]
- [[Testing-and-Validation]]
