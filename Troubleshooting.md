# Troubleshooting

## Git Authentication

If GitHub rejects a push, verify authentication and repository permissions.

```bash
git remote -v
git status
git branch -vv
```

## Non-Fast-Forward Push

Fetch the latest changes before integrating remote work.

```bash
git fetch origin
```

Do not use force push as a routine solution.

## Python Dependency Issues

Activate the virtual environment and reinstall dependencies.

```bash
source .venv/bin/activate
pip install -r requirements.txt
```

## Failed Tests

Run tests with detailed output.

```bash
python -m pytest -v
```

## Workflow Failures

Inspect:

- Failed job name.
- Error output.
- Workflow trigger.
- Artifact availability.
- Required secrets and permissions.

## Related

- [[Getting-Started]]
- [[Testing-and-Validation]]
- [[GitHub-Actions-Workflows]]
