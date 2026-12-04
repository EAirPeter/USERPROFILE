# Personal Agent Setup

Single center for personal preferences, instructions, reference docs, and skills shared across computers and coding agents. This directory keeps the `.codex` name for compatibility with existing Codex links; it does not apply only to Codex, but serves as the shared setup center for any coding agent.

Use relative paths, environment variables, or runtime path discovery in shared docs and skills. Keep machine-specific references in each agent's local setup.

## Shared Contents

- [AGENTS.md](AGENTS.md) contains global instructions and links to the Python, Unreal Engine, and WinDbg references in [docs/](docs/).
- [docs/](docs/) contains on-demand technical reference guides (`Python.md`, `UnrealEngine.md`, `WinDbg.md`).
- [skills/](skills/) contains `karpathy-guidelines`, `p4-safe-workflow`, and `powershell-safe-invocation`.

## Per-Agent Setup

Follow only the subfolder for the agent(s) being set up on this machine, and do not modify other agents' home directories.

- [codex/](codex/README.md) contains Codex preferences ([codex/config.toml](codex/config.toml)) and Windows setup instructions.
- [antigravity/](antigravity/README.md) contains the Antigravity plugin manifest ([antigravity/plugin.json](antigravity/plugin.json)) and Windows setup instructions.
