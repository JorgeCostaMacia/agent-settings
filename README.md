<p align="center">
  <img src="https://raw.githubusercontent.com/JorgeCostaMacia/agent-settings/main/assets/social-preview.png" width="100%" alt="agent-settings" />
</p>

# agent-settings

The reference permission rules for AI coding agents: the `.claude/settings.json` that every repository starts from. Claude Code reads it, and so it applies to everyone who works in that repository. This repository uses it too.

The rules are one layer. [agent-guards](https://github.com/JorgeCostaMacia/agent-harness/tree/main/hooks/agent-guards), in [agent-harness](https://github.com/JorgeCostaMacia/agent-harness), is the other: it reads the forms of a command that a rule cannot match. The skills for how code is written are in [code-harness](https://github.com/JorgeCostaMacia/code-harness).

## Rules

| Block | What it does |
| --- | --- |
| `deny` | The agent never reads a secret file: `.env` and `.envrc` files, keys and certificates, `appsettings*.json`, `launchSettings.json`, `secrets.json` and the .NET user secrets, `nuget.config` and the user-level `NuGet.Config`, `.pgpass`, `.dev.vars`, `.htpasswd`, `*.tfstate`, `*.user`, `~/.npmrc`, `~/.pypirc`, any `credentials.json`, the GitHub CLI's `hosts.yml` (in `~/.config/gh` and in `AppData` on Windows), `~/.netrc`, `~/.git-credentials`, `~/.claude/.credentials.json`, cloud credentials, dumps and backups. These rules leave a project's own `.npmrc` readable, because by rule it holds no token; agent-guards still blocks every `.npmrc`. The agent never prints a credential with `gh auth token`, `gh auth status --show-token` or `-t`, `gh config get oauth_token`, `git credential fill` or `git credential-manager get`. A `-t` in a group of flags (`-at`) has no rule: agent-guards blocks it. Some shell rules also deny `.env`, `appsettings*`, `secrets.json`, `.pgpass` and `hosts.yml`: `cat` in Bash, and `Get-Content`, `gc`, `cat` and `type` in PowerShell. These shell rules are best effort: `head`, `tail`, `grep`, `sed`, `less` and other commands read the same files without a match. The agent-guards plugin is what blocks those reads. The agent never deletes a repository (`gh repo delete`): one click on a prompt is too easy for a loss that has no undo. It never merges a pull request with `--delete-branch` (`-d`, also in a group such as `-sd`): deleting a branch is the person's decision, and the repository deletes the head branch of a merged pull request on its own. The group rule matches any ` -` followed later by a `d`, so it also denies `--admin`, `--match-head-commit d…` and a `--subject` text with a `d`: the person runs those merges. |
| `ask` | The person approves each call that discards work (`git reset --hard`, `git clean -f`, `git checkout -- <path>`, `git checkout .`, `git checkout -f`, `git restore`, `git switch -f` or `--discard-changes`, `git stash drop` and `git stash clear`; agent-guards covers the forms that a pattern cannot, such as `git checkout <ref> <path>`), deletes recursively, changes git configuration outside the repository (`--global`, `--system`, `--file`), switches the `gh` account, logs `gh` in or out or refreshes its scopes, adds or deletes an SSH or GPG key of the account, pushes (`git push`, also as `git -C <folder> push`, `git -c <key>=<value> push` and `git.exe push`), or changes what other people see on GitHub: pull requests, issues, releases, repository settings, secrets, workflows, labels and gists (`gh gist create`). A recursive delete is `rm` with `-r`, `-R` or `--recursive` in any position or group, or `Remove-Item` and its aliases with `-r` or `-Recurse`. These patterns also ask for an `rm` with any option and an `r` after it (`rm -f draft.txt`), and for a file name with `-r` in it (`rm build-report.txt`). It also asks before a `gh api` call with a write flag: `-X`, `--method`, `-f`, `-F`, `--field`, `--raw-field` or `--input`, also joined to its value (`-XDELETE`, `--method=DELETE`). The same patterns ask for a path with `-f` in it. A REST read without these flags runs without a prompt. A GraphQL read needs `-f` (`-f query=…`), so it asks too. |
| `disableBypassPermissionsMode` | Turns off the mode that skips every prompt. |

### How the rules behave

- An `ask` rule shows its prompt even in `auto` and `bypassPermissions` mode. In `dontAsk` mode, it blocks the call.
- A rule matches the command as it is written, also inside `&&` or `;`. It does not match the same command inside `bash -c "…"`, and it cannot tell a GraphQL mutation from a query or catch an upload with `curl`. agent-guards covers those.
- Some calls that change GitHub run without a prompt on purpose. `gh pr create` and `gh issue create` are steps of the workflow, and the person reviews the pull request before it is merged. agent-guards asks before `gh issue create` in another repository (`-R`).
- These calls also change GitHub, but no rule covers them, so they run without a prompt: `gh pr ready`, `reopen`, `revert`, `lock`, `unlock` and `update-branch`; `gh issue reopen`, `develop`, `pin`, `unpin` and `unlock`; `gh run rerun`, `cancel` and `delete`; `gh cache delete`; `gh repo fork`, `sync` and `unarchive`; `gh release delete-asset`; `gh label clone`; and `gh project`.

## Install

Copy [`.claude/settings.json`](.claude/settings.json) into the repository's `.claude/settings.json`, keep what that repository needs, and commit it.

The rules of your own user settings (`~/.claude/settings.json`) are your decision. This file does not cover them.

[CHANGELOG.md](CHANGELOG.md) says what changed in each version, so you know which repositories to bring up to date.

## Layout

```text
.claude/settings.json      the reference rules, used by this repository too
assets/                    the icon and the social preview
```

Every change is a pull request to `main`, as the `git-workflow` skill of agent-harness says. A change that weakens a rule is the person's decision ([AGENTS.md](AGENTS.md)).

## License

[MIT](LICENSE).
