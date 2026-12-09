---
title: 'A tour of VS Code'
teaching: 15
exercises: 10
---

:::::::::::::::::::::::::::::::::::::: questions

- What is VS Code and how is it organised?
- How do I open a project folder, edit files, and use the terminal?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Open a project folder in VS Code.
- Identify the Activity Bar, Side Bar, editor, Panel, and Status Bar.
- Edit and save a file, and preview a Markdown file.
- Open the integrated terminal and the Command Palette.

::::::::::::::::::::::::::::::::::::::::::::::::

## What is VS Code?

**Visual Studio Code** (VS Code) is a free text editor made by Microsoft. It is a *code* editor
because it has many features that help with programming, but it is just as useful for plain text,
Markdown, data files like CSV, and web pages. It can be extended with **extensions**, and in the
next episodes we will add one: the Claude Code agent.

## Opening a project folder

VS Code works best when you open a whole **folder** rather than single files. That folder is
called your **workspace**, and it is also the area the AI agent will be allowed to work in.

1. Make sure you have downloaded and unzipped `field-notes.zip` as described in the [Setup](../learners/setup.md) instructions.
2. In VS Code, choose **File > Open Folder...** (on macOS, **File > Open...**).
3. Select the `field-notes` folder and click **Open** (or **Select Folder**).
4. If VS Code asks *"Do you trust the authors of the files in this folder?"*, click **Yes, I trust the authors**. These are our own files.

::::::::::::::::::::::::::::::::::::: callout

### Workspace trust

VS Code asks about trust because some files in a project can tell tools to run code.
Only trust folders whose contents you know. The same idea applies to AI agents: only give
them access to folders you are happy for them to read and change.

::::::::::::::::::::::::::::::::::::::::::::::::

## The parts of the window

![The main parts of the VS Code window.](fig/vscode-window.png){alt='Screenshot of VS Code with the field-notes folder open. Coloured boxes label five areas: the Activity Bar, a narrow column of icons on the far left; the Side Bar, showing the Explorer file list; the Editor, showing README.md; the Panel below the editor, showing the Terminal; and the Status Bar along the bottom edge.'}

- **Activity Bar** (the narrow strip of icons on the far left): switches what the Side Bar shows.
  The ones we use today are **Explorer** (files), **Search**, **Source Control** (git), and **Extensions**.
- **Side Bar**: next to the Activity Bar. With Explorer selected, it lists the files in your workspace.
- **Editor**: the big area in the middle, where files open in **tabs**.
- **Panel**: below the editor. It holds the **Terminal**, among other things. Toggle it with
  **View > Terminal**.
- **Status Bar**: the strip at the bottom. It shows information such as the current git branch.

## Editing a file

Click `README.md` in the Explorer to open it. Add a line describing the project, for example:

```markdown
Bird counts from the spring survey at three sites: North Pond, Oak Woods, and Meadow.
```

A white dot appears on the tab: the file has **unsaved changes**. Save with
<kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) or <kbd>Cmd</kbd>+<kbd>S</kbd> (macOS).

::::::::::::::::::::::::::::::::::::: callout

### Auto Save

You can turn on **File > Auto Save** so you never forget to save. We recommend leaving it
**off** for this lesson, so you always know when a file has changed.

::::::::::::::::::::::::::::::::::::::::::::::::

## Previewing Markdown

Markdown files are plain text with simple formatting marks (`#` for headings, `-` for lists).
To see how a Markdown file will look, open it and click the **Open Preview to the Side** icon
in the top-right corner of the editor, or press <kbd>Ctrl</kbd>+<kbd>K</kbd> then <kbd>V</kbd>
(<kbd>Cmd</kbd>+<kbd>K</kbd> then <kbd>V</kbd> on macOS).

![A Markdown file (left) and its preview (right).](fig/markdown-preview.png){alt='Screenshot of VS Code with README.md open twice, side by side. On the left is the plain text, starting with "# Field notes". On the right is the preview tab, where the same text appears as a large formatted heading "Field notes" followed by a paragraph.'}

## The Command Palette

Almost everything VS Code can do is available from the **Command Palette**. Open it with
<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> (<kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> on macOS)
and start typing what you want, for example `preview` or `terminal`. If you forget a menu location
or shortcut, the Command Palette is the place to look.

![Searching the Command Palette for "word wrap". The keyboard shortcut is shown on the right.](fig/command-palette.png){alt='Screenshot of the Command Palette open at the top of the VS Code window with the text "word wrap" typed in. The first result, "View: Toggle Word Wrap", is highlighted and shows its keyboard shortcut, Option+Z.'}

::::::::::::::::::::::::::::::::::::: callout

### The Command Palette depends on where you are

The Command Palette only lists commands that make sense for the part of the window that is
currently active. For example, **View: Toggle Word Wrap** only appears when a text file is
active in the editor, not when a Markdown preview is. If you can't find a command,
click inside the file you want to work on and try again.

::::::::::::::::::::::::::::::::::::::::::::::::

## The integrated terminal

VS Code has a **terminal** built in, already opened in your workspace folder. Open it with
**View > Terminal** (or <kbd>Ctrl</kbd>+<kbd>`</kbd>). You do not need to know any terminal commands
for this lesson, but the agent will sometimes run commands, and it helps to know where they run.

Try this command, which lists the files in the folder:

```bash
ls
```

```output
README.md  notes.md  observations.csv
```

::::::::::::::::::::::::::::::::::::: challenge

## Find your way around

1. Open `observations.csv`. How many columns does it have, and what are they called?
2. Use the **Search** view (magnifying glass in the Activity Bar) to find every line that mentions `Mallard`. How many are there?
3. Use the Command Palette to find the command that toggles **Word Wrap**. What is its keyboard shortcut on your computer?

:::::::::::::::::::::::: solution

1. Five columns: `date`, `site`, `species`, `count`, `observer`.
2. Search finds `Mallard` on 4 lines in `observations.csv` (and a mention of "mallards" in `notes.md`, because search ignores upper/lower case by default).
3. Search the Command Palette for `word wrap` and find **View: Toggle Word Wrap**. The shortcut is shown on the right (usually <kbd>Alt</kbd>+<kbd>Z</kbd>, or <kbd>Option</kbd>+<kbd>Z</kbd> on macOS). If the command doesn't appear, click inside `observations.csv` first: it is only listed when a text file is active.

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge

## What's wrong with this data?

Look through `observations.csv` and `notes.md` yourself for two minutes.
Write down any problems you can spot in the data. We will compare your list with
the agent's later.

:::::::::::::::::::::::: solution

Some of the problems (there are more):

- dates in three different formats,
- the same species spelled differently (`blue jay`, `American Robbin`, `Red winged Blackbird`),
- a site name in lower case (`north pond`),
- a duplicated row (Mallard on 2026-04-09),
- a blank count, a count written as a word (`two`), and a negative count (`-3`).

Keep your list. In a later episode you will see whether the agent finds the same things.

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints

- Open a whole folder in VS Code; that folder is your workspace.
- The Activity Bar switches between Explorer, Search, Source Control, and Extensions.
- Unsaved files show a dot on their tab; save with Ctrl/Cmd+S.
- The Command Palette (Ctrl/Cmd+Shift+P) finds any command.
- The integrated terminal runs commands inside your workspace folder.

::::::::::::::::::::::::::::::::::::::::::::::::
