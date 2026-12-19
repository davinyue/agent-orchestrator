# Neon XHigh + Helium XHigh Orchestration

Choose the default `NeonXHigh-HeliumXHigh` profile when you want **Gemini 4 Neon (Extra High)** to plan, orchestrate, integrate, and independently review while **Gemini Helium (XHigh)** (with `model: flash` frontmatter/fallback) execution roles handle codebase exploration, bounded coding, testing, and research.

## Topology

```text
Gemini 4 Neon (Extra High) root (`gemini-4-neon-xhigh`)
├── explorer   (model: flash frontmatter / invoke_subagent: Gemini Helium (XHigh) / /swarm: gemini-helium-xhigh, read-only)
├── worker     (model: flash frontmatter / invoke_subagent: Gemini Helium (XHigh) / /swarm: gemini-helium-xhigh, workspace-write)
├── tester     (model: flash frontmatter / invoke_subagent: Gemini Helium (XHigh) / /swarm: gemini-helium-xhigh, workspace-write)
├── researcher (model: flash frontmatter / invoke_subagent: Gemini Helium (XHigh) / /swarm: gemini-helium-xhigh, read-only + web)
└── reviewer   (model: inherit -> gemini-4-neon-xhigh, read-only)
```

## Project-scoped installation

Run `./setup.sh` (or `setup.ps1`) and pick profile `1` (`NeonXHigh-HeliumXHigh`), or manually copy:

- `profiles/NeonXHigh-HeliumXHigh/agents/` -> `<target-repo>/.agents/`
- `AGENTS.md` -> `<target-repo>/AGENTS.md` (append if the file already exists)

Antigravity discovers `.agents/agents/*.md`, `.agents/skills/agy-orchestrator/SKILL.md`, and `AGENTS.md` automatically in Antigravity App, Antigravity CLI, and Antigravity IDE.

## Configuring the root model

### Antigravity App / IDE

Select **Gemini 4 Neon** in the model selector and set thinking level to **Extra** (`Gemini 4 Neon (XHigh)`).

### Antigravity CLI

Start a session directly:

```sh
agy --model gemini-4-neon-xhigh
```

Or merge `profiles/NeonXHigh-HeliumXHigh/cli/settings.json` into `~/.gemini/antigravity-cli/settings.json`:

```json
{
  "$schema": "https://antigravity.google/schemas/v1/settings.json",
  "model": "Gemini 4 Neon (XHigh)",
  "agentMode": "auto",
  "toolPermission": "proceed-in-sandbox",
  "enableTerminalSandbox": true
}
```

## Exact model pinning across subagents and `/swarm`

In `.agents/agents/*.md` YAML frontmatter, `model` accepts model tiers (`inherit`, `flash`, `pro`):

- `reviewer` (`model: inherit`) runs the exact root model (`gemini-4-neon-xhigh`).
- `explorer`, `worker`, `tester`, and `researcher` (`model: flash`) declare Antigravity's Flash subagent tier as their baseline/fallback.

In `invoke_subagent`, pass the exact model display name `Model="Gemini Helium (XHigh)"` for execution roles (falling back to `Model="flash"` only on surfaces whose schema exposes tier values only), and `Model="inherit"` for `reviewer`.

When you launch `/swarm`, instruct the coordinator to verify live IDs via `swarm{action:"models"}`, pin `@explorer`, `@worker`, `@tester`, and `@researcher` to `gemini-helium-xhigh` (`Gemini Helium (XHigh)`), and keep the coordinator and `@reviewer` on `gemini-4-neon-xhigh` (`Gemini 4 Neon (XHigh)`).

For a 2-subagent concurrency cap and global `~/.gemini/config/` installation, see [low-concurrency.md](low-concurrency.md).
