# it2mcp-secfilter

A fork of [urjitbhatia/it2mcp](https://github.com/urjitbhatia/it2mcp) that adds
a pluggable secret redaction engine. Terminal output is scrubbed before it reaches
the MCP client — secrets can be **used** by tools (`curl -H "Bearer $TOKEN"`) but
never **displayed** to the AI assistant.

## Why

MCP servers that expose terminal access let AI assistants run commands on your
behalf. That's powerful, but it means every `session_read` call could leak
tokens, API keys, or credentials that happen to appear in stdout. `sandbox-exec`
blocks file access but can't distinguish `gh pr list` from `gh auth token` — the
output looks the same.

`it2mcp-secfilter` sits at the right layer: between the terminal and the MCP
client. A pipeline of regex-based plugins scrubs known secret formats before the
text ever leaves the server.

## What it adds over upstream

- **`RedactEngine`** — loads built-in + custom plugins, applies them as a
  pipeline on every `session_read` / `_b_session_read` call.
- **Built-in plugins** for GitHub, GitLab, AWS, generic secrets (OpenAI,
  Anthropic, JWTs, Bearer tokens, Slack, Stripe, SendGrid, Twilio, PEM blocks),
  and context-aware `KEY=VALUE` env var redaction.
- **Custom plugin directory** — drop a `.py` file in
  `~/.config/it2mcp/redact-plugins/` and it's auto-discovered at startup.
- **Configurable** via the existing `config.yaml` — enable/disable, change
  replacement text, disable individual plugins by name.

Everything else (session tagging, permission tiers, audit logging) is unchanged
from upstream.

## Architecture

```
Terminal output
  ↓
it2mcp session_read / _b_session_read
  ↓
redact_output()                ← security.py
  ↓
RedactEngine.redact()          ← redact/__init__.py
  ↓ (pipeline)
GitHub → GitLab → AWS → GenericSecrets → EnvVars → [custom plugins]
  ↓
Cleaned text returned to MCP client
```

## Setup

```bash
# Clone
git clone https://github.com/laplaque/it2mcp-secfilter.git
cd it2mcp-secfilter

# Editable dev setup
uv pip install -e .
```

## Configuration

Copy the example config and adjust:

```bash
mkdir -p ~/.config/it2mcp
cp config/example-config.yaml ~/.config/it2mcp/config.yaml
```

The `redact` section controls the engine:

```yaml
redact:
  enabled: true
  replacement: "[REDACTED]"
  disabled_plugins: []
  custom_plugin_dir: ~/.config/it2mcp/redact-plugins/
```

### Built-in plugins

| Plugin | Name | Detects |
|--------|------|---------|
| GitHub | `github` | `ghp_`, `gho_`, `ghu_`, `ghs_`, `ghr_`, `github_pat_` tokens |
| GitLab | `gitlab` | `glpat-`, `gldt-`, `glrt-`, `glcbt-`, `glft-`, `glsoat-` tokens |
| AWS | `aws` | `AKIA` access keys, secret keys, session tokens |
| Generic | `generic_secrets` | OpenAI `sk-`, Anthropic `sk-ant-`, JWTs, Bearer tokens, Slack, Stripe, SendGrid, Twilio, PEM blocks |
| Env vars | `env_vars` | Context-aware `KEY=VALUE` for sensitive env var names |

Disable any plugin by adding its name to `disabled_plugins`:

```yaml
redact:
  disabled_plugins:
    - env_vars
```

## Writing a custom plugin

Create a `.py` file in the custom plugin directory:

```python
# ~/.config/it2mcp/redact-plugins/acme_tokens.py

import re
from it2mcp.redact.base import RedactPlugin


class AcmeTokenPlugin(RedactPlugin):
    @property
    def name(self) -> str:
        return "acme"

    @property
    def description(self) -> str:
        return "Redacts ACME Corp API tokens (acme_live_*, acme_test_*)"

    def patterns(self) -> list[re.Pattern[str]]:
        return [
            re.compile(r"acme_(?:live|test)_[A-Za-z0-9]{32,}"),
        ]
```

The base class provides a default `redact()` that applies each pattern with
`re.sub`. Override it if you need custom logic (partial masking, context-aware
redaction, etc.).

## Related repos

| Repo | Purpose |
|------|---------|
| [urjitbhatia/it2mcp](https://github.com/urjitbhatia/it2mcp) | Upstream — iTerm2 MCP server |
| it2mcp-secfilter (this repo) | Output secret redaction |
| it2mcp-sandbox | Kernel-level file restrictions via macOS `sandbox-exec` |

## License

MIT — see [LICENSE](LICENSE). Original work copyright Urjit Singh Bhatia.
