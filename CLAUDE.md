# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Project Is

Superpowers is a composable library of AI coding agent skills that guide agents through professional development workflows—TDD, systematic debugging, brainstorming, code review, subagent orchestration, and more. It is platform-agnostic: it ships as a Claude Code plugin, Cursor plugin, Gemini CLI extension, and OpenCode plugin.

## No Build/Test Scripts

The project has a minimal `package.json` (main field points to `.opencode/plugins/superpowers.js`). There are no build, lint, or test npm scripts. The source consists of Markdown skill definitions and shell hook scripts.

## Architecture

**Session startup flow**: A `SessionStart` hook (`hooks/session-start`) runs on agent start, detects the platform via environment variables (`CLAUDE_PLUGIN_ROOT`, `CURSOR_PLUGIN_ROOT`), reads `skills/using-superpowers/SKILL.md`, and injects it as `additionalContext` so the agent knows which skills exist and when to activate them.

**Skills library** lives in `skills/{skill-name}/SKILL.md`. Each skill has YAML frontmatter (name, description, trigger conditions) followed by markdown workflow steps. Skills are mandatory structured workflows, not optional suggestions, and activate automatically when trigger keywords appear in context.

Available skills:
- `using-superpowers` — meta skill; injected at session start
- `test-driven-development` — RED-GREEN-REFACTOR workflow
- `verification-before-completion` — prevents premature "done" declarations
- `systematic-debugging` — root-cause tracing with sub-guides
- `brainstorming` — Socratic method with optional WebSocket visual UI (`skills/brainstorming/scripts/server.cjs`)
- `writing-plans`, `executing-plans`
- `requesting-code-review`, `receiving-code-review`
- `subagent-driven-development`, `dispatching-parallel-agents` — multi-agent orchestration
- `using-git-worktrees`, `finishing-a-development-branch`
- `writing-skills` — framework for authoring new skills

**Other directories**:
- `agents/` — reusable agent prompt files (e.g., `code-reviewer.md`)
- `commands/` — user-callable slash commands (brainstorm, write-plan, execute-plan)
- `hooks/` — platform-specific hook runners
- `tests/` — test suites for brainstorm server, skill triggering, subagent workflows

**Platform distribution**:
- `.claude-plugin/plugin.json` — Claude Code marketplace
- `.cursor-plugin/plugin.json` — Cursor plugin
- `.opencode/plugins/superpowers.js` — OpenCode JavaScript entry point
- `gemini-extension.json` — Gemini CLI (references `GEMINI.md` which includes `skills/using-superpowers/SKILL.md`)

## Adding or Modifying Skills

Follow the structure in `skills/writing-skills/SKILL.md`. Each skill needs: YAML frontmatter with trigger conditions, clear phase/step markdown, and (optionally) supporting scripts or agent prompts.
