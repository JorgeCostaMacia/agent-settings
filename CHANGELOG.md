# Changelog

All notable changes to this repository are in this file. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- The reference `.claude/settings.json`: `deny` for reading secret files, also from Bash and PowerShell, and for `gh repo delete`; `ask` before the calls that discard work, delete recursively, push, or change what other people see on GitHub; `disableBypassPermissionsMode`.
