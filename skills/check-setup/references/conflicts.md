# Known conflicts and fixes

Based on the Claude Code documentation, checked December 2026.

## Contents

- Which side wins
- Output style
- CLAUDE.md and rules
- Hooks
- Permissions and organization settings
- Other plugins, skills and agents
- Modes and other apps

## Which side wins

| Thing | Rule |
| :- | :- |
| Settings, including `outputStyle` | Organization settings first, then `.claude/settings.local.json`, then `.claude/settings.json`, then `~/.claude/settings.json` |
| Output styles | One is active at a time. A plugin style marked `force-for-plugin` replaces the user's choice |
| CLAUDE.md files | All of them load. If two disagree, Claude may follow either |
| Hooks | All of them run. Any one of them can block |
| Skills from plugins | Named with the plugin in front, so they never replace the user's own skills |
| Instructions in general | CLAUDE.md, rules and output styles are guidance. Hooks and permissions are enforced |

## Output style

| Symptom | Cause | Fix |
| :- | :- | :- |
| No brief appears | The style is not selected. Installing the plugin does not switch it on | `/output-style prompt-forge:auto` |
| Works in one project only | The command saves the choice for that project | Put `"outputStyle": "prompt-forge:auto"` in `~/.claude/settings.json` |
| Set for all projects, but one ignores it | That project's own settings name another style | Change `outputStyle` in that project's `.claude/settings.local.json` |
| Style changes back by itself | Another plugin forces its own style | Turn that plugin off, or use `/prompt-forge:run` when wanted |
| Concise, Explanatory or a personal style stopped working | Only one style can be active | Choose one, or keep the other style and use `/prompt-forge:run` |
| A personal style is also called `auto` | No clash: this one is `prompt-forge:auto` | Use the full name |
| Name typed by hand does not work | Letter case has to match in the settings file | Use exactly `prompt-forge:auto` |
| Edits to a style file do nothing | Style files are read at startup | Restart Claude Code |

## CLAUDE.md and rules

| Rule found | Effect | Fix |
| :- | :- | :- |
| "No preamble", "answer directly", "be brief" | Project rules win, so the brief may shrink or disappear | Add to CLAUDE.md: "A short Prompt Forge brief before a task is fine" |
| "Always ask before starting" | Claude asks more and assumes less | Keep it if wanted. Otherwise limit it to risky steps |
| "Never ask questions" | Choices go under Assuming | No fix needed |
| "Always reply in English" (or another language) | Brief and reply use that language | No fix needed |
| Its own plan or brief template | Two formats compete | Keep the project's template and use `/prompt-forge:run` only when wanted |
| Very long CLAUDE.md | Every instruction gets less attention | Move reference material into skills or `.claude/rules` |

## Hooks

Prompt Forge has no hooks of its own, so it adds no scripts and cannot block or slow down anything.

| Hook found | Effect | Fix |
| :- | :- | :- |
| `UserPromptSubmit` that adds text | Claude sees the message and the added text. A hook cannot replace the user's words | Fine if it adds project facts |
| `UserPromptSubmit` from another prompt-improving plugin | Two tools interpret the same message, which can mean extra waiting and mixed instructions | Keep one and turn the other off |
| `UserPromptSubmit` that blocks | The message never reaches Claude, so there is no brief | Read the hook's message. Change it only if it is the user's own hook |
| `PreToolUse` that blocks | A step in the brief is refused | Intended. Claude reports it and does not work around it |
| `Stop` that sends Claude back to work | More checking after the work is finished | Fine for tests. Remove duplicates |
| `SessionStart` that adds instructions | May set another style or tone | Remove instructions that repeat or contradict the output style |
| `disableAllHooks` is on | Prompt Forge still works | No fix needed |

## Permissions and organization settings

| Situation | Effect | Fix |
| :- | :- | :- |
| A tool is denied | Claude leaves it out or reports the block | Change the rule only if the user wants to |
| Auto-accept or a similar mode is on | Fewer permission prompts, while the brief still gives no permission by itself | For risky work, use plan mode |
| The organization fixes the output style or limits plugins | The style cannot be selected | Ask the administrator. `/prompt-forge:run` may still work |
| `--safe-mode` | All plugins and custom styles are off | Start Claude Code normally |

## Other plugins, skills and agents

| Situation | Effect | Fix |
| :- | :- | :- |
| Another plugin with the name `prompt-forge` | Parts of one of them can be left out | Keep one |
| A personal skill called `run`, `deep` or `write` | No clash: use `/prompt-forge:run` for this one | None |
| A slash command with its own steps | Its steps win and the brief is skipped | None |
| The plugin is set to `false` under `enabledPlugins` | Nothing from Prompt Forge loads in that project | Turn it on again in `/plugin` |
| Subagents do not write briefs | Expected: output styles do not reach them | Claude passes them the brief |
| The plugin was added both on claude.ai and in the terminal | The same skills may be listed twice | Keep one |

## Modes and other apps

| Situation | Effect | Fix |
| :- | :- | :- |
| Plan mode | The brief opens the plan | None |
| Script use with `claude -p` | A visible brief can break output that a program reads | Say "JSON only", or start with `raw:` |
| Claude app chat | Output styles and agents are ignored there | Use `/prompt-forge:run`, or say "make a prompt from this and run it" |
| Cowork | Output styles are ignored; skills and agents work | Use `/prompt-forge:run` |

## Sources

- Output styles: https://code.claude.com/docs/en/output-styles
- What wins when features overlap: https://code.claude.com/docs/en/features-overview
- Finding configuration problems: https://code.claude.com/docs/en/debug-your-config
- Hooks: https://code.claude.com/docs/en/hooks
- What each Claude app loads: https://claude.com/docs/plugins/platform-support
