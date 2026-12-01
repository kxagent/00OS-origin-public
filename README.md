# 00OS / 1000xbrain

An on-demand, description-triggered skill library for coding agents, written by Tyler Youk in early 2025.

## Dates (from the original git history)

- **2025-02-13**: first AI rules committed: a modal agent operating system ("Rules for AI": Analysis Mode and Implementation Mode, mode switching, logs and task files). That file is in [`2025-02-13-first-ai-rules/`](2025-02-13-first-ai-rules/cursor_rules_for_ai.md) (original commit `227cb76` in a private repo).
- **2025-04-02**: the 248 skill files: 248 `.mdc` instruction files under [`.cursor/rules/`](.cursor/rules) in `core/` (identity, modes), `knowledge/` (guides, patterns, reference), `parameters/` (commands) and `workflows/` (original commit `e33557a` in the private `00OS-origin` repo, 2025-04-02 12:04 ET).

## How it works

Each knowledge file opens with frontmatter like this:

```
---
description: USE WHEN accessing knowledge components, implementing knowledge references, or managing fetch_rules tool usage
alwaysApply: false
---
```

The agent sees only the descriptions. When a task matches one, it pulls in that file's body on demand through the `fetch_rules` tool (see [`knowledge/guides/fetch-rules.mdc`](.cursor/rules/knowledge/guides/fetch-rules.mdc)). Name and description are always loaded and the body arrives on request. That is the same contract Anthropic shipped as Claude Code Agent Skills on 2025-10-16.

## About this copy

This is a cleaned snapshot of the private `00OS-origin` repository as it stood at commit `e33557a` (2025-04-02), published without its git history. The original history (350 commits, 2025-04-02 to 2025-10-19) stays private because later commits contain credentials. This snapshot was scanned with gitleaks and trufflehog, and neither found anything.
