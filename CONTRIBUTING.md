# Contributing to it2mcp-secfilter

Contributions are welcome. This document covers conventions and process for contributing to this project.

## Scope

This is a fork of [urjitbhatia/it2mcp](https://github.com/urjitbhatia/it2mcp) that adds a pluggable secret redaction engine. Contributions should stay within that scope:

- New built-in redaction plugins (new secret formats or vendors)
- Improvements to existing plugin patterns (better precision, fewer false positives/negatives)
- Redaction engine enhancements
- Documentation improvements
- Bug fixes

For changes to `it2mcp` itself (session tagging, permission tiers, tools), contribute upstream at [urjitbhatia/it2mcp](https://github.com/urjitbhatia/it2mcp).

## Getting started

```bash
git clone https://github.com/laplaque/it2mcp-secfilter.git
cd it2mcp-secfilter
uv venv
uv pip install -e ".[test]"
pytest tests/ -v
```

## Writing a built-in plugin

Built-in plugins live in `src/it2mcp/redact/builtin/`. Each plugin is a single file with a class that subclasses `RedactPlugin`.

```python
"""Redaction plugin for Acme Corp tokens."""

from __future__ import annotations

import re

from ..base import RedactPlugin


class AcmePlugin(RedactPlugin):
    @property
    def name(self) -> str:
        return "acme"

    @property
    def description(self) -> str:
        return "Acme Corp API tokens (acme_live_*, acme_test_*)"

    def patterns(self) -> list[re.Pattern[str]]:
        return [
            re.compile(r"acme_(?:live|test)_[A-Za-z0-9]{32,}"),
        ]
```

After creating the plugin file, register it in `src/it2mcp/redact/__init__.py` inside `_load_builtins()`.

### Plugin guidelines

- One plugin per vendor or secret category. Don't mix GitHub and GitLab in one plugin.
- Use compiled regex patterns (`re.compile`). The base class applies them with `re.sub`.
- Set minimum lengths generously. Short patterns cause false positives. Check real token formats.
- Override `redact()` only if you need context-aware logic (like `EnvVarsPlugin` does). The default implementation in `RedactPlugin` handles simple pattern replacement.
- The `name` property is used in config to disable plugins. Keep it short, lowercase, no spaces.

## Writing tests

Tests live in `tests/`. Each plugin gets its own test file. Use pytest.

### What to test

For each plugin:
- Every token prefix or format the plugin claims to detect
- Minimum-length boundary: a token that's one character too short should NOT match
- Embedded in surrounding text (e.g. `export TOKEN=<secret> && echo done`)
- Multiple tokens in the same text
- Normal text that should pass through unchanged
- Custom replacement string

For the engine:
- Enabled/disabled behavior
- Plugin loading and disabling
- Pipeline order (output of one plugin feeds into the next)
- Error resilience (a failing plugin doesn't break the pipeline)
- `from_config()` with various config dicts

### Running tests

```bash
# All tests
pytest tests/ -v

# With coverage
pytest tests/ --cov=it2mcp.redact --cov-report=term-missing

# Single file
pytest tests/test_github.py -v
```

Coverage should stay above 85%. Currently at 95%.

## Code style

- All code is typed. Use `from __future__ import annotations` for forward references.
- Use `pathlib.Path` for file operations, never raw string paths.
- No Pydantic in the redaction engine (it's pure stdlib + regex).
- Keep plugins self-contained. A plugin should not import from other plugins.

## Commit messages

Use clear, descriptive commit messages. First line under 72 characters. Explain *why* in the body if the change is non-obvious.

```
Add redaction plugin for Datadog API keys

Datadog uses keys prefixed with 'dd-api-' (40+ chars) and
application keys prefixed with 'dd-app-' (40+ chars).
```

## Pull requests

1. One logical change per PR
2. All tests pass (`pytest tests/ -v`)
3. Coverage stays above 85%
4. If adding a new plugin, include tests and update `README.md`'s built-in plugins table
5. If modifying patterns, explain what changed and why (tighter/looser, new format, etc.)

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
