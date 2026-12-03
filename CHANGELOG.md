# Changelog

Every released version, newest first. Each entry starts with what someone who copies these rules has to do, when there is something, then lists every change. Up to 1.2.2, an entry listed only what to act on, and versions with nothing to act on were not listed.

## 1.2.0

`ask` before a `gh api` call that writes (`-X`, `--method`, `-f`, `-F`, `--field`, `--raw-field`, `--input`), for Bash and PowerShell: without it, `gh api` could merge a pull request or delete `develop` with no prompt. A `gh api` read runs as before. `deny` also covers `gh pr merge -d` when `-d` comes first. Copy the new rules into the repositories that copied 1.1.0.

## 1.1.0

Two more `deny` rules, for Bash and PowerShell: `gh pr merge *--delete-branch*` and `gh pr merge * -d*`. Copy them into the repositories that copied 1.0.0. Merging a release pull request with `--delete-branch` deletes `develop`.

## 1.0.0

The reference `.claude/settings.json` for a repository. Copy it into the repository's `.claude/settings.json`, keep what that repository needs, and commit it. It denies reading secret files, also from Bash and PowerShell, and denies `gh repo delete`. It asks before the calls that discard work, delete recursively, push, change git configuration outside the repository, or change what other people see on GitHub. It turns off the mode that skips every prompt.
