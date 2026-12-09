---
title: Setup
---

Please complete these steps **before** the workshop. They take about 15 minutes.
You do **not** need to install the Claude Code extension or get an API key in advance:
we will do that together during the lesson.

## Data Sets

Download the [sample project (field-notes.zip)](data/field-notes.zip) and unzip it on your
Desktop. You should end up with a folder called `field-notes` containing three files:
`README.md`, `notes.md`, and `observations.csv`.

## Software Setup

::::::::::::::::::::::::::::::::::::::: discussion

### Details

You need two programs:

- **Visual Studio Code** (VS Code), a free code editor, version 1.94 or newer.
- **git**, the version control system. VS Code uses it behind the scenes for its Source Control view.

You also need an internet connection during the workshop, because the AI agent runs on
Anthropic's servers.

:::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::: solution

### Windows

1. Download and run the VS Code installer from <https://code.visualstudio.com/>.
   Accept the defaults. We recommend ticking **"Add to PATH"**.
2. Download and install **Git for Windows** from <https://git-scm.com/downloads/win>.
   The default options are fine. This also installs **Git Bash**.
3. Restart VS Code after installing git.

:::::::::::::::::::::::::

:::::::::::::::: solution

### MacOS

1. Download VS Code from <https://code.visualstudio.com/>, unzip it, and drag
   **Visual Studio Code** into your **Applications** folder.
2. Open the **Terminal** app and type `git --version`. If git is not installed, macOS
   offers to install the **Command Line Developer Tools**. Click **Install**.

:::::::::::::::::::::::::

:::::::::::::::: solution

### Linux

1. Install VS Code by following the instructions for your distribution at
   <https://code.visualstudio.com/docs/setup/linux>.
2. Install git with your package manager, for example `sudo apt install git`
   (Debian/Ubuntu) or `sudo dnf install git` (Fedora).

:::::::::::::::::::::::::

## Check your setup

Open VS Code, then open the terminal with **View > Terminal** and type:

```bash
git --version
```

You should see something like `git version 2.47.0`. If you get an error, please contact your
instructor before the workshop.

## Optional: Docker for the bonus episode

The optional episode [Bonus: dev containers](../episodes/dev-containers.md) also needs
**Docker**. You don't need it for the main workshop. If you want to do that episode, install
[Docker Desktop](https://www.docker.com/products/docker-desktop/) (Windows, macOS) or
[Docker Engine](https://docs.docker.com/engine/install/) (Linux), start it, and check that
`docker run --rm hello-world` prints `Hello from Docker!`.
