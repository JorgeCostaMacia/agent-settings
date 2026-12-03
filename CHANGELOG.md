# Changelog

Every released version, newest first. Each entry starts with what someone who copies these rules has to do, when there is something, then lists every change that reaches them. Changes to the docs, CI, tests or build alone are not listed. Up to 1.2.2, an entry listed only what to act on, and versions with nothing to act on were not listed.

## [1.2.4](https://github.com/JorgeCostaMacia/agent-settings/compare/v1.2.3...v1.2.4) (2026-12-03)


### Fixed

* **settings:** ask before more pushes and account changes, and deny two more secret files ([#21](https://github.com/JorgeCostaMacia/agent-settings/issues/21)) ([e51295d](https://github.com/JorgeCostaMacia/agent-settings/commit/e51295d3edf3e6e5ba98f1b36e7744feb65223b2))

## [1.2.3](https://github.com/JorgeCostaMacia/agent-settings/compare/v1.2.2...v1.2.3) (2026-12-03)


### Fixed

* **settings:** catch more forms of recursive deletes, gh api writes and secret reads ([#16](https://github.com/JorgeCostaMacia/agent-settings/issues/16)) ([536b771](https://github.com/JorgeCostaMacia/agent-settings/commit/536b771f005d902e5fd519966b16a19983861c07))


### Maintenance

* bring develop into main before it goes ([f426256](https://github.com/JorgeCostaMacia/agent-settings/commit/f426256ca4d4212ceadbd7ffd9af91235f18e083))
* pin github-workflows to v3 ([e4e18b0](https://github.com/JorgeCostaMacia/agent-settings/commit/e4e18b03b5604a5925e60bac2532d2eaf139c8d7))
* release with release-please from main, and leave develop ([#17](https://github.com/JorgeCostaMacia/agent-settings/issues/17)) ([4e2120b](https://github.com/JorgeCostaMacia/agent-settings/commit/4e2120b00dc7733f7afb48a02846d9a1092ebc76))

## 1.2.0

`ask` before a `gh api` call that writes (`-X`, `--method`, `-f`, `-F`, `--field`, `--raw-field`, `--input`), for Bash and PowerShell: without it, `gh api` could merge a pull request or delete `develop` with no prompt. A `gh api` read runs as before. `deny` also covers `gh pr merge -d` when `-d` comes first. Copy the new rules into the repositories that copied 1.1.0.

## 1.1.0

Two more `deny` rules, for Bash and PowerShell: `gh pr merge *--delete-branch*` and `gh pr merge * -d*`. Copy them into the repositories that copied 1.0.0. Merging a release pull request with `--delete-branch` deletes `develop`.

## 1.0.0

The reference `.claude/settings.json` for a repository. Copy it into the repository's `.claude/settings.json`, keep what that repository needs, and commit it. It denies reading secret files, also from Bash and PowerShell, and denies `gh repo delete`. It asks before the calls that discard work, delete recursively, push, change git configuration outside the repository, or change what other people see on GitHub. It turns off the mode that skips every prompt.
