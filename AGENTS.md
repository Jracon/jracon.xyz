## Identity

This repository holds a Hugo site for the personal homepage. The risotto theme lives under `themes/risotto`, and no submodule carries it. The `origin` remote lives on the Forgejo server, and GitHub holds a mirror of the repository. Each push to `main` starts a deployment of the site through the `hugo.yaml` workflow on GitHub Actions.

## Commands

- `hugo server -D` serves a draft build locally.
- `hugo --minify` is the build check.
- `nix fmt` formats `flake.nix`.
- `nix flake check` evaluates the flake.
- `prettier --check .` checks the formatting of the tracked tree.

## Hugo pin

When you bump Hugo, move `flake.lock` and the `HUGO_VERSION` pin of the workflow together in one commit.

## Commits

Use Conventional Commits for the commit messages. Write each subject as a lowercase imperative of at most 72 characters, without a trailing period. Use only the types `feat`, `fix`, `docs`, `style`, and `chore`.

## Palette

The file `static/css/palettes/me.css` is site-local and holds the base16 shape. Issue 2 of the `jracon/themes` repository records the direction of one shared custom theme that covers this site.
