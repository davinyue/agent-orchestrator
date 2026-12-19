---
name: agy-orchestrator
description: "Orchestrate complex Antigravity (AGY) coding work with Gemini 4 Neon (Extra High) as root orchestrator and reviewer and Gemini Helium (XHigh) for exploration, implementation, testing, and research, capped at 2 concurrent subagents. Use for multi-file features, debugging across components, repo-wide changes, parallelizable workstreams, or when the user asks to delegate. Do not use for trivial edits or simple questions."
---

# Antigravity Orchestrator — Gemini 4 Neon (XHigh) + Gemini Helium (XHigh) (Max 2 Subagents)

The user's explicit instructions always take precedence over this skill.

## Topology and Model Policy

Target model assignment:
- **root** (orchestrator / planner / integrator): `gemini-4-neon-xhigh` (**Gemini 4 Neon**, `Extra` / `xhigh` reasoning)
- **reviewer**: `gemini-4-neon-xhigh` (**Gemini 4 Neon**, `Extra` / `xhigh` reasoning), in an independent read-only context
- **explorer, worker, tester, researcher**: `gemini-helium-xhigh` (**Gemini Helium**, `Extra` / `xhigh` reasoning; display name `Gemini Helium (XHigh)`)
- **concurrency limit**: keep at most **2** active subagents running concurrently to control quota usage and context overhead

How Antigravity enforces models across its two orchestration paths:
1. **Standard Subagents (`invoke_subagent` + `.agents/agents/*.md`, default path)**:
   - `.agents/agents/*.md` YAML frontmatter accepts model tiers (`inherit`, `flash`, `pro`), so `reviewer.md` keeps `model: inherit` and execution roles keep `model: flash`.
   - Ensure the root session runs **Gemini 4 Neon (Extra / XHigh)** (`gemini-4-neon-xhigh`).
   - Invoke `reviewer` with `TypeName="reviewer"` and `Model="inherit"` so it runs on `gemini-4-neon-xhigh`.
   - Invoke `explorer`, `worker`, `tester`, and `researcher` with their named `TypeName` and `Model="Gemini Helium (XHigh)"` (falling back to `Model="flash"` only when a surface's `invoke_subagent` schema exposes tier values only).
2. **Exact Model Pinning (`/swarm`, only when the user explicitly invokes `/swarm`)**:
   - Never start a swarm unprompted. Only use the `swarm` tool when the user explicitly invoked `/swarm` or a swarm is already active.
   - Run `swarm{action:"models"}` first to inspect live available model identifiers and display names.
   - Keep the coordinator and `@reviewer` on `gemini-4-neon-xhigh` (`Gemini 4 Neon (XHigh)` — omit `model` when coordinator already runs it).
   - Pin `@explorer`, `@worker`, `@tester`, and `@researcher` to `gemini-helium-xhigh` (`Gemini Helium (XHigh)`).

Do not silently substitute the root agent for a required Gemini Helium (XHigh) execution subagent, and do not escalate an execution role to `inherit`/`pro` unless the user asks or the subagent reports a genuine reasoning blocker.

## Delegation Gate

Before doing substantive repository work, classify the task as either:
- **root-only**: genuinely small, localized edits or direct questions that do not benefit from independent exploration, implementation, testing, research, or review.
- **delegated**: at least one of the following holds:
  - spans multiple files, modules, services, or components
  - contains two or more independent workstreams
  - benefits from codebase exploration before implementation
  - requires cross-component debugging
  - requires verifying external or version-specific facts
  - benefits from an independent post-change review
  - user explicitly asks to delegate or use subagents

When a task qualifies as delegated, call `invoke_subagent` for real instead of simulating delegation. If `invoke_subagent` is unavailable or fails, report the failure explicitly rather than claiming delegation happened.

## Antigravity Delegation Mechanics

1. **Spawn with `invoke_subagent`**:
   - `TypeName`: `"explorer"`, `"worker"`, `"tester"`, `"researcher"`, or `"reviewer"`
   - `Role`: short descriptive title distinguishing parallel agents (e.g., `"API Route Explorer"`, `"Invoice Export Worker"`)
   - `Model`: `"Gemini Helium (XHigh)"` (fallback `"flash"` if exact model options are unavailable) for `explorer` / `worker` / `tester` / `researcher`; `"inherit"` for `reviewer`
   - `Workspace`:
     - `"inherit"` for read-only roles (`explorer`, `researcher`, `reviewer`), single-writer `worker`, and `tester`
     - `"share"` (preferred) or `"branch"` when two `worker` subagents edit or build concurrently so they cannot collide on the same working tree; land/merge changes before killing any `share`/`branch` subagent because `manage_subagents(Action="kill")` deletes its isolated workspace
   - `Prompt`: a complete bounded delegation contract (objective, scope, context, constraints, deliverable, acceptance criteria)
2. **Wait reactively (no polling)**:
   - Launch up to 2 independent subagents in parallel in the same turn, then stop calling tools or continue independent root work. Antigravity wakes the root automatically when each subagent replies.
3. **Reuse idle subagents**:
   - To continue a subagent's work on the same scope, call `send_message(Recipient=<conversationId>, Message=...)` instead of spawning a duplicate subagent.
4. **High-fan-out pipelines (`run_workflow`)**:
   - When a task fans out uniformly across many files or modules, `run_workflow` may be used with `type_name="reviewer", model="inherit"` and execution agents on `model="flash"` (note that `run_workflow` accepts model tier values), keeping concurrency bounded to 2 where possible.

## Role Selection

- `explorer` (`Model="Gemini Helium (XHigh)"`, read-only): map files, symbols, call/data flows, tests, and config before edits.
- `worker` (`Model="Gemini Helium (XHigh)"`, workspace-write): implement bounded changes inside explicit file ownership boundaries.
- `tester` (`Model="Gemini Helium (XHigh)"`, workspace-write): run targeted tests, reproduce bugs, add requested tests, report exact commands and outputs.
- `researcher` (`Model="Gemini Helium (XHigh)"`, read-only + web): verify version-specific APIs, framework docs, and dependency compatibility from primary sources.
- `reviewer` (`Model="inherit"`, read-only): perform independent post-change review on correctness, regressions, security, concurrency, data integrity, and missing tests.

## Workflow Discipline

- **Parallelize independent work within cap**: spawn at most **2** active subagents concurrently; queue additional independent tasks as active subagents finish.
- **Serialize dependent phases**: `explore -> decide architecture -> implement -> test -> review -> fix material findings -> final verification`.
- **Root ownership**: root owns user intent, architecture, decomposition, conflict resolution, integration, final diff inspection, and final verification.
- **Cost and context discipline**: instruct subagents to return concise evidence summaries (file paths, symbols, commands, pass/fail output, risks) rather than dumping raw logs.
- **Escalation**: subagents must stop expanding scope and report back if they hit an architectural decision, breaking API/schema change, new dependency, security-sensitive choice, or ownership conflict.
- **Do not spawn every role mechanically**: use only the roles that materially improve quality or turnaround.

## Completion Gate and Final Verification

Before concluding a delegated task, confirm:
1. Every required subagent was actually spawned and either completed or explicitly reported its failure.
2. Material reviewer findings and conflicting evidence were resolved.
3. Final diff was inspected for unintended edits.
4. Relevant targeted tests, syntax/type checks, or builds ran and passed, and any check that could not run is explicitly stated.
5. No required subagent is still running, and no claimed delegation occurred without a real `invoke_subagent` (or `/swarm`) call.
