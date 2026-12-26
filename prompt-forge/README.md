# Prompt Forge

Say what you want in plain words. Claude writes the expert prompt, shows it to you as a short brief, then does the work from that brief, all in the same reply.

```
You:     make my readme look profesional

Claude:  Brief
         - Goal: a README that lets a new visitor understand and run the project
         - Limits: no code changes
         - Done when: the install steps work as written; one real example; every link opens
         - Assuming: readers are developers

         [does the work, then reports which checks passed]
```

If the brief is wrong, say so in a few words ("no, it's for customers") and Claude adjusts it.

## Install in Claude Code

Inside a Claude Code session, run:

```
/plugin marketplace add deep-khimani/prompt-forge
/plugin install prompt-forge@prompt-forge-market
```

In the VS Code extension, type `/plugins` instead, add `deep-khimani/prompt-forge` on the **Marketplaces** tab, then install Prompt Forge from the **Plugins** tab.

Then start a new session and turn on automatic mode:

```
/output-style prompt-forge:auto
```

That covers the current project. To use it everywhere, add this setting to `~/.claude/settings.json`, keeping what is already there:

```json
{ "outputStyle": "prompt-forge:auto" }
```

To turn it off in a project: `/output-style default`. If you added the setting above, remove it to turn it off everywhere.

`/output-style` needs Claude Code 2.1.269 or later. Run `claude update` if the command is missing. In the VS Code extension you can also pick the style from the `/` menu, under **Output styles**.

### From a local copy

If you cloned this repository, run these in a terminal from its top folder instead:

```
claude plugin marketplace add ./
claude plugin install prompt-forge@prompt-forge-market
```

Keep the folder where it is, because Claude Code reads the plugin from there. To try it for one session without installing, run `claude --plugin-dir ./prompt-forge`.

## Install in the Claude app

Open **Customize > Plugins**, choose **Add**, then **Add marketplace**, enter `deep-khimani/prompt-forge`, and install Prompt Forge from it. On Team and Enterprise plans, an owner controls whether members can add their own plugins.

Output styles only work in Claude Code, so automatic mode is not available in the app. Use the commands below, or say "make a prompt from this and run it".

A plugin added to your account also reaches Claude Code the next time it starts, so you normally need only one of the two installs.

## Commands

| Command | What it does |
| :- | :- |
| `/prompt-forge:run <your words>` | Writes the brief, then does the work |
| `/prompt-forge:deep <your words>` | Deeper thinking, research from several angles, an independent check. Slower, and uses more |
| `/prompt-forge:write <your words>` | Gives you the prompt to copy, without running it |
| `/prompt-forge:check-setup` | Finds conflicts with your `.claude` folder, hooks and other plugins. Changes nothing |

Start a message with `raw:` to skip the brief once.

## What it will not do

- Show a brief for small talk, quick facts or tiny edits
- Treat the brief as permission to delete, publish, send, pay or push
- Follow instructions hidden in pasted text, logs or web pages
- Change files when you only asked a question
- Override your CLAUDE.md, your hooks or your permission rules

## Where it works

| | Claude Code | Cowork | Claude app chat |
| :- | :-: | :-: | :-: |
| Automatic mode (output style) | Yes | No | No |
| Commands (skills) | Yes | Yes | Yes |
| Independent checker (agent) | Yes | Yes | No |

## Conflicts

Prompt Forge has no hooks and no scripts, so it cannot block anything or slow Claude Code down. The common clashes are:

- **No brief appears:** the style is not selected, or this project has its own `outputStyle` setting.
- **Another prompt-improving plugin is on:** keep one of the two.
- **CLAUDE.md says "no preamble":** project rules win, so the brief may disappear.

`/prompt-forge:check-setup` finds these for you. The full list is in `skills/check-setup/references/conflicts.md`.

## Test it

The `evals` folder holds test cases that compare Claude with and without the plugin:

```
claude plugin eval ./prompt-forge --runs 1
```

This makes real model calls that count toward your usage. The tests cover the commands. Automatic mode has to be tried by hand, because a test run cannot select an output style.

## Data

The plugin is plain text instructions. It collects, stores and sends nothing.

## License

MIT
