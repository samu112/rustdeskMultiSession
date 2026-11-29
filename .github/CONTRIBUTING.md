# Contributing

RustDesk MultiSession is an unofficial fork of [RustDesk](https://github.com/rustdesk/rustdesk) and is not affiliated with the RustDesk project. The fork is kept deliberately small so that upstream merges stay easy.

## What goes where

- **This fork's own features:** server profiles, updates from this repository, and the Windows release workflow. Issues and pull requests for these are welcome here.
- **Everything else:** bugs and features in RustDesk itself belong upstream. See RustDesk's [contributing guide](https://github.com/rustdesk/rustdesk/blob/master/docs/CONTRIBUTING.md). Fixes that land there reach this fork with the next merge.

## Pull requests

- Keep changes small and limited to one thing.
- Put new code in fork-specific files where possible (`src/profiles.rs`, `src/fork_update.rs`, `src/lang_fork.rs`, `flutter/lib/common/widgets/server_profiles.dart`) and keep edits to upstream files to thin hooks. Every line changed in an upstream file can conflict with a future merge.
- Follow the coding rules in [AGENTS.md](../AGENTS.md).

By contributing you agree that your contribution is licensed under the [AGPL-3.0](../LICENCE), like the rest of the project.

## Conduct

This project follows its [Code of Conduct](CODE_OF_CONDUCT.md).
