---
title: 'Working with the agent'
teaching: 20
exercises: 20
---

:::::::::::::::::::::::::::::::::::::: questions

- How do I ask the agent to change my files?
- How do I review, accept, or reject the changes it proposes?
- How do I record the agent's work in git?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Follow the commit, prompt, review, verify, commit cycle.
- Accept or reject individual changes proposed by the agent.
- Check the agent's work instead of trusting it.
- Write commit messages that record what the agent did.

::::::::::::::::::::::::::::::::::::::::::::::::

## The working cycle

Every task in this episode follows the same five steps:

1. **Commit**: make sure the Source Control view shows no uncommitted changes.
2. **Prompt**: ask for one clear, small change.
3. **Review**: read each proposed change in the diff and accept or reject it.
4. **Verify**: check the result yourself.
5. **Commit**: save the agent's work with a message that says it came from the agent.

## Task 1: fix the species names

Check that everything is committed, then ask:

```text
In observations.csv, make the species names consistent. Fix misspellings and
use the same capitalisation everywhere, and do not change anything else.
```

In **Manual** mode, Claude shows a side-by-side **diff** of each change it wants to make
*before* it saves anything, and asks **"Make this edit to observations.csv?"** in the panel.
You can answer:

- **Yes**: make this one edit,
- **Yes, allow all edits and deletes this session**: stop asking (avoid this while you are learning),
- **No**: don't make the edit,
- or type into **Tell Claude what to do instead** to reject the edit and explain what was wrong.

![Claude proposes an edit. The diff (blue) shows exactly what would change; the panel (orange) asks for your decision.](fig/claude-proposed-edit.png){alt='Screenshot of VS Code with a diff of observations.csv. Line 7 is outlined in blue: on the left "blue jay" is highlighted in red and on the right "Blue Jay" in green, with the note "Claude, 1 line changed". In the Claude Code panel on the right, a box outlined in orange asks "Make this edit to observations.csv?" with the options Yes; Yes, allow all edits and deletes this session; No; and a field "Tell Claude what to do instead".'}

Read every red and green line. Did it only touch species names, as you asked? If so, choose **Yes**.
If it changed something else, reject the change and tell Claude what was wrong.
Claude may propose several edits one after another; check each one.

When it has finished, Claude summarises what it did. Compare the summary with the diffs you approved.

![Claude's summary after the three approved edits.](fig/claude-edit-summary.png){alt='Screenshot of the Claude Code panel showing a table of three changes: line 7 "blue jay" to "Blue Jay", line 12 "American Robbin" to "American Robin", and line 20 "Red winged Blackbird" to "Red-winged Blackbird". Claude adds that it did not touch anything else, including the lowercase "north pond" site name and the date formats, and that it has not committed the change.'}

Then **verify**: open the Source Control view and click `observations.csv` to see the full diff
against your last commit. Finally, commit it with a message such as:

```text
Standardise species names (edited by Claude Code, reviewed by me)
```

::::::::::::::::::::::::::::::::::::: callout

### One task, one commit

Keeping each agent task in its own commit means you can later see *exactly* what each request
changed, and undo one task without undoing the others.

::::::::::::::::::::::::::::::::::::::::::::::::

## Task 2: dates and site names

::::::::::::::::::::::::::::::::::::: challenge

## Consistent dates

Following the five-step cycle, ask Claude to convert all dates in `observations.csv` to the
`YYYY-MM-DD` format and to fix the capitalisation of site names.

How can you check that *no dates were changed to the wrong day*?

:::::::::::::::::::::::: solution

A possible prompt:

```text
In observations.csv, change every date to YYYY-MM-DD format
(for example 2026-04-03) and make the site names consistently capitalised.
```

To verify, compare a few converted dates with the originals in the diff:
`04/03/2026` should become `2026-04-03` and `April 16 2026` should become `2026-04-16`.
Note that `04/03/2026` is ambiguous: it could be 4 March or 3 April. The surrounding rows
and `notes.md` ("apr 3 oak woods") show it means 3 April. Did the agent get it right?
Did it tell you about the ambiguity?

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

## Task 3: problems that need a human

Some of the problems in the data cannot be fixed just by reading the CSV file:

- the blank count for Canada Goose,
- the count written as `two`,
- the negative count `-3`,
- the duplicated Mallard row.

::::::::::::::::::::::::::::::::::::: challenge

## Let the agent ask

Ask Claude:

```text
Look at the remaining problems in observations.csv, using notes.md for context.
For each one, suggest a fix and explain your reasoning, but don't edit anything yet.
```

Which suggestions do you agree with? Which ones need *your* decision?

:::::::::::::::::::::::: solution

`notes.md` supports some fixes: the duplicate Mallard row was "entered twice", and `two` is
"robin count in words", so it should be `2`. The geese were "too far to count", so the blank
is real missing data and should stay blank (or become `NA`), **not** be filled in with a guess.
For `-3` the notes say "maybe 3? 8?", so the data can't tell us the right value. That is a
decision for the researcher, not the agent. Watch out if the agent confidently picks one!

Once you have decided, tell Claude what to do (for example, "remove the duplicate row,
change two to 2, leave the blank, and set the -3 count to NA"), review the diff, and commit.

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

## Task 4: make something new

Agents are also good at producing first drafts. Make sure your work is committed, then try:

```text
Create a file summary.html that shows a table of the total count of each species
at each site, plus a short paragraph describing the survey. Use only
observations.csv and notes.md as sources.
```

Open `summary.html` in your web browser (right-click it in the Explorer and choose
**Reveal in Finder** / **Reveal in File Explorer**, then double-click it).

::::::::::::::::::::::::::::::::::::: challenge

## Check the totals

Choose two numbers in the summary table and check them against `observations.csv` yourself.
Are they correct? Did the paragraph say anything that isn't in the files?

:::::::::::::::::::::::: solution

For example, the Mallard total at North Pond should be 12 + 15 + 9 = **36** once the duplicate
row has been removed (51 if it hasn't). Agents sometimes add up wrongly, or add "facts" to the
description that are not in your files (for example, inventing the weather or the name of the
park). If you find a mistake, tell Claude about it, review the fix, and only commit when you're
happy with the result.

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: instructor

Agent output is not the same every time, so learners' results will differ from yours and
from each other. That is a useful teaching moment, not a problem: ask learners to compare
results and discuss why verification matters. If you are live-coding, narrate your
reviewing ("I'm checking it only touched the species column...") as much as your prompting.

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints

- Follow the cycle: commit, prompt, review, verify, commit.
- Read every proposed diff; reject changes you didn't ask for.
- Verify results yourself; agents can miscount or invent details.
- Ask the agent to explain or suggest before letting it edit when a judgement call is involved.
- Commit each agent task separately, with a message that records the agent's role.

::::::::::::::::::::::::::::::::::::::::::::::::
