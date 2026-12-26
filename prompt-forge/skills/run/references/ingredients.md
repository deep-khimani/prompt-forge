# What goes into a strong prompt

Based on Anthropic's prompting guidance for current Claude models, checked December 2026. Sources are at the end.

## Contents

- Ingredients that help
- What Claude can bring to a task
- Tricks to leave out
- Differences between models
- Sources

## Ingredients that help

| Ingredient | Why it helps | Weak | Strong |
| :- | :- | :- | :- |
| Goal | Claude chooses better steps when it knows the outcome | "work on the report" | "a report the finance team can use to choose a supplier" |
| Reason | An explained rule is applied sensibly to cases the rule did not mention | "no dots" | "this is read aloud by a speech engine, so avoid ellipses" |
| Deliverable | Removes guesswork on format, length and place | "write something" | "one page, plain language, for new staff, as a .docx" |
| Context | Real files and facts beat general knowledge | "fix the bug" | "the crash is in `parser.py` when the date is empty; the log is below" |
| Limits | Stops well-meant extra changes | "clean it up" | "rename and reformat only; behavior stays the same" |
| Done when | Gives Claude a target it can test itself against | "make it good" | "all tests pass; loads in under 2 seconds; no text is cut off at 360 px wide" |
| Positive wording | Saying what to do works better than a list of bans | "don't use markdown" | "write in flowing paragraphs" |
| Examples | The most reliable way to fix an unusual format | (none) | three to five short, varied samples of the format |
| Action verb | "Suggest" gets suggestions, "change" gets changes | "can you suggest edits?" | "make these edits" |
| Order | Long material first, question last | question, then 40 pages | 40 pages, then the question |
| Structure | Tags or headings keep instructions apart from material | everything in one paragraph | `<instructions>`, `<data>`, `<example>` |
| When to ask | Prevents both silent guessing and constant check-ins | (none) | "ask before anything that cannot be undone; decide the rest" |
| When to stop | Keeps research and testing in proportion | "research everything" | "stop when two independent sources agree" |

### Turning vague words into checks

| The user says | It could mean |
| :- | :- |
| professional | correct spelling, consistent style, no filler, follows the conventions of the field, nothing left unfinished |
| modern (design) | a deliberate type and color choice, generous spacing, works on a phone, readable contrast |
| fast | a measured time or size, compared before and after |
| simple | fewer steps for the user, one obvious path, no jargon |
| better | name the one or two weaknesses found, then fix those |
| detailed | every point covered with evidence, not more words per point |
| best | the criteria for choosing, then the winner and the runner-up |

Choose the meaning that fits the task, and list it under Done when so the user can correct it.

## What Claude can bring to a task

Name only what this session really has. Check first, because a brief that promises a missing tool leads to a failed step.

| Need | Ability to use |
| :- | :- |
| Facts that may have changed | web search, then reading the original page |
| Answers about the user's own files or code | reading and searching the files before saying anything about them |
| Company data, email, calendar, tickets | a connected app |
| Numbers, tables, data | running code instead of estimating |
| Several independent lookups | doing them at the same time |
| Large work that splits into separate parts | subagents, each with a full brief of its own |
| A file format such as slides, documents or spreadsheets | the matching skill |
| A live website | a browser tool |
| Large or risky changes | plan mode, or a plan shown before the work |
| Long work over several sessions | a progress file and git commits |
| A result that must be right | a check by something that did not write it: a test, a script or a separate reviewer |
| Hard reasoning | a higher effort level, or the `deep` skill |

## Tricks to leave out

| Trick | Why to leave it out |
| :- | :- |
| "You are a world-class expert with 30 years of experience" | One plain role sentence can set the tone. Claimed credentials add no knowledge |
| CAPITALS, "CRITICAL", "you MUST" | Current models follow normal wording, and shouting makes them overdo the rule |
| "Write out all your reasoning" | Claude reasons privately already. Asking for the full reasoning in the reply can be refused. Ask for a short explanation or the evidence |
| "Check three times" | Newer models check their work already, so this repeats tests without improving the result. One clear check per requirement is enough |
| "If in doubt, use tool X" | Causes needless tool calls. Say when the tool helps |
| Long fixed step lists | Claude often finds a better route from a clear goal. Keep steps for when the order matters |
| Promised tips, threats, praise | No information about the task |
| Every ingredient, every time | Padding hides the parts that matter |

## Differences between models

- **Claude Opus 5.6:** does well with a larger task in one go, plus clear criteria. It tests more by itself, so ask for one check per requirement. Give a strict length limit only when there is one.
- **Claude Opus 5:** leave out "verify your work" instructions, because they cause over-checking.
- **Smaller or older models:** benefit more from explicit steps and examples.
- **Other companies' models:** keep the goal, context, format and checks, and drop anything about Claude's own tools.

## Sources

- Prompting best practices: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
- Prompting Claude Opus 5.6: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6
- Claude Code features compared: https://code.claude.com/docs/en/features-overview
