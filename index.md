---
site: sandpaper::sandpaper_site
---

AI **agents** can do more than chat: they can read the files in your project, edit them, and run
commands for you. Used well, they save a lot of time. Used carelessly, they can quietly put
mistakes into your work.

This lesson introduces novice coders to working with an AI agent,
[Claude Code](https://code.claude.com/docs), inside the free code editor
[Visual Studio Code](https://code.visualstudio.com/) (VS Code). Learners work on a small,
messy, real-world-style project (bird survey data and field notes) and learn a safe working cycle:

> **commit → prompt → review → verify → commit**

A recurring theme is **version control with git**. When an agent can change many files in
seconds, git is what lets you see exactly *who changed what*, and undo it when things go wrong.

No programming language is needed: all the examples use plain text, Markdown, CSV, and HTML files.

:::::::::::::::::::::::::::::::::::::::::: prereq

## Prerequisites

- You can use a computer to create folders, download and unzip files, and install software.
- No previous experience with programming, VS Code, git, or AI tools is needed.
- Your instructor will provide an API key for Claude during the workshop.

::::::::::::::::::::::::::::::::::::::::::::::::::

The lesson takes about **3 hours 20 minutes** including exercises, so with a short break it fits a half-day workshop.
An optional bonus episode shows how to run the project, and the agent, in a **dev container**.
Please follow the [setup instructions](learners/setup.md) before the workshop.
