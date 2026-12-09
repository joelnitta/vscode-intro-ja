---
title: 'Setting up Claude Code'
teaching: 15
exercises: 10
---

:::::::::::::::::::::::::::::::::::::: questions

- How do I install the Claude Code extension and connect it to an API key?
- How do I ask the agent something, and how do I control what it is allowed to do?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Install the Claude Code extension in VS Code.
- Configure Claude Code to use the API key provided by the instructor, without putting the key in the project.
- Open the Claude Code panel and send a first, read-only prompt.
- Explain what the permission modes do and choose a safe one.

::::::::::::::::::::::::::::::::::::::::::::::::

## Install the extension

1. Click the **Extensions** icon in the Activity Bar (four squares).
2. Search for **Claude Code**.
3. Check that the publisher is **Anthropic** (the extension ID is `anthropic.claude-code`), then click **Install**.

![Searching for "claude code" finds many extensions. The official one is published by Anthropic.](fig/extensions-claude-code.png){alt='Screenshot of the Extensions Marketplace search results for "claude code". The first result, "Claude Code for VS Code" by Anthropic with a verified badge, is outlined in green. Below it are several similar-looking extensions from other publishers, such as "Chat for Claude Code", "Claude Code Assistant" and "Claude Code YOLO".'}

::::::::::::::::::::::::::::::::::::: caution

### Only install extensions you trust

Extensions run on your computer with the same access as VS Code itself. Anyone can publish
one, and some copy the names of popular ones. Always check the publisher before you install.

::::::::::::::::::::::::::::::::::::::::::::::::

## Connect Claude Code to the API key

Claude Code can sign in with a personal Claude account, but in this workshop we use an
**API key** from your instructor instead. An API key is a long secret string beginning with
`sk-ant-`. Anyone who has it can spend money on the account it belongs to, so **treat it like a
password**.

We store the key in a Claude Code settings file **in your home folder**, *not* in the project
folder. That way it can never be accidentally committed to git or shared with your project.

