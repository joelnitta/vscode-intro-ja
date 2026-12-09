---
title: 'Prompting and context'
teaching: 15
exercises: 15
---

:::::::::::::::::::::::::::::::::::::: questions

- How do I write prompts that get useful results?
- How do I point the agent at the right files?
- How can I give the agent standing instructions for my project?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Improve a vague prompt by adding a goal, context, and constraints.
- Use @-mentions to tell the agent which files matter.
- Use Plan mode to review an approach before any changes are made.
- Create a `CLAUDE.md` file with project instructions.

::::::::::::::::::::::::::::::::::::::::::::::::

## What makes a good prompt?

The agent only knows what is in your files and in your prompt. It cannot read your mind.
A useful prompt usually has:

- **a goal**: what you want to end up with,
- **context**: which files matter and what the work is for,
- **constraints**: what *not* to do, and the format you want,
- **a way to check**: how you (or the agent) will know it worked.

Compare:

```text
clean up the data
```

with:

```text
I'm preparing @observations.csv for a group meeting. Remove exact duplicate rows
only. Don't change any other values. Afterwards, tell me how many rows you removed
and which ones.
```

The second prompt is longer, but it leaves much less to guesswork, and it asks the agent
to report what it did so that you can check.

## Pointing at files with @-mentions

Type `@` in the prompt box followed by part of a file name, then pick the file from the list.
This tells Claude exactly which file you mean. You can also select some lines in the editor
before you type: Claude sees the selection and can work on just those lines.

## Small steps beat big requests

A long, vague request ("tidy the whole project and write a report") gives the agent many chances
to go wrong, and gives you a huge diff to review. Break the work into small steps,
and commit after each one.

## Plan first

For anything bigger than a small edit, switch to **Plan** mode (click the mode at the bottom of
the prompt box, or type `/plan`). Claude will investigate and describe what it *intends* to do
without changing anything. Read the plan, ask for changes, and only then let it proceed.

## Starting fresh

Everything in the current conversation is sent to the model with every new request. When you
move on to a different task, type `/clear` to start a new conversation. This keeps old,
irrelevant instructions from confusing the agent, and it lowers the cost.

## Standing instructions: `CLAUDE.md`

If you find yourself repeating the same instructions ("never change the raw data",
"dates are YYYY-MM-DD"), put them in a file called `CLAUDE.md` in the top of your project folder.
Claude Code reads this file at the start of every conversation in that project.

```markdown
# Project instructions

- This is bird survey data from spring 2026 at three sites.
- Dates are written YYYY-MM-DD.
- Never guess missing or unclear counts. Ask me instead.
- Keep changes small and explain what you changed.
```

Because `CLAUDE.md` is an ordinary file in your project, commit it with git like any other file.
Your collaborators then get the same instructions.

::::::::::::::::::::::::::::::::::::: instructor

`/init` asks Claude to draft a `CLAUDE.md` for the project. Check whether it works in the
extension panel for the version you're teaching with. If it doesn't, have learners write the file
by hand as shown above, which is also a good exercise in thinking about what the agent needs to know.

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge

## Improve the prompt

Rewrite this prompt so that it has a goal, context, constraints, and a way to check:

```text
make a chart
```

Then try your prompt (commit first!) and review the result.

:::::::::::::::::::::::: solution

One possible improvement:

```text
Add a bar chart to @summary.html showing the total number of birds counted at each
site. Use plain HTML and CSS only, with no external libraries or internet
connection needed. Use only the data in @observations.csv. After you finish, tell
me the total for each site so I can check the chart.
```

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge

## Write your own CLAUDE.md

Create a `CLAUDE.md` for the `field-notes` project with at least three instructions.
Commit it. Then type `/clear` and ask Claude, "What rules should you follow in this project?"
Does it know about your instructions?

:::::::::::::::::::::::: solution

Claude should summarise the rules from your `CLAUDE.md` even though the new conversation never
mentioned them, because it reads the file at the start of every conversation.

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints

- Good prompts state a goal, context, constraints, and a way to check.
- Use `@` to mention files, or select text, so the agent works on the right thing.
- Break work into small steps; use Plan mode for anything larger.
- Use `/clear` when you switch tasks.
- Put standing project instructions in `CLAUDE.md` and commit it.

::::::::::::::::::::::::::::::::::::::::::::::::
