<p align="center">
  <img src="https://raw.githubusercontent.com/JorgeCostaMacia/agent-settings/main/assets/social-preview.png" width="100%" alt="agent-settings" />
</p>

# agent-settings

The reference permission rules for AI coding agents: the `.claude/settings.json` that every repository starts from. Claude Code reads it, and so it applies to everyone who works in that repository. This repository uses it too.

The rules are one layer. [agent-guards](https://github.com/JorgeCostaMacia/agent-harness/tree/main/hooks/agent-guards), in [agent-harness](https://github.com/JorgeCostaMacia/agent-harness), is the other: it reads the forms of a command that a rule cannot match. The skills for how code is written are in [code-harness](https://github.com/JorgeCostaMacia/code-harness).

## Rules

| Block | What it does |
| --- | --- |
| `deny` | The agent never reads a secret file: `.env` files, keys and certificates, `appsettings*.json`, `launchSettings.json`, `secrets.json`, `nuget.config`, `.pgpass`, `.dev.vars`, `.htpasswd`, `*.tfstate`, `*.user`, `~/.npmrc`, `~/.claude/.credentials.json`, cloud credentials, dumps and backups. The rules for `.env`, `appsettings*`, `secrets.json` and `.pgpass` also cover reading them from Bash and PowerShell (`cat`, `type`, `Get-Content`, `gc`); agent-guards covers the other files. The agent never deletes a repository (`gh repo delete`): one click on a prompt is too easy for a loss that has no undo. It never merges a pull request with `--delete-branch` (`-d`): the head of a release pull request is `develop`. |
| `ask` | The person approves each call that discards work, deletes recursively, changes git configuration outside the repository, switches the `gh` account, pushes, or changes what other people see on GitHub: pull requests, issues, releases, repository settings, secrets, workflows and labels. It also asks before a `gh api` call that writes (`-X`, `--method`, `-f`, `-F`, `--field`, `--raw-field`, `--input`); a `gh api` read runs without a prompt. |
| `disableBypassPermissionsMode` | Turns off the mode that skips every prompt. |

### How the rules behave

- An `ask` rule shows its prompt even in `auto` and `bypassPermissions` mode. In `dontAsk` mode, it blocks the call.
- A rule matches the command as it is written, also inside `&&` or `;`. It does not match the same command inside `bash -c "…"`, and it cannot tell a GraphQL mutation from a query or catch an upload with `curl`. agent-guards covers those.

## Install

Copy [`.claude/settings.json`](.claude/settings.json) into the repository's `.claude/settings.json`, keep what that repository needs, and commit it.

The rules of your own user settings (`~/.claude/settings.json`) are your decision. This file does not cover them.

[CHANGELOG.md](CHANGELOG.md) says what changed in each version, so you know which repositories to bring up to date.

## Layout

```text
.claude/settings.json      the reference rules, used by this repository too
assets/                    the icon and the social preview
```

Every change is a pull request to `develop`, as the `git-workflow` skill of agent-harness says. A change that weakens a rule is the person's decision ([AGENTS.md](AGENTS.md)).

## License

[MIT](LICENSE).
