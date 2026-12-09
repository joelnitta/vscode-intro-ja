# CLAUDE.md

This repo (`joelnitta/vscode-intro-ja`) is the Japanese translation of the Carpentries lesson
[Introduction to VS Code with an AI Agent](https://github.com/joelnitta/vscode-intro), built with the
Carpentries Workbench and translated with the dovetail `locale/ja/` overlay on `l10n_main`.
It is a separate repo, not a GitHub fork (GitHub does not allow forking your own repo).

The general method (branches, overlay, translation rules, local build, CI) is in the
user-level skill `carpentries-translate`. Load it before touching translations, CI or branches.

## Repo facts

- Repo: `joelnitta/vscode-intro-ja` (always pass `-R joelnitta/vscode-intro-ja` to `gh`)
- English original: `joelnitta/vscode-intro` (git remote `upstream`)
- Language code: `ja` (repo variable `LANG_CODE`; Docker workflow `docker_build_deploy.yaml`, unmodified)
- Published site: https://joelnitta.github.io/vscode-intro-ja/ (from `gh-pages`)
- Translation base (English `main` commit the translation matches): `39b7a0f`
  To update: merge `upstream/main` into `main`, merge `main` into `l10n_main`,
  diff against the base commit, re-translate what changed, then dispatch a build.

## Deliberate differences from the English repo

- `.github/workflows/docker_build_deploy.yaml`: `LANG`/`LC_ALL` set to `en_US.UTF-8` in the
  build container, so page labels are translated. Re-apply after any Workbench workflow-update PR.
- Local branch `ja-main` is pushed to `ja/main`; do not push it to the English repo.

## Japanese style decisions (this lesson)

- Latin words and product names (not in backticks) are set off by half-width spaces:
  `VS Code の`, `AI エージェント`, `git リポジトリ`.
- VS Code and Claude Code UI labels stay in English and bold (**Source Control**, **Manual**),
  because the screenshots are English.
- Prompts typed into Claude, and all code blocks, stay in English (they must match upstream).
- Headings that other pages link to keep an explicit id: `{#install-docker}`,
  `{#connect-claude-code-to-the-api-key}`, `{#connect-claude-code-inside-the-container}`.
- `README.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `LICENSE.md` are not translated.
