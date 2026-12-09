---
title: 'What is an AI agent?'
teaching: 10
exercises: 5
---

:::::::::::::::::::::::::::::::::::::: questions

- What is the difference between an AI chatbot and an AI agent?
- Why would I use an AI agent inside a code editor?
- What are AI agents good at, and what are they bad at?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Describe how an AI agent differs from a chat interface.
- List tasks that an AI agent can help with and tasks where it needs close supervision.
- Explain why the person using the agent is still responsible for the result.

::::::::::::::::::::::::::::::::::::::::::::::::

## From chatting to acting

You may already have used an AI **chatbot** such as the Claude or ChatGPT website.
You type a question, it types an answer, and if the answer includes some code or text you
want to use, *you* copy it, paste it into a file, save it, and run it.

An AI **agent** goes one step further. Instead of only *talking* about your files,
it can *work with* them:

- it can **read** the files in your project folder,
- it can **create and edit** files,
- it can **run commands** (for example, to count lines in a file or check that a web page builds),
- and it can **look at the results** of what it did and try again.

In this lesson we use **Claude Code**, an agent made by Anthropic, inside the free code editor
**Visual Studio Code** (VS Code). You describe what you want in plain language, and the agent
proposes changes to your files. You decide whether to accept them.

::::::::::::::::::::::::::::::::::::: callout

### Chatbot vs. agent

| | Chatbot (web chat) | Agent (Claude Code) |
|---|---|---|
| Sees your files | Only what you paste in | Can open any file in the project folder |
| Changes your files | No, you copy and paste | Yes, after you approve |
| Runs commands | No | Yes, after you approve |
| Checks its own work | Only if you tell it the result | Can run a command and read the output |

::::::::::::::::::::::::::::::::::::::::::::::::

## Why use an agent inside an editor?

An editor like VS Code shows you your whole project: the files, what is inside them, and
(as we will see) exactly what changed. That matters because an agent can change many
files quickly. The editor is where you **watch** and **check** what the agent is doing.

## What agents are good at, and not so good at

Agents are often good at:

- explaining what an unfamiliar file or project does,
- repetitive edits (renaming, reformatting, fixing the same problem in many places),
- writing a first draft of a document, script, or web page,
- finding likely causes of an error message.

Agents need close supervision when:

- the task needs facts that are not in your files (they may **make things up** with full confidence),
- the "right" answer depends on knowledge only you have (for example, what a smudged field note really said),
- the change is large or touches many files at once,
- the task involves private data, passwords, or deleting things.

::::::::::::::::::::::::::::::::::::: callout

### You are still the author

The agent is a fast, tireless assistant, but it does not understand *why* your project
exists. If it puts a mistake into your data or report, the mistake is still yours.
Throughout this lesson we will practise three habits:

1. **Save a checkpoint** (a git commit) before asking the agent to change anything.
2. **Review every change** the agent proposes.
3. **Verify the result** yourself before you rely on it.

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: callout

### Using an agent costs money

Every request you send to Claude is processed on Anthropic's servers and is billed by the amount
of text (measured in **tokens**) going in and out. In this workshop your instructor provides an
**API key** that pays for this. Please use it only for the lesson exercises.

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge

## Good job for an agent?

For each task, decide whether it is a good job to hand to an agent, a job for an agent
*with careful checking*, or a job you should do yourself. Discuss with your neighbour.

1. Turning a list of 200 dates written in different formats into one consistent format.
2. Deciding whether an outlier in your data is a real observation or a typo.
3. Writing a first draft of a README that explains what files are in a folder.
4. Deleting "all the files we don't need any more" from a project.

:::::::::::::::::::::::: solution

There is room for discussion, but a reasonable answer is:

1. **Good job for an agent**, but spot-check a few dates afterwards.
2. **Do it yourself.** The agent can point out the outlier, but only you (or your field notes) know what really happened.
3. **Good job for an agent, with checking.** It can see the files, but it may guess wrongly about what they are for.
4. **Careful!** Deleting is hard to undo, and "don't need" is your judgement, not the agent's. At the very least, make sure you have a backup (a git commit) first.

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints

- A chatbot only talks; an agent can read files, edit files, and run commands on your computer.
- Claude Code is an AI agent that works inside the VS Code editor.
- Agents are fast at routine work but can make confident mistakes.
- You are responsible for everything the agent changes: checkpoint, review, verify.

::::::::::::::::::::::::::::::::::::::::::::::::
