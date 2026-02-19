# Pre-commit Hooks Reference

## Required Hooks by Language

### Python

```yaml
# Formatting
- repo: https://github.com/psf/black
  hooks:
    - id: black

# Linting with complexity limits (REQUIRED - NEVER SKIP)
- repo: https://github.com/pycqa/flake8
  hooks:
    - id: flake8
      additional_dependencies:
        - flake8-cognitive-complexity
        - flake8-functions
      args:
        - '--max-cognitive-complexity=15'  # MANDATORY
        - '--max-returns-amount=3'         # MANDATORY

# Type checking
- repo: https://github.com/pre-commit/mirrors-mypy
  hooks:
    - id: mypy
```

### C/C++

```yaml
# Formatting
- repo: https://github.com/pocc/pre-commit-hooks
  hooks:
    - id: uncrustify
      args: [--replace, --no-backup, -c, conf/defaults.cfg, -l, C]

# Complexity limits (REQUIRED - NEVER SKIP)
- repo: https://github.com/brandon-arrendondo/knots
  hooks:
    - id: knots
      args: [--cognitive-threshold=15]  # MANDATORY
```

### Universal

```yaml
- repo: https://github.com/pre-commit/pre-commit-hooks
  hooks:
    - id: trailing-whitespace
    - id: end-of-file-fixer
    - id: check-yaml
    - id: check-added-large-files
    - id: debug-statements
    - id: check-merge-conflict
```

## Key Requirements

- **Cognitive complexity <= 15**: Functions must be understandable at a glance
- **Max returns <= 3**: Forces single exit points, clearer flow
- These limits catch god-functions before they exist
- If a function exceeds limits, refactor it - don't disable the check
- When modifying functions that already exceed limits, refactor them as part of the change
