---
name: check-setup
description: >
  Finds conflicts between Prompt Forge and the rest of a Claude Code setup: output style settings, CLAUDE.md, rules, hooks,
  permissions, and other plugins or skills. Reads only and changes nothing. Use when the user asks "why is there no brief",
  "why do I get two briefs", "is Prompt Forge conflicting with my .claude folder", "check my setup",
  or runs /prompt-forge:check-setup.
---

# Check the setup for conflicts

Find what could stop Prompt Forge from working or make it clash with something else, explain it in plain words, and offer fixes. Change nothing until the user says yes to a specific fix.

This check is for Claude Code. In the Claude app's chat, output styles, hooks and `.claude` settings do not load, so say that and stop.

## Protect secrets

Settings files can hold keys and tokens. Search them for the setting names below and show only the matching lines. Do not open a whole settings file, and never print values from `env`, `headers`, `apiKeyHelper` or anything that looks like a key.

## 1. Look

Search these places, skipping any that do not exist:

| Place | Search for |
| :- | :- |
| `.claude/settings.local.json`, `.claude/settings.json`, `~/.claude/settings.json` | `outputStyle`, `enabledPlugins`, `disableAllHooks`, and the hook names `UserPromptSubmit`, `UserPromptExpansion`, `SessionStart`, `Stop`, `PreToolUse` |
| `.claude/output-styles/`, `~/.claude/output-styles/` | which styles exist |
| `CLAUDE.md`, `CLAUDE.local.md`, `.claude/CLAUDE.md`, `.claude/rules/`, `~/.claude/CLAUDE.md` | rules on reply format, length, language, asking questions, plans or summaries |
| `~/.claude/plugins/` | `force-for-plugin` in output styles, and `UserPromptSubmit` in `hooks.json` files |
| `.claude/skills/`, `~/.claude/skills/`, `.claude/agents/`, `~/.claude/agents/` | skills or agents that also rewrite prompts |

If the tools available cannot read a place, or the user declines, list it as not checked.

Some facts can only be seen by the user. Ask them to run these if the answer is still unclear: `/output-style` for the active style, `/status` for the settings in force and any organization settings, and `/hooks` for active hooks.

## 2. Compare

Match what was found with `references/conflicts.md`, which explains each known conflict, which side wins and the fix.

## 3. Report

Start with one sentence: working, working with a clash, or not active, and the reason. Then a table, worst first, with only the rows that matter:

| Found | Effect | Fix |
| :- | :- | :- |

End with what was not checked. If there is a clear fix, offer to make it and name the file and the exact line. Prefer the smallest change, prefer the user's own settings over the team's shared ones, and never offer to change organization settings or to remove a safety hook.
