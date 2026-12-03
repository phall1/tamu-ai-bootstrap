# AI Starter

A blank starting point for building anything with [Claude Code](https://claude.com/claude-code),
using a TAMU AI Chat API key or a Claude subscription.

## Start

```bash
curl -fsSL https://raw.githubusercontent.com/phall1/tamu-ai-bootstrap/main/install.sh | bash
```

On Windows, first run `wsl --install` in PowerShell as administrator, restart,
and use the **Ubuntu** app.

Setup installs the tools, logs you in to GitHub, connects Claude, and opens it.
For TAMU AI, make a key at [chat.tamu.ai](https://chat.tamu.ai).

Later: `cd ~/ai-project && claude`

## Commands

| Command | Does |
| --- | --- |
| `bin/doctor` | Checks everything and prints fixes |
| `bin/use tamu` / `bin/use claude` | Switches provider (restart Claude after) |

## Included

- **Python:** [uv](https://docs.astral.sh/uv/), [ruff](https://docs.astral.sh/ruff/)
- **TypeScript:** [bun](https://bun.sh), [Effect v4](https://effect.website), [oxlint](https://oxc.rs) with [anti-slop](https://github.com/dmmulroy/anti-slop), oxfmt
- **Tool versions:** [mise](https://mise.jdx.dev)
- **Commits:** auto-formatted and scanned for secrets
- **Agent rules:** `CLAUDE.md` and `.claude/`
