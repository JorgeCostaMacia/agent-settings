# agent-settings

The reference permission rules for AI coding agents: one file, [`.claude/settings.json`](.claude/settings.json), that other repositories copy. This repository uses it too, so a change acts on your own session at once.

## Always

- **Workflow:** this repository follows the `git-workflow` skill of [agent-harness](https://github.com/JorgeCostaMacia/agent-harness) for every branch, pull request, release and tag. Every change enters `main` through a squashed pull request, and release-please opens the release pull request whose merge tags the release.
- **Push:** this repository's settings ask before `git push`. When the push is denied, do every local step, then give the person the exact `git push` command.
- **Commits:** with the identity that git already has for this repository, in the format of the `git-commit` skill.
- **Never weaken a rule on your own.** A change that removes a `deny`, moves a rule from `deny` to `ask`, or removes an `ask` is the person's decision. Propose it; never commit it unasked.
- **Keep the README in step:** when a rule group changes, update the Rules table in `README.md`.
- **Check before a pull request:** the file is valid JSON (`jq empty .claude/settings.json`, the same check as CI).
- **Markdown:** as the `markdown` skill says, one paragraph per line. English as the `simplified-technical-english` skill says.

## Skills this repository uses

They are in [agent-harness](https://github.com/JorgeCostaMacia/agent-harness).

- `git-workflow`: branches, pull requests, releases and tags.
- `git-commit` and `create-pull-request`: commit messages and pull request bodies.
- `changelog`: when a version needs a `CHANGELOG.md` entry.
- `simplified-technical-english` and `markdown`: every text.
