# Introduction to VS Code with an AI Agent

A [Carpentries Workbench](https://carpentries.github.io/sandpaper-docs/) lesson that teaches novice
coders to use the AI agent [Claude Code](https://code.claude.com/docs) inside
[VS Code](https://code.visualstudio.com/). It puts particular weight on using git to track
who changed what and to undo the agent's mistakes.

The lesson is language-agnostic: the exercises use a small project of Markdown, CSV, and HTML files.

## About this repository: the Japanese translation

This repo holds the **Japanese translation** of the lesson. The English original is
[joelnitta/vscode-intro](https://github.com/joelnitta/vscode-intro). The published site is
<https://joelnitta.github.io/vscode-intro-ja/>.

- `main` mirrors the English `main`, plus one deliberate change to the deploy workflow (see `CLAUDE.md`).
- `l10n_main` is `main` plus the translation, in the [dovetail](https://github.com/joelnitta/dovetail)
  overlay `locale/ja/`. Files in `locale/ja/` replace the English file with the same path;
  everything else (figures, data files) falls back to English.
- CI builds `l10n_main` and deploys it to `gh-pages`, because the repo variable `LANG_CODE` is `ja`.
- Don't edit the English files on `l10n_main`. Edit `locale/ja/` only.

### Updating the translation after the English lesson changes

Work in a clone of this repo whose `upstream` remote is the English repo
(`git remote add upstream https://github.com/joelnitta/vscode-intro.git`).
`CLAUDE.md` records the English commit that the translation currently matches.

1. **Bring in the English changes.**

   ```bash
   git fetch upstream
   git switch main && git merge upstream/main
   git switch l10n_main && git merge main
   ```

   If a Workbench workflow update overwrites the `LANG`/`LC_ALL` lines in
   `.github/workflows/docker_build_deploy.yaml`, put them back (see `CLAUDE.md`).
2. **Find what changed in English** since the recorded base commit:

   ```bash
   git diff --stat <base-commit> upstream/main -- episodes learners instructors profiles index.md config.yaml
   ```

   Then re-translate the matching files in `locale/ja/`, one episode at a time, keeping the same
   structure (one sentence per line, same callouts, same images).
   Code blocks, chunk options and prompts typed into Claude must stay identical to English.
3. **New or renamed pages.** If an episode, learner, instructor or profile page was added or
   renamed, add it to **both** `config.yaml` and `locale/ja/config.yaml`. The locale config replaces
   the root one, so a page listed only in the root config silently disappears from the Japanese site.
4. **Check and build locally** (from R, on `l10n_main`; use a scratch directory, not `/tmp`):

   ```r
   options(sandpaper.use_renv = FALSE)
   dovetail:::make_translated_dir(
     translated_dir = "ja-lesson", overwrite = TRUE, lang = "ja",
     l10n_branch = NULL, clean = FALSE)
   sandpaper::build_lesson("ja-lesson", preview = FALSE)
   ```

   Open `ja-lesson/site/docs/index.html` and look at the changed pages. Don't leave `ja-lesson/` in the repo.
   (`l10n_branch = NULL, clean = FALSE` keeps dovetail from switching or deleting branches.)
5. **Record the new base.** Update the "Translation base" commit in `CLAUDE.md` to the English
   commit you just translated up to.
6. **Commit and push, then deploy.** Pushing to `l10n_main` does **not** deploy by itself.
   A build runs only on a push to `main`, the weekly schedule, or a manual dispatch, and it always
   takes the translation from `l10n_main`. So push `l10n_main` first, then deploy:

   ```bash
   git push origin l10n_main
   gh workflow run docker_build_deploy.yaml -R joelnitta/vscode-intro-ja
   ```

   (If you also pushed `main`, that push starts its own build and the two runs can cancel each other,
   so dispatch by hand afterwards.) Changes that only touch `.github/workflows/` never trigger a build.
7. **Check the deployed site.** Once the run is green, confirm that
   <https://joelnitta.github.io/vscode-intro-ja/> shows Japanese page text and labels
   (for example "概要とセットアップ"). If it is in English, check `gh variable list -R joelnitta/vscode-intro-ja`
   for `LANG_CODE=ja`.

## Building the lesson locally

With R and the Workbench packages ({sandpaper}, {varnish}, {pegboard}) installed:

```r
sandpaper::build_lesson()
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). This lesson is in the `pre-alpha` stage.
