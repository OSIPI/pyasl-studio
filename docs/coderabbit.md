# CodeRabbit

CodeRabbit comments on pull requests. A maintainer still reviews and merges.

## Install

An OSIPI organization owner installs the [CodeRabbit GitHub App](https://github.com/apps/coderabbitai) on `pyasl-studio`. No API keys or repo secrets are needed. A pull request cannot install the app.

The app needs read access to the code, and write access for pull request comments and checks.

## Config

Settings are in `.coderabbit.yaml` at the repo root.

Pull requests to the default branch are reviewed automatically. Reviews use the `chill` profile. The summary goes in the walkthrough comment. CodeRabbit does not approve PRs. Model files, TPM data, and generated PyInstaller version info are skipped. Autofix, generated tests, and merge-conflict commits are off so review does not add unsigned commits.

## Contributors

Read the comments and fix what you agree with. If a comment is wrong, reply on that thread. You can ask `@coderabbitai` a follow-up.

## Maintainers

Use the comments as extra notes, then do a normal review. If nothing shows up on PRs, check that the GitHub App is installed.