1. In VS Code, choose **File > Open File...** and go to your home folder.
   Open the hidden folder `.claude` (create it if it doesn't exist) and create a file
   called `settings.json` in it.

   - macOS/Linux: `~/.claude/settings.json`
   - Windows: `C:\Users\<your-user-name>\.claude\settings.json`

2. Paste in the following, replacing the placeholder with the key from your instructor:

   ```json
   {
     "apiKeyHelper": "echo sk-ant-PASTE-YOUR-WORKSHOP-KEY-HERE"
   }
   ```

   `apiKeyHelper` is a command that Claude Code runs whenever it needs the key. Here the command
   is simply `echo`, which prints the key. Keep the space between `echo` and the key, and the
   double quotes around the whole command.

3. Save the file, and then quit and restart VS Code so that Claude Code picks up the setting.

::::::::::::::::::::::::::::::::::::: callout

### Hidden folders

Folders whose names start with a dot, like `.claude`, are hidden by default.
In the macOS file dialog press <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>.</kbd> to show them.
In Windows File Explorer, choose **View > Show > Hidden items**.
If the folder doesn't exist yet, you can create it in the VS Code terminal with `mkdir ~/.claude`.

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: instructor

These details change between extension versions. **Test the whole flow with the current extension
before the workshop.**

- Use `apiKeyHelper`, **not** `"env": {"ANTHROPIC_API_KEY": "..."}`. In testing with extension
  2.1.339, the panel ignored a key set through `env`: Claude Code wants that kind of key approved
  first, but the panel never asks, so learners just see "Not logged in · Please run /login".
  `apiKeyHelper` needs no approval.
- If the panel shows a sign-in screen or "Not logged in", check `settings.json` for typos (it must be
  valid JSON, with `echo` followed by a space and the key), save it, and run
  **Developer: Reload Window**.
- A wrong or revoked key isn't reported straight away: Claude shows "Retrying in …" for a couple of
  minutes before giving up with an error.
- On the sign-in screen, the **"Anthropic Console"** option is a *browser* sign-in to an Anthropic
  Console account. It is **not** the way to use a shared workshop key.

::::::::::::::::::::::::::::::::::::::::::::::::

## Open the Claude Code panel

Open the Claude Code panel in one of these ways:

- click the **Spark** icon (✱) in the Activity Bar, or in the top-right corner of the editor when a file is open,
- or open the Command Palette and run **Claude Code: Open in Side Bar**.

At the bottom of the panel is the **prompt box** where you type requests. Claude Code works
inside your **workspace folder** (`field-notes`).

### Trust the folder

The first time you use Claude Code in a folder, it asks whether you trust that folder.
Settings files inside a project can make Claude Code run programs, so it only starts once you
say yes. This is our own sample project, so click **Trust folder**. (Notice that the
highlighted default button is **Don't trust**: read dialogs like this before pressing
<kbd>Enter</kbd>.)

![Claude Code asks whether to trust the folder before starting.](fig/claude-trust-folder.png){alt='Screenshot of a dialog titled "Trust this folder in Claude Code?" showing the path to the field-notes folder. It explains that the folder settings can run programs on your computer. The buttons are Cancel, Trust folder, and a highlighted Don’t trust.'}

### Switch to Manual mode

Claude Code has several **permission modes** that control how much it may do without asking you.
Newer versions start in **Auto** mode, where Claude decides for itself which actions are safe.
While you are learning, you want to see every change *before* it happens, so switch to
**Manual**:

1. Click the mode button at the bottom right of the prompt box (it shows a ⚡ in Auto mode).
2. Choose **Manual**. The button changes to a ✋.

![The mode menu. Choose Manual while you are learning.](fig/claude-mode-menu.png){alt='Screenshot of the Claude Code panel. A notice says "Auto mode is now Claude Code’s default permission mode." Below it, a Mode menu lists Manual (asks before edits and most commands, outlined in green), Accept edits, Plan, and Auto (currently ticked). The mode button at the bottom right of the prompt box is outlined in orange.'}

## Your first prompt

Start with something that only *reads*. Type this and press <kbd>Enter</kbd>:

```text
What files are in this folder, and what do you think this project is about?
```

Claude will look at the files (you will see it reporting what it reads) and give you a summary.
Nothing has been changed: check the Source Control view, which should still show no changes.

![The end of Claude's answer. It has spotted problems in the data and suggests what to do next.](fig/claude-first-answer.png){alt='Screenshot of the Claude Code panel. The prompt "What files are in this folder, and what do you think this project is about?" is at the top. The end of the answer lists problems such as an unreliable count of -3 for Red-winged Blackbird, notes that the right value is unknown and someone should ask MS rather than guess, and offers to clean the CSV next.'}

::::::::::::::::::::::::::::::::::::: callout

### The open file and your selection are shared

Claude Code automatically sees **which file you have open** and **any text you have selected**.
That is handy ("explain the selected lines"), but remember it when a file contains something
you don't want to send.

::::::::::::::::::::::::::::::::::::::::::::::::

## Permission modes: how much freedom does the agent get?

Before Claude edits a file or runs a command, it may need your **permission**. The current
**mode** is shown by the button at the bottom right of the prompt box; click it (or press
<kbd>Shift</kbd>+<kbd>Tab</kbd> in the prompt box) to change modes. The modes are:

| Mode | What it does | When to use |
|---|---|---|
| **Manual** (✋) | Asks you before editing files and before most commands | **Use this today.** You see every change before it happens |
| **Plan** | Only investigates and proposes a plan; makes no changes until you approve | Before larger tasks |
| **Accept edits** | Edits and deletes files in your workspace without asking | Once you are experienced and your work is committed |
| **Auto** (⚡) | Claude judges which actions are lower-risk and runs them, blocks the rest, and rarely asks | Experienced users. This is the default in newer versions |

::::::::::::::::::::::::::::::::::::: callout

### Always start in Manual mode

To make every new conversation start in Manual mode, open VS Code's Settings
(<kbd>Ctrl</kbd>/<kbd>Cmd</kbd>+<kbd>,</kbd>), search for **Claude Code initial permission mode**,
and choose `manual`.

::::::::::::::::::::::::::::::::::::::::::::::::

When Claude wants to run a command, it shows you the exact command and asks you to allow it.
**Read the command before you click allow.** If you don't understand it, choose to deny it and ask
Claude what it would do.

::::::::::::::::::::::::::::::::::::: challenge

## Ask, don't change

Use read-only prompts to answer the following. Compare Claude's answers with what you found
yourself in the earlier episode.

1. How many observations are there for each site?
2. What problems can you find in `observations.csv`? Please don't change anything.

Did Claude find everything on your list? Did it find anything you missed? Did it get anything wrong?

:::::::::::::::::::::::: solution

Answers will vary, since the agent doesn't give exactly the same response every time. There are
25 data rows: North Pond 10 (one of them written `north pond`), Oak Woods 9, Meadow 6.
Claude usually finds the inconsistent dates, misspellings, duplicate row, blank count, `two`, and `-3`.
Check its counts against the file: agents sometimes miscount, especially if they "eyeball"
the file instead of running a command to count.

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge

## What does it cost?

Type `/usage` in the prompt box. What does it show for your session so far?

:::::::::::::::::::::::: solution

When you use an API key, `/usage` shows the cost and number of tokens used in the
current session. Longer conversations and bigger files cost more, because more text is sent
with every request. Starting a fresh conversation with `/clear` when you switch tasks keeps
costs (and confusion) down.

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints

- Install Claude Code from the Extensions view; check the publisher is Anthropic.
- Store the API key in `~/.claude/settings.json`, never inside a project folder.
- Open the panel with the Spark icon and start with read-only questions.
- Claude sees the open file and your selected text.
- Use Manual mode while learning, and read every command before allowing it.

::::::::::::::::::::::::::::::::::::::::::::::::
