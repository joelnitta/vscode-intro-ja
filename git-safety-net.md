---
title: 'Git: your safety net'
teaching: 20
exercises: 15
---

:::::::::::::::::::::::::::::::::::::: questions

- Why is version control especially important when working with an AI agent?
- How do I save a snapshot of my project and see what changed?
- How do I undo changes I don't want?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Explain how git records who changed what, and why that matters with AI.
- Turn a folder into a git repository from VS Code.
- Stage and commit changes using the Source Control view.
- View a diff and discard unwanted changes.

::::::::::::::::::::::::::::::::::::::::::::::::

## Why git, and why now?

**Git** is a version control system: it keeps a history of snapshots of your project.
Each snapshot is called a **commit**, and each commit records:

- **what** changed (which lines in which files),
- **who** made the change,
- **when**, and
- **why** (a short message written by whoever made the commit).

Git is useful for any project, but it becomes **essential** once an AI agent is involved:

- **An agent can change many files in seconds.** Without git it is hard to see exactly what it changed.
- **You need to know who did what.** Months from now, you will want to know whether *you* typed
  a number or the agent changed it. Commit messages (and separate commits for your work and the
  agent's work) record that.
- **Agents make mistakes.** With git, any change can be undone, back to any earlier snapshot.

Think of a commit as a **save point** in a video game: before you try something risky
(like letting an agent edit your data), you save, so that you can always go back.

::::::::::::::::::::::::::::::::::::: callout

### The golden rule

**Commit before every agent task.** If your project is committed, the worst an agent can do
to it is a short trip back to your last commit.

::::::::::::::::::::::::::::::::::::::::::::::::

In this lesson we use git through VS Code's **Source Control** view, so you don't need to type
any git commands. (VS Code runs the git commands for you behind the scenes.)

## Tell git who you are

Git attaches your name and email to every commit. You need to set them once per computer.
Open the terminal in VS Code (**View > Terminal**) and run these two commands, with your own name
and email:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

::::::::::::::::::::::::::::::::::::: instructor

Some learners will already have git configured. Ask them to check with
`git config --global --list`. A missing identity is the most common reason the first commit
fails in VS Code with an error like *"Make sure you configure your user.name and user.email"*.

::::::::::::::::::::::::::::::::::::::::::::::::

## Make the folder a repository

1. Click the **Source Control** icon in the Activity Bar (it looks like a branching line).
2. Click **Initialize Repository**.

![The Source Control view in a folder that is not yet a git repository.](fig/scm-initialize.png){alt='Screenshot of the VS Code Source Control view. It says the folder does not have a Git repository and shows a blue Initialize Repository button, outlined in orange, and a Publish to GitHub button below it.'}

Your `field-notes` folder is now a **git repository**. The Source Control view lists every file
under **Changes** with a **U** next to it: these are *untracked* files that git has never saved.

![After initializing, every file is listed as untracked (U).](fig/scm-untracked.png){alt='Screenshot of the Source Control view after initializing the repository. A commit message box and Commit button are at the top. Under Changes, notes.md, observations.csv and README.md are each marked with a green U, labelled "U = untracked".'}

## Your first commit

A commit happens in two steps:

1. **Stage** the changes you want to include. Hover over **Changes** and click the **+**
   (Stage All Changes). The files move to **Staged Changes**.
2. **Commit** them. Type a message in the box at the top, such as
   `Add original field data`, and click **Commit**.

![Staged files are marked A (added). Write a message, then click Commit.](fig/scm-commit.png){alt='Screenshot of the Source Control view with three files under Staged Changes, each marked A. The message box containing "Add original field data" is outlined in blue and labelled "1. Write a message"; the Commit button is outlined in green and labelled "2. Click Commit".'}

The list of changes is now empty: everything in the folder is saved in git.

::::::::::::::::::::::::::::::::::::: callout

### Forgot to stage?

If you click **Commit** when nothing is staged, VS Code asks whether to stage all your changes
and commit them directly. Answering **Yes** is fine when you want to commit everything that changed.

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: callout

### Write messages for your future self

A good commit message says *what* changed and, if it isn't obvious, *why*.
`Fix typos in species names` is far more useful than `update`.
When the agent made the change, say so, for example
`Standardise date format (done by Claude, checked by me)`.

::::::::::::::::::::::::::::::::::::::::::::::::

## Seeing what changed: the diff

Open `README.md`, change the description to
`Bird counts from the spring 2026 survey at North Pond, Oak Woods, and Meadow.`
and add a new line `Survey leads: AK, JT, MS.`, then save.

Back in Source Control, `README.md` appears under **Changes** with an **M** (modified).
Click it. VS Code opens a **diff** view: the old version on the left, the new version on the
right, with removed lines in red and added lines in green.

![A diff of README.md: the last commit on the left, your current version on the right.](fig/diff-view.png){alt='Screenshot of a side-by-side diff of README.md. On the left, the line "Bird counts from the spring survey." is highlighted in red. On the right, the new lines "Bird counts from the spring 2026 survey at North Pond, Oak Woods, and Meadow." and "Survey leads: AK, JT, MS." are highlighted in green.'}

::::::::::::::::::::::::::::::::::::: callout

### Side by side or inline?

If the VS Code window is narrow, the diff may be shown **inline** instead: one column, with the
removed line in red directly above the added line in green. It's the same information. Making the
window wider switches back to side by side.

::::::::::::::::::::::::::::::::::::::::::::::::

Reading diffs is the most important skill for working with an agent. **Every time** the agent
changes something, this is where you check its work.

## Undoing changes

Suppose you don't want that change after all. In the Source Control view, hover over
`README.md` and click the **Discard Changes** arrow (↶). Confirm, and the file goes back to
how it was at the last commit.

![Buttons appear next to a changed file when you hover over it.](fig/scm-discard.png){alt='Screenshot of the Source Control view with README.md listed under Changes, marked M. Next to it are three small buttons; the curved-arrow Discard Changes button is circled in orange and the plus-sign Stage button is circled in green.'}

::::::::::::::::::::::::::::::::::::: caution

### Discarding is permanent

Discarding throws away changes that were never committed. Git cannot bring them back,
because it never saved them. That's one more reason to commit often.

::::::::::::::::::::::::::::::::::::::::::::::::

## Looking at the history

To see past commits, expand the **Graph** section at the bottom of the Source Control view (in older versions of VS Code, the **Timeline** section of the Explorer).
Each entry shows the commit message and its author (hover over it to see the time).
Clicking a commit shows which files it changed.

![The Graph section lists commits, newest first.](fig/scm-graph.png){alt='Screenshot of the Source Control view. In the Graph section at the bottom, outlined in blue, are two commits: "Describe survey sites in README" (marked main) and "Add original field data" by Aiko Learner.'}

::::::::::::::::::::::::::::::::::::: challenge

## Commit, change, compare, undo

1. Edit `notes.md`: fix `apr 2` so it reads `Apr 2`. Save the file.
2. Look at the diff in the Source Control view. Which line is red and which is green?
3. Commit the change with a helpful message.
4. Now delete the last line of `notes.md` (the `TODO` line) and save.
5. Discard that change so that the `TODO` line comes back.

:::::::::::::::::::::::: solution

2. The old line (`apr 2 - north pond...`) is red; the new line (`Apr 2 - north pond...`) is green.
3. Stage the change with **+**, type a message such as `Capitalise month in notes`, and click **Commit**.
5. Hover over `notes.md` under **Changes** and click **Discard Changes**. The `TODO` line returns,
   because it was part of the last commit.

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge

## Who did what?

Your colleague shows you a results table and says: "The agent cleaned the data last week,
and I fixed a couple of things by hand afterwards." One of the numbers looks wrong.
How would a git history with good commit messages help you find out where it came from?

:::::::::::::::::::::::: solution

If the agent's cleaning and your colleague's hand edits were committed **separately**, with
messages saying who did each, you can open the commit that changed that number and see whether
it came from the agent or from a person. Without separate commits all you know is that
*something* changed it.

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints

- Git records what changed, who changed it, when, and why.
- With an AI agent, git is your record of who did what and your undo button.
- Commit before every agent task, and commit the agent's work separately from your own.
- Stage (+) then commit in the Source Control view.
- Click a changed file to see its diff; use Discard Changes to undo uncommitted changes.

::::::::::::::::::::::::::::::::::::::::::::::::
