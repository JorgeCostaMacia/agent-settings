# Changelog

Every released version, newest first. Each entry lists every change that reaches someone who copies these rules; to take the changes, copy the file again. Changes to the docs, CI, tests or build alone are not listed. Up to 1.2.2, an entry listed only what to act on, and versions with nothing to act on were not listed.

## [1.2.5](https://github.com/JorgeCostaMacia/agent-settings/compare/v1.2.4...v1.2.5) (2026-12-09)


### Fixed

* **settings:** deny the Windows paths of two credential files and two more token commands, and ask before more discards ([5e8dfee](https://github.com/JorgeCostaMacia/agent-settings/commit/5e8dfee83fd74b918ead521b183e7f2a52410409))

## [1.2.4](https://github.com/JorgeCostaMacia/agent-settings/compare/v1.2.3...v1.2.4) (2026-12-03)


### Fixed

* **settings:** ask before more pushes and account changes, and deny two more secret files ([#21](https://github.com/JorgeCostaMacia/agent-settings/issues/21)) ([e51295d](https://github.com/JorgeCostaMacia/agent-settings/commit/e51295d3edf3e6e5ba98f1b36e7744feb65223b2))

## [1.2.3](https://github.com/JorgeCostaMacia/agent-settings/compare/v1.2.2...v1.2.3) (2026-12-03)


### Fixed

* **settings:** catch more forms of recursive deletes, gh api writes and secret reads ([#16](https://github.com/JorgeCostaMacia/agent-settings/issues/16)) ([536b771](https://github.com/JorgeCostaMacia/agent-settings/commit/536b771f005d902e5fd519966b16a19983861c07))

## 1.2.0

`ask` before a `gh api` call that writes (`-X`, `--method`, `-f`, `-F`, `--field`, `--raw-field`, `--input`), for Bash and PowerShell: without it, `gh api` could merge a pull request or delete `develop` with no prompt. A `gh api` read runs as before. `deny` also covers `gh pr merge -d` when `-d` comes first. Copy the new rules into the repositories that copied 1.1.0.

## 1.1.0

Two more `deny` rules, for Bash and PowerShell: `gh pr merge *--delete-branch*` and `gh pr merge * -d*`. Copy them into the repositories that copied 1.0.0. Merging a release pull request with `--delete-branch` deletes `develop`.

## 1.0.0

The reference `.claude/settings.json` for a repository. Copy it into the repository's `.claude/settings.json`, keep what that repository needs, and commit it. It denies reading secret files, also from Bash and PowerShell, and denies `gh repo delete`. It asks before the calls that discard work, delete recursively, push, change git configuration outside the repository, or change what other people see on GitHub. It turns off the mode that skips every prompt.
