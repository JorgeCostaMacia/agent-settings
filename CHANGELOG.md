# Changelog

What someone who copies these rules has to act on, newest first. Versions that only refined the docs are not listed.

## 1.0.0

The reference `.claude/settings.json` for a repository. Copy it into the repository's `.claude/settings.json`, keep what that repository needs, and commit it. It denies reading secret files, also from Bash and PowerShell, and denies `gh repo delete`. It asks before the calls that discard work, delete recursively, push, change git configuration outside the repository, or change what other people see on GitHub. It turns off the mode that skips every prompt.
