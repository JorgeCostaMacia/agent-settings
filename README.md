<p align="center">
  <img src="https://raw.githubusercontent.com/JorgeCostaMacia/agent-settings/main/assets/social-preview.png" width="100%" alt="agent-settings" />
</p>

# agent-settings

The reference permission rules for AI coding agents in a repository: the `.claude/settings.json` that every repository of mine starts from. This repository uses it too.

## Use it

Copy [`.claude/settings.json`](.claude/settings.json) into the repository's `.claude/settings.json`, and keep what that repository needs. Commit it: the rules then apply to everyone who works in that repository.

The rules of your own user settings (`~/.claude/settings.json`) are your decision. This file does not cover them.

## What it holds

- **`deny`:** the agent never reads a secret file: `.env` files, keys and certificates, `appsettings*.json`, `secrets.json`, `nuget.config`, `.pgpass`, cloud credentials, dumps and backups. The same rules cover reading them from Bash and PowerShell (`cat`, `type`, `Get-Content`, `gc`). The agent never deletes a repository (`gh repo delete`): one click on a prompt is too easy for a loss that has no undo.
- **`ask`:** the person approves each call that discards work, deletes recursively, changes git configuration outside the repository, pushes, or changes what other people see on GitHub (pull requests, issues, releases, repository settings, secrets, workflows, labels).
- **`disableBypassPermissionsMode`:** turns off the mode that skips every prompt.

## How the rules behave

- An `ask` rule shows its prompt even in `auto` and `bypassPermissions` mode. In `dontAsk` mode, it blocks the call.
- A rule matches the command as it is written, also inside `&&` or `;`. It does not match the same command inside `bash -c "…"`, and it cannot express the writes of `gh api` or an upload with `curl`.
- [agent-guards](https://github.com/JorgeCostaMacia/agent-harness/tree/main/hooks/agent-guards) is the layer that reads those forms. Use both.

## Change it

Every change is a pull request to `develop`, as the `git-workflow` skill of [agent-harness](https://github.com/JorgeCostaMacia/agent-harness) says. A release tags the version. The `CHANGELOG.md` says what changed, so you know which repositories to bring up to date.
