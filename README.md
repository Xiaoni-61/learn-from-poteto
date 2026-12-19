# Learn from Poteto

**English** · [简体中文](README-zh.md) · [SKILL.md](skills/learn-from-poteto/SKILL.md)

Inspired by **Lauren Tan ([@poteto](https://x.com/poteto))** and her [4½-hour livestream building a game with AI agents](https://x.com/i/broadcasts/2YRJmylAQLqRZa).

This independent Agent Skill adapts 15 practices from the stream for writing, research, data analysis and coding. Your agent picks the ones that fit the task, from checking assumptions before a batch run to verifying the final result.

## Try it in a minute

Install with the [Skills CLI](https://github.com/vercel-labs/skills) and choose your agent when prompted.

```sh
npx skills add Xiaoni-61/learn-from-poteto --skill learn-from-poteto
```

In [Codex](https://developers.openai.com/codex/skills/), you can also ask the built-in installer directly.

```text
$skill-installer install https://github.com/Xiaoni-61/learn-from-poteto/tree/main/skills/learn-from-poteto
```

Start a new session after installation. Try this prompt in Codex.

```text
$learn-from-poteto Review this request before I give it to another agent.
“Remove duplicate customers from the spreadsheet.”
Give me one way this could go wrong and rewrite the request so I can check the result.
```

A useful review catches the risk of merging two people with the same name. For a sheet with reliable customer IDs, the revised request might read like this.

> Keep the original sheet. In a copy, group rows by customer ID. Flag blank IDs and conflicting details for review. Merge only exact duplicates. Show the row counts before and after, and verify that two different IDs with the same name both survived.

The agent can now check a specific failure. You can decide whether the rule fits your data before processing the full sheet.

## What the skill does

| # | Situation | What the agent does |
| --- | --- | --- |
| 1 | A long or messy brief | Separates explicit requirements from assumptions. |
| 2 | You know the effect but lack the terminology | Explains nearby terms with examples that distinguish them. |
| 3 | You have a reference | Identifies what to borrow and what to preserve. |
| 4 | A reversible technical choice | Checks the evidence and recommends a default. |
| 5 | Thousands of items to process | Tries ordinary and ambiguous cases before scaling. |
| 6 | A prompt looks complete | Finds a result that follows the wording but misses the goal. |
| 7 | Work spans several roles | Assigns inputs, outputs and review responsibilities. |
| 8 | Multiple tasks could run together | Checks dependencies and who owns shared edits. |
| 9 | Time or compute is limited | Focuses effort where a mistake would cost the most. |
| 10 | You return to a long task | Summarizes changes, blockers and decisions since the last update. |
| 11 | Only part of a draft needs editing | Preserves approved sections and checks for unintended changes. |
| 12 | A result is ready | Tests the outcome and explains what remains unverified. |
| 13 | The same mistake keeps returning | Turns a correction into a reusable check with examples. |
| 14 | A project needed several rounds of rework | Identifies what caused the extra rounds and proposes a fix. |
| 15 | A new session will take over | Separates current requirements from history and leaves a restart point. |

## More prompts

**Writing**

```text
$learn-from-poteto Tighten only the middle two paragraphs of this draft.
Keep the opening, conclusion and every quoted figure unchanged. Return only the edited draft.
```

**Research**

```text
$learn-from-poteto Compare the three proposals I attached using the same criteria.
Tell me which claim most affects the decision and whether its source supports it.
```

**Batch analysis**

```text
$learn-from-poteto Pilot these labels on 20 reviews, including mixed opinions.
Show where the rules disagree and stop before labeling the remaining reviews.
```

**Coding**

```text
$learn-from-poteto Fix the CSV export that drops leading zeros from account IDs.
Reproduce it first, test the exported file and check that numeric amounts still work.
```

**Handoff**

```text
$learn-from-poteto Write a handoff for a fresh session. Include the active decision,
what you verified, which attempts failed, and the first thing to do next.
```

The [skill](skills/learn-from-poteto/) contains Markdown instructions and optional Codex interface metadata. It works with one agent. Tool access, delegation and execution depend on the host and your permissions.

## Further reading

Two recaps helped shape this adaptation. [@0xaneri](https://x.com/0xaneri/status/2132897573266772327) collected 20 highlights from the stream, and [@meow2149](https://x.com/meow2149/status/2133012717850214596) applied the ideas to everyday software development.
