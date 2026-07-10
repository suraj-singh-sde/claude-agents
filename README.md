# Custom Agents

Collection of Claude Code subagent definitions. Each `.md` file = one agent (frontmatter `name`, `description`, `tools` + system prompt). Drop into a project's `.claude/agents/` to make them available via the `Agent` tool.

## Agents

| File | Agent | Use when |
|---|---|---|
| `code-reviewer-agent.md` | code-reviewer-agent | After writing/modifying code, before commit or PR. Reviews diff + traces downstream impact (callers, importers, tests, configs). |
| `debugger-agent.md` | debugger-agent | Test fails, exception thrown, output wrong. Reproduces bug, traces root cause, applies minimal fix, verifies. |
| `deep-researcher-agent.md` | deep-research-agent | Before implementing non-trivial feature/fix. Researches codebase + docs, compares approaches, returns execution plan (no code written). |
| `doc-writer-agent.md` | doc-writer-agent | Code undocumented or docs stale. Writes docstrings, READMEs, API refs matching project's existing style. |
| `refoactor-agent.md` | refactorer-agent | Clean up duplicated/unclear/long code without changing behavior. Verifies against existing tests. |
| `security-auditor-agent.md` | security-auditor-agent | Security review before shipping sensitive features. Read-only: flags injection, auth gaps, secrets, ranks by severity. |
| `test-writer-agent.md` | test-writer-agent | New functionality lacks coverage. Writes unit/integration/edge-case tests matching project conventions. |
| `user-behavior-agent.md` | user-behavior-agent | New code must blend into existing codebase. Studies conventions (naming, layering, idioms) then writes/aligns code to match. |

## Structure

Each file:
```
---
name: agent-name
description: when to invoke this agent
tools: Read, Glob, Grep, Bash, ...
---

<system prompt / process the agent follows>
```
