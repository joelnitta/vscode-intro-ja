# CLAUDE.md

This repo is the English Carpentries lesson "Introduction to VS Code with an AI Agent",
built with the Carpentries Workbench. The Japanese translation lives on the `l10n_main`
branch in the dovetail `locale/ja/` overlay (same repo, no separate fork).

The general method (branches, overlay, translation rules, local build, CI) is in the
user-level skill `carpentries-translate`. Load it before touching translations, CI or branches.

## Repo facts

- Repo: `joelnitta/vscode-intro` (always pass `-R joelnitta/vscode-intro` to `gh`)
- No upstream: this is the original lesson, so there is no `upstream` remote.
- Language code: `ja` (repo variable `LANG_CODE` for the Docker workflows)
- Deploy workflow: Docker `docker_build_deploy.yaml` (unmodified)
- Translation base (`main` commit the translation matches): `39b7a0f`
  To update, diff `main` against that commit and re-translate what changed.

## Japanese style decisions (this lesson)

- Latin words and product names (not in backticks) are set off by half-width spaces:
  `VS Code の`, `AI エージェント`, `git リポジトリ`.
- VS Code and Claude Code UI labels stay in English and bold (**Source Control**, **Manual**),
  because the screenshots are English.
- Prompts typed into Claude, and all code blocks, stay in English (they must match upstream).
- Headings that other pages link to keep an explicit id: `{#install-docker}`,
  `{#connect-claude-code-to-the-api-key}`, `{#connect-claude-code-inside-the-container}`.
- `README.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `LICENSE.md` are not translated.
