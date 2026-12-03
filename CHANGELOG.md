# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0] - 2026-12-03

### Added

- Single-file, standard-library-only `taco.py` that reads stdin and turns recognised file paths into OSC 8 terminal hyperlinks using an ordered chain of line handlers.
- Recognition of diff headers (`diff --git`, `---`/`+++`, `Binary files`, `rename`/`copy` metadata), `git log --stat` and `--name-status` rows, `git status` long, `--short`, `--porcelain` and `--porcelain=v2` output, hunk headers, `grep`/`git grep` `path:line:text` matches, and bare paths.
- Line-aware links: grep matches and hunk headers jump to the first changed line of the target file.
- Repository-scoped path resolution against the Git root, with paths that escape the root left unlinked and `/dev/null` never linked.
- Editor presets for Atom, VS Code, Emacs, Nano, PhpStorm, PyCharm, PyCharm Community, Sublime Text, Vim, WebStorm and Windsurf, persisted in `~/.config/TangoMan75/taco/config.json`.
- One-off `--template URL` overrides supporting `{path}`, `{file}` and optional `{line}` placeholders without modifying the saved configuration.
- Automatic paging of terminal output through `less -R`, with pager precedence from `--pager`, `$TACO_PAGER`, `$PAGER` and `less`; redirected stdout is written directly and `--no-pager` disables paging.
- Idempotent transformation: lines already containing OSC 8 sequences pass through unchanged, so `taco | taco` is a no-op after the first pass.
- Graceful handling of malformed config files, missing pager executables, broken pipes and early pager exits.
- `entrypoint.sh` with `install`, `config` and `unconfig` commands for installing the command and managing the global Git pager.
- Standalone test suite, Gherkin behaviour specification and ruff linting, run in CI on Python 3.10, 3.11 and 3.12.

[Unreleased]: https://github.com/TangoMan75/taco/compare/0.1.0...HEAD
[0.1.0]: https://github.com/TangoMan75/taco/releases/tag/0.1.0
