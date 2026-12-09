---
title: 'Reference'
---

## Glossary

Activity Bar
:   The strip of icons on the far left of the VS Code window, used to switch between views such as Explorer and Source Control.

Agent (AI agent)
:   An AI system that can take actions, such as reading and editing files or running commands, rather than only replying with text.

API key
:   A secret string that identifies who pays for requests to an AI service. Treat it like a password.

Checkpoint
:   A snapshot Claude Code keeps of the files it edits, so you can rewind them. Not a replacement for git.

`CLAUDE.md`
:   A file in your project with standing instructions that Claude Code reads at the start of every conversation.

Command Palette
:   The VS Code search box for commands (Ctrl/Cmd+Shift+P).

Commit
:   A snapshot of your project saved in git, with a message, an author, and a time.

Container
:   An isolated environment, like a lightweight separate computer, with its own operating system and programs. A running copy of an image.

Context
:   Everything the model sees when answering: your prompt, the conversation so far, files it has read, and project instructions.

Dev container
:   A container that VS Code opens your project in, defined by files in the project's `.devcontainer` folder.

Diff
:   A view of the differences between two versions of a file: removed lines in red, added lines in green.

Discard Changes
:   Return a file to how it was at the last commit, throwing away uncommitted changes.

`Dockerfile`
:   A text file with the recipe for building a container image: the starting image and the programs to install.

Hallucination
:   A confident statement from an AI that is false or not supported by its sources.

Image (container image)
:   A saved, ready-made environment built from a `Dockerfile`, from which containers are started.

Permission mode
:   The setting that controls whether Claude Code must ask before editing files or running commands.

Plan mode
:   A permission mode in which Claude investigates and proposes a plan without changing anything.

Prompt
:   The instructions or question you give to the AI.

Repository
:   A folder whose history is tracked by git.

Revert
:   Undo a commit by making a new commit with the opposite changes, which keeps the history.

Stage
:   Choose which changes will go into the next commit.

Token
:   The unit of text AI models read and write (roughly three-quarters of a word). Usage is billed per token.

Workspace
:   The folder opened in VS Code. Claude Code works inside it.

## Quick reference: the working cycle

1. **Commit**: start from a clean state.
2. **Prompt**: one clear, small task, with a goal, context, constraints, and a way to check.
3. **Review**: read every proposed diff; accept or reject.
4. **Verify**: check the result yourself.
5. **Commit**: with a message recording that the agent did it.

## Useful commands in the Claude Code prompt box

| Command | What it does |
|---|---|
| `@filename` | Refer to a specific file |
| `/clear` | Start a fresh conversation |
| `/plan` | Switch to Plan mode |
| `/rewind` | Restore files and/or conversation to an earlier point |
| `/usage` | Show tokens and cost for this session |
| `/config` | Claude Code settings |
