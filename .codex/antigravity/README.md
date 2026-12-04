# Antigravity setup

Antigravity-specific packaging for the shared instructions, reference docs, and skills in this checkout.

## Contents

- [plugin.json](plugin.json) packages the shared [../AGENTS.md](../AGENTS.md), [../docs/](../docs/), and [../skills/](../skills/) as a single reversible `personal-agent` plugin.

## Set up on Windows

Link the plugin under `~/.gemini/config/plugins/personal-agent/`, where `~` is your Windows user profile directory. The directory name (`personal-agent`) must match `name` in [plugin.json](plugin.json).

Before replacing a file or link, compare the file contents or link target with the intended setup, and check `~/.gemini/config/` for conflicting plugin names or global skills (duplicate plugin `name` values collide silently). Creating file symlinks on Windows requires Developer Mode or elevated privileges; if symlink creation fails with access denied, stop and ask the user rather than silently copying files.

1. Create `~/.gemini/config/plugins/personal-agent/rules/`. Do not pre-create a real `skills/` directory, because `skills` will be a directory junction.
2. In `~/.gemini/config/plugins/personal-agent/`, create a `plugin.json` file symlink to the tracked [plugin.json](plugin.json).
3. In `~/.gemini/config/plugins/personal-agent/rules/`, create an `AGENTS.md` file symlink to the tracked [../AGENTS.md](../AGENTS.md) and a `docs` directory junction to the tracked [../docs/](../docs/) folder so relative links in `AGENTS.md` resolve through that junction.
4. In `~/.gemini/config/plugins/personal-agent/`, create a `skills` directory junction to the tracked [../skills/](../skills/) folder. Follow each skill's setup instructions for any required tools.
5. Keep machine-local MCP servers and machine-specific skills outside this repository (in `~/.gemini/config/mcp_config.json` or a separate local-only plugin).
6. Do not hand-edit `~/.gemini/config/config.json` to enable the plugin. Plugins without `"disabled": true` load live without restarting (skills apply from the next turn), and the plugin can be reviewed or toggled on Antigravity's Customizations page (`customization://personal-agent`).

## Verify

1. Confirm all four links (`plugin.json`, `rules/AGENTS.md`, `rules/docs`, and `skills`) resolve cleanly.
2. Confirm in Antigravity's Customizations UI (or via Antigravity's `GetAllPlugins` RPC) that `personal-agent` loads enabled with the three shared skills (`karpathy-guidelines`, `p4-safe-workflow`, `powershell-safe-invocation`) and **only** `rules/AGENTS.md` in its rules list. If files under `rules/docs/` are also loaded as always-on rules, stop and report so the `docs` layout can be adjusted instead of inflating always-on context.

Updating this checkout refreshes the linked manifest, instructions, docs, and skills automatically.

See the official documentation for [plugins](https://antigravity.google/docs/plugins.md), [rules](https://antigravity.google/docs/rules.md), and [skills](https://antigravity.google/docs/skills.md).
