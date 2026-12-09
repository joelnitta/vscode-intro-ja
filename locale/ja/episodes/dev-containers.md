---
title: 'Bonus: dev containers'
teaching: 25
exercises: 20
---

:::::::::::::::::::::::::::::::::::::: questions

- How can I give everyone on a project the same tools, without installing them on each computer?
- How can I limit what an AI agent can reach on my computer?
- What are a dev container, a container image, and a `Dockerfile`?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Explain what a dev container is and why it is useful when working with an AI agent.
- Create a dev container configuration with VS Code, and add Claude Code to it.
- Use Claude Code to write a `Dockerfile` that installs the software a project needs, and review it.
- Reopen a project in a dev container, and rebuild it after changing the `Dockerfile`.
- Describe what a dev container does and does not protect.

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: callout

### This episode is optional

This episode is not part of the half-day workshop. You can do it at the end if there is time, or
on your own afterwards. It needs **Docker**, which is not in the main setup: see
[Install Docker](#install-docker) below.

This episode only shows what you need to use containers from VS Code. For a full introduction, see
the Carpentries lesson
[Reproducible Computational Environments Using Containers](https://carpentries-incubator.github.io/docker-introduction/).

::::::::::::::::::::::::::::::::::::::::::::::::

## Why use a container?

So far, Claude Code has worked directly on your computer. That raises two problems.

1. **"It works on my computer."** Your project may need extra programs, and the right
   versions of them. Each collaborator has to install them, and each computer ends up a little
   different. The agent has the same problem: it can only use the programs installed where it runs.
2. **The agent can reach more than your project.** When the agent runs a command, it runs with
   your user account, so a mistaken command could in principle read or change files anywhere in your
   home folder.

A **container** helps with both. A container is like a lightweight, separate computer running
inside your own. It has its own operating system (usually Linux) and its own programs, and it can
only see the folders you choose to share with it.

Three words to know:

- A **`Dockerfile`** is a text file with the recipe for building a container: which operating
  system to start from and which programs to install.
- An **image** is what you get when you build a `Dockerfile`: a ready-made, saved environment.
- A **container** is a running copy of an image. You can throw it away and start a fresh one at any time.

A **dev container** ("development container") is a container that VS Code opens your project in.
The VS Code window looks the same as before, but the terminal, the extensions, and Claude Code all run
*inside* the container. The instructions for building it live in your project, in a folder called
`.devcontainer`, so they are tracked by git and shared with everyone who works on the project.

## Install Docker

To build and run containers you need a container engine. The one VS Code supports officially is
**Docker**.

- **Windows and macOS:** install [Docker Desktop](https://www.docker.com/products/docker-desktop/).
  On Windows, Docker Desktop uses WSL 2. Accept this when the installer offers it.
- **Linux:** install [Docker Engine](https://docs.docker.com/engine/install/) for your distribution.

Start Docker before you continue. Then check that it works by running this in a terminal:

```bash
docker run --rm hello-world
```

You should see a message beginning `Hello from Docker!`.

::::::::::::::::::::::::::::::::::::: callout

### Docker Desktop licences

Docker Desktop is free for personal use, education, non-commercial open-source projects, and small
businesses. Larger organisations need a paid subscription. If that applies to you, ask your IT
department which container tool to use. Alternatives such as Podman can work with dev containers,
but VS Code does not officially support them.

::::::::::::::::::::::::::::::::::::::::::::::::

Next, install the **Dev Containers** extension in VS Code. In the Extensions view, search for
**Dev Containers** and check that the publisher is **Microsoft** (the extension ID is
`ms-vscode-remote.remote-containers`).

## Start from a clean state

As always before a change, make sure that the Source Control view shows no uncommitted changes
in your `field-notes` project.

## Create the configuration

A dev container is described by a file called `devcontainer.json` in a folder called
`.devcontainer`. You don't need to write it yourself: VS Code can create it from a template.

1. Open the Command Palette and run **Dev Containers: Add Dev Container Configuration Files...**.
2. Choose **Add configuration to workspace**, so that the configuration is saved in your project
   and can be committed.
3. Type `ubuntu` and choose the **Ubuntu** template, published by `devcontainers`.
4. For the Ubuntu version, accept the default.
5. VS Code offers a long list of **features**: ready-made add-ons for the container. Don't
   choose any; click **OK**.
6. Don't choose any optional files; click **OK** again.

![Choosing the Ubuntu template.](fig/devcontainer-wizard-template.png){alt='Screenshot of the Add Dev Container Configuration Files menu with "ubuntu" typed in the search box. The result "Ubuntu, devcontainers: A simple Ubuntu container with Git and other common utilities installed" is outlined in orange.'}

::::::::::::::::::::::::::::::::::::: caution

### Features are like extensions

Anyone can publish a feature, and many have similar names: searching the list for "claude" finds
more than ten "Claude Code" features from different publishers. As with extensions, only add
features from publishers you trust.

::::::::::::::::::::::::::::::::::::::::::::::::

VS Code creates `.devcontainer/devcontainer.json` and opens it. Most of the file is comments
(lines starting with `//`) describing options you could add. The two lines that matter are:

- `"name"`: the name VS Code shows for the container (`Ubuntu`).
- `"image"`: the ready-made **image** to start from. Microsoft's `devcontainers/base` images come
  with git and an ordinary user account called `vscode`. The part after the colon is a **tag**
  that picks the version of Ubuntu.

## Add Claude Code to the container

Extensions that you installed on your computer don't automatically run inside a container, so
you need to tell VS Code to install Claude Code there too.

1. Open the Extensions view and find **Claude Code for VS Code** (you installed it in an earlier
   episode).
2. Right-click it and choose **Add to devcontainer.json**.
3. Save `devcontainer.json`.

![Right-click an extension to add it to the dev container configuration.](fig/devcontainer-add-extension.png){alt='Screenshot of the Extensions view with Claude Code for VS Code by Anthropic. Its right-click menu is open, and the item "Add to devcontainer.json" is outlined in orange. The new devcontainer.json is open in the editor beside it.'}

VS Code adds a `"customizations"` section that lists `anthropic.claude-code`. Commit the new
file, with a message such as `Add dev container configuration`.

## Install your project's software with a Dockerfile

Our project is a CSV file and some Markdown notes. A useful tool for that is
[csvkit](https://csvkit.readthedocs.io/), a set of commands for working with CSV files, such as
`csvstat` (summary statistics for each column) and `csvlook` (show a CSV file as a table).
There is no reliable ready-made feature for it, and a real research project usually needs its
own mix of software anyway. The standard way to install it is a **`Dockerfile`**: a recipe that
starts from an image and adds the programs your project needs.

This is a good job for the agent. Make sure Claude Code is in **Manual** mode and ask:

```text
Add a Dockerfile to .devcontainer that installs csvkit, and make devcontainer.json use it.
```

Claude treats files in `.devcontainer` as **sensitive**, because they control what runs on your
computer, so it asks before writing each one, even in modes that normally don't ask. Read each
proposed change before you approve it.

![Claude asks before creating the Dockerfile and warns that it is a sensitive file (orange). The proposed file is shown in the editor (blue).](fig/devcontainer-claude-dockerfile.png){alt='Screenshot of VS Code. The editor shows the proposed new Dockerfile, outlined in blue: FROM mcr.microsoft.com/devcontainers/base:resolute, a comment, and a RUN apt-get command that installs csvkit. In the Claude Code panel, outlined in orange, Claude asks "Allow write to Dockerfile?", with the warning "This is a sensitive file." and the options Yes, Yes allow all edits and deletes this session, No, and Tell Claude what to do instead.'}

![Claude then proposes to replace the "image" line in devcontainer.json with a "build" section that uses the Dockerfile (blue).](fig/devcontainer-claude-json.png){alt='Screenshot of a diff of devcontainer.json. Outlined in blue, the lines with the comment and "image": "mcr.microsoft.com/devcontainers/base:resolute" are removed, and lines with "build": { "dockerfile": "Dockerfile" } are added. The Claude Code panel, outlined in orange, asks "Make this edit to devcontainer.json?" and warns "This is a sensitive file."'}

::::::::::::::::::::::::::::::::::::: checklist

### Check before you approve

- The `Dockerfile` starts `FROM` the same image that `devcontainer.json` used.
- It installs csvkit, and nothing you didn't ask for.
- In `devcontainer.json`, only the `"image"` line (and its comment) is replaced, by a `"build"`
  section. The Claude Code extension is still listed.
- Neither file contains an API key, password, or other secret.

::::::::::::::::::::::::::::::::::::::::::::::::

The result should look like this. Comments and small details may differ.

```dockerfile
FROM mcr.microsoft.com/devcontainers/base:resolute

# Install csvkit for working with CSV data
RUN apt-get update \
    && export DEBIAN_FRONTEND=noninteractive \
    && apt-get install -y --no-install-recommends csvkit \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
```

Line by line:

- `FROM` names the image to start from: the same one the template used.
- `RUN` runs a command while the image is being built. `apt-get` is Ubuntu's package manager.
  The command updates its list of packages, installs `csvkit` without asking any questions
  (`DEBIAN_FRONTEND=noninteractive`, `-y`), and then deletes the downloaded files so that the image
  stays small. The `\` at the end of a line continues the command on the next line.

In `devcontainer.json`, the `"build"` section tells VS Code to build the image from the
`Dockerfile` in the same folder, instead of using the ready-made image directly.

::::::::::::::::::::::::::::::::::::: spoiler

### Backup: copy and paste

If Claude's version looks different from the description above, or the container doesn't build in
the next step, reject or undo the changes and use these files instead.

`.devcontainer/Dockerfile`:

```dockerfile
FROM mcr.microsoft.com/devcontainers/base:resolute

# Install csvkit for working with CSV data
RUN apt-get update \
    && export DEBIAN_FRONTEND=noninteractive \
    && apt-get install -y --no-install-recommends csvkit \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
```

`.devcontainer/devcontainer.json`:

```json
{
  "name": "Ubuntu",
  "build": {
    "dockerfile": "Dockerfile"
  },
  "customizations": {
    "vscode": {
      "extensions": ["anthropic.claude-code"]
    }
  }
}
```

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: caution

### No secrets in `.devcontainer`

The `.devcontainer` folder is part of your project and will be committed and shared, so never put
an API key or password in `Dockerfile` or `devcontainer.json`.

::::::::::::::::::::::::::::::::::::::::::::::::

Commit both files with a message that records who did what, such as
`Install csvkit with a Dockerfile (written by Claude Code, reviewed by me)`.

## Reopen the project in the container

Open the Command Palette and run **Dev Containers: Reopen in Container**. VS Code may also
offer this in a notification, since it has noticed the `.devcontainer` folder.

![VS Code notices the dev container configuration and offers to reopen the folder in a container.](fig/devcontainer-reopen.png){alt='Screenshot of VS Code with the field-notes folder open, including a .devcontainer folder. A notification at the bottom right says "Folder contains a Dev Container configuration file. Reopen folder to develop in a container", with the button Reopen in Container outlined in orange, and Don’t Show Again.'}

The first time, this takes a few minutes: Docker downloads the base image, runs the steps in your
`Dockerfile`, and VS Code installs its server and the Claude Code extension in the container.
Click **show log** in the notification if you want to watch. Next time it starts much faster, because
the image is saved. This is also the real test of the `Dockerfile`: if a step fails, the log
shows which one.

When it is ready, the indicator at the bottom-left corner of the window shows
**Dev Container: Ubuntu** (followed by the name of your Docker setup). The Explorer shows the same
files as before: the project folder on your computer is **shared** with the container, not copied,
so changes made in the container appear in your real files and in git.

Open a terminal (**View > Terminal**) and try:

```bash
whoami
csvlook observations.csv | head
```

`whoami` prints `vscode`, the user inside the container. `csvlook` works, even though you never
installed csvkit on your own computer.

![Working inside the container. The indicator (orange) shows where VS Code is connected, the terminal (blue) runs commands in the container, and Claude Code is in Manual mode (green).](fig/devcontainer-terminal.png){alt='Screenshot of VS Code connected to a dev container. The indicator at the bottom left, outlined in orange, reads "Dev Container: Ubuntu @ desktop-linux". In the terminal, outlined in blue, the command whoami prints vscode, and csvlook observations.csv shows the first rows of the data as a table. In the Claude Code panel on the right, the mode button reads Manual, outlined in green.'}

## Connect Claude Code inside the container

Claude Code inside the container can't see `~/.claude/settings.json` on your computer, so it
needs the API key once more. In the container's terminal, run:

```bash
code ~/.claude/settings.json
```

This opens a new, empty settings file *inside the container*. Paste in the same content as in
[Setting up Claude Code](claude-code-setup.md#connect-claude-code-to-the-api-key), with your
workshop key, and save. Then run **Developer: Reload Window** from the Command Palette.

![Opening Claude Code's settings file inside the container from the terminal (orange), and the line that gives it the API key (blue).](fig/devcontainer-settings.png){alt='Screenshot of VS Code. In the terminal, outlined in orange, the command code ~/.claude/settings.json has been run. The editor above shows settings.json with the line "apiKeyHelper": "echo sk-ant-PASTE-YOUR-WORKSHOP-KEY-HERE", outlined in blue.'}

Open the Claude Code panel. As before, Claude Code asks you to trust the folder. Check that it is
in **Manual** mode.

This settings file lives in the container, not in your project folder, so it can't be committed.
It is also thrown away when the container is **rebuilt**, so you will need to repeat this step
after a rebuild.

::::::::::::::::::::::::::::::::::::: challenge

## Let the agent use the new tools

Ask Claude:

```text
Use csvstat to summarise observations.csv. Which column has missing values?
Don't change any files.
```

Watch the command Claude asks to run, and read it before you allow it. Did Claude use
`csvstat`? Does its answer agree with what you know about the data?

:::::::::::::::::::::::: solution

Claude should ask to run something like `csvstat observations.csv`. csvstat reports, for each
column, the data type, whether it has missing values, and the most common values. The `count`
column has one missing value (the Canada Goose row that was "too far to count"), unless you have
already changed it in an earlier episode. csvstat also reports `count` as **text**, not numbers,
because one count is written as `two`. Because `csvstat` is a real program doing the counting,
its numbers are more trustworthy than an agent's guess from reading the file.

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

## Add a tool and rebuild

When the project needs another program, add it to the `Dockerfile` and **rebuild** the
container. Everyone else on the project gets the same program the next time they rebuild.

::::::::::::::::::::::::::::::::::::: challenge

## Add pandoc

[Pandoc](https://pandoc.org/) converts documents between formats, for example from Markdown to HTML.

1. Ask Claude to install pandoc as well, for example: `Also install pandoc in the Dockerfile.`
   Review the change before you approve it.
2. Run **Dev Containers: Rebuild Container** from the Command Palette.
3. Rebuilding makes a fresh container, so give Claude Code the API key again, as in
   [Connect Claude Code inside the container](#connect-claude-code-inside-the-container).
4. In the terminal, check that `pandoc --version` works.
5. Ask Claude to convert `notes.md` into `notes.html` with pandoc. Review the command, then open the
   result in the editor.
6. Commit the change to the `Dockerfile` with a helpful message. Should `notes.html` be
   committed too?

:::::::::::::::::::::::: solution

The `apt-get install` line should now include pandoc:

```dockerfile
    && apt-get install -y --no-install-recommends csvkit pandoc \
```

After the rebuild, `pandoc --version` prints the version number. Claude should propose a command
like `pandoc notes.md -o notes.html`.

Whether to commit `notes.html` is a judgement call: it can be regenerated from `notes.md` at any
time, so many projects leave such generated files out of git. Either way, commit the `Dockerfile`
change separately, so the history shows when and why pandoc was added.

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

## Using this for your own research

The same steps work for any project:

1. Run **Dev Containers: Add Dev Container Configuration Files...** and add Claude Code to the
   configuration.
2. Ask Claude to write a `Dockerfile` that installs what *your* project needs. Be specific about
   the software and, when it matters, the versions: for example "R 4.5 with the tidyverse and
   sf packages", or "Python 3.13 with pandas and the GDAL command-line tools".
3. Review the changes, rebuild, and check that the software works in the container's terminal.
4. Commit `.devcontainer`. Collaborators who open the project get the same environment, and so does
   the agent.

As your list of dependencies grows, the `Dockerfile` becomes a record of exactly what your analysis
needs, which also helps others reproduce your results.

## What a container does and doesn't protect

A dev container is a useful **extra** layer of safety when working with an agent, but it is not a
complete one.

| Inside the container, the agent… | |
|---|---|
| **cannot** see your home folder, your other projects, or your files outside `field-notes` | ✅ |
| **cannot** use programs on your computer that aren't installed in the container | ✅ |
| **can** still change or delete files in your project folder, because the folder is shared | ⚠️ git is still your undo button |
| **can** still use the internet | ⚠️ |
| **can** read anything else inside the container, including the API key in its settings | ⚠️ |

So keep following the working cycle (commit, prompt, review, verify, commit), and keep secrets
and restricted data out of the project and out of the container.

::::::::::::::::::::::::::::::::::::: callout

### Going further

- Anthropic publishes a
  [reference dev container for Claude Code](https://code.claude.com/docs/en/devcontainer)
  that adds a **firewall** limiting which websites the container can reach. It is meant for
  experienced users who want to let the agent work with fewer permission prompts.
- To keep Claude Code's settings when the container is rebuilt, store them in a Docker
  **volume**, as described in Anthropic's dev container documentation.
- Dev containers also work in the cloud: GitHub Codespaces can build a container from the same
  `.devcontainer` folder.
- To learn more about images, `Dockerfile`s, and using containers in research, work through
  [Reproducible Computational Environments Using Containers](https://carpentries-incubator.github.io/docker-introduction/),
  especially the episode
  [Creating Your Own Container Images](https://carpentries-incubator.github.io/docker-introduction/creating-container-images.html).

::::::::::::::::::::::::::::::::::::::::::::::::

## Leaving the container

To go back to working on your computer, click the indicator at the bottom-left corner and choose
**Reopen Folder Locally**. Your files are unchanged, because they were your real files all along.
The container's programs (csvkit, pandoc) are no longer available until you reopen it.

::::::::::::::::::::::::::::::::::::: keypoints

- A dev container runs your project's tools, and the agent, in an isolated Linux environment defined by files in `.devcontainer`.
- VS Code can create `devcontainer.json` from a template, and add extensions to it from the Extensions view.
- A `Dockerfile` is the recipe for your project's software. The agent can write it, but review it, and rebuild the container to test it.
- Commit `.devcontainer` so that collaborators get the same environment, but never put secrets in it.
- A container limits what the agent can reach, but it can still change your project files, so keep using git.

::::::::::::::::::::::::::::::::::::::::::::::::
