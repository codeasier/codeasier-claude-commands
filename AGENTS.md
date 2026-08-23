# AGENTS.md

Guidance for agents working on this repository. The user-facing install and
command documentation lives in [README.md](README.md); this file documents how
the repository itself is put together and what must change together.

## What this repository is

A distribution repo for the `codeasier` namespaced pack of Claude Code custom
slash commands. There is no build system, no runtime, no test suite, and no
package manifest: the "source code" is prompt Markdown plus one installer
shell script. Every change is a content change to the shipped command pack.

- Product shipped: the directory `.claude/commands/codeasier/`, copied verbatim
  into a user's `.claude/commands/` (project-level or `~/.claude/commands/`).
- License: MIT ([LICENSE](LICENSE)).
- Default branch: `main`. Commit messages in this repository are written in
  Chinese (see `git log` for the established style).

## Documentation hierarchy

This repo uses a single root guide — no child AGENTS.md files. The only
candidate child boundary would be `.claude/commands/codeasier/` (the shipped
pack), but every `.md` file in that directory is registered by Claude Code as a
user-visible slash command named `/codeasier:<filename>`, and
`scripts/install.sh` copies the directory wholesale to end users. Placing an
`AGENTS.md` there would create a stray `/codeasier:AGENTS` command in every
install and ship contributor docs to users. Keep AGENTS.md guidance in this
root file only.

## Repository map

| Path | Role |
| --- | --- |
| `.claude/commands/codeasier/*.md` | One file per slash command; filename = command name (`help.md` → `/codeasier:help`) |
| `.claude/commands/codeasier/_refs/<command>/*.sop` | SOP reference files loaded at runtime by router commands (`session-review`, `gc-gh-compare`) |
| `scripts/install.sh` | Installer: copies the pack and rewrites the `<command-codeasier-root>` placeholder |
| `README.md` | User-facing install instructions and the command table |
| `LICENSE` | MIT |

## Command file anatomy (registration contract)

Each `.md` file under `.claude/commands/codeasier/` becomes the command
`/codeasier:<filename-without-extension>`. Its parts:

1. YAML frontmatter with three observed fields:
   - `description` — shown in the command listing (all commands have it);
   - `argument-hint` — usage hint for parameters (present whenever a command
     takes arguments);
   - `allowed-tools` — the tool allowlist the command runs under (every
     command declares one, e.g. `Read, Glob, Grep, Bash`).
2. Body = the prompt executed when the command runs.
3. Arguments reach the prompt as `$1`, `$2`, `$3` (positional) or `$ARGUMENTS`
   (whole string, used by `issue-submit` for `owner/repo`).

Pack-wide authoring conventions (all commands follow them):

- **Usage-only on missing arguments.** If a required argument is missing or a
  mode value is invalid, the command must print only its usage line
  (`用法: /codeasier:<name> <args>`) and do nothing else. `help.md` states this
  as the general rule; every argument-taking command implements it.
- **Command bodies are written in Chinese**, including user-facing output
  (`help.md` explicitly instructs the assistant to answer in Chinese).
  `README.md` is English; keep that split.
- **Filenames are stable API.** README notes users rely on command names, so
  renaming a file renames a public command.

## Two command architectures

| Pattern | Commands | How they work |
| --- | --- | --- |
| Self-contained | `help`, `release-prep`, `issue-review`, `issue-resolve`, `issue-submit`, `pr-followup`, `worktree-clean`, `docs-governance`, `env-setup` | Full workflow is inline in the `.md` file |
| Router + external SOP | `session-review`, `gc-gh-compare` | The `.md` is a thin entrypoint: it validates arguments, then loads SOP files from `_refs/` and follows them |

Router loading rules (stated inside the command files):

- `session-review` always reads `_refs/session-review/shared.sop` first, then
  exactly one mode SOP: `troubleshoot.sop` when `$1=troubleshoot`,
  `summary.sop` when `$1=summary`. The SOPs define mandatory output structures
  (severity P0–P3 for troubleshoot; maturity L1–L4 for summary).
- `gc-gh-compare` reads `_refs/gc-gh-compare/e2e.sop` and follows its staged
  comparison matrix (help/flags diff → test matrix → parallel e2e → report).

## `<command-codeasier-root>` placeholder lifecycle

Router commands reference their SOPs through the literal placeholder
`<command-codeasier-root>/_refs/...`. That path is intentionally not valid
inside this repository:

1. `scripts/install.sh` copies `.claude/commands/codeasier` to
   `$TARGET/codeasier` (default `$TARGET=$HOME/.claude/commands`, overridable
   as argument 1).
2. It then rewrites the placeholder to the absolute install directory in every
   `*.md` and `*.sop` file, detecting GNU vs BSD sed via `sed --version`
   (`sed -i -e` vs `sed -i '' -e`) so it works on both Linux and macOS.

Consequences:

- SOP references only resolve after script installation. The manual
  `cp -R` instructions in README Options 1/2 do **not** rewrite the
  placeholder — router commands installed that way keep the literal
  placeholder and cannot find `_refs/`. Prefer `install.sh` when testing
  router commands.
- Never run `./scripts/install.sh .claude/commands` from the repo root: the
  install target would be the source directory itself, so the sed step would
  rewrite the placeholders in the repository's own source files (and the
  `cp -R` would nest a copy inside itself).

## External tool and environment requirements

Commands declare dependencies in their bodies/`allowed-tools`; they are only
exercised against a host that has them:

| Command | Requires |
| --- | --- |
| `issue-review`, `issue-submit`, `pr-followup` | `gh` CLI (issue/PR read, comment, create); `issue-submit` also `curl` for template download; `pr-followup` expects git push rights and uses `--force-with-lease` after rebase |
| `gc-gh-compare` | Both `gc` (GitCode CLI) and `gh`, plus a `--repo` that exists on both platforms (e.g. `codeasier/test-for-gc`) |
| `session-review` | Claude Code session `.jsonl` files under `~/.claude/<PATH-TO-PROJECT>/` for the given session id |
| `env-setup` | Writes project-level `.claude/settings.local.json` (`permissions.allow` + `env.PATH`), only after user confirmation; detection is shell-based (conda, python3, brew on macOS, optional node/go/rust/java/ruby/php) |
| `release-prep` | A target project with `.github/workflows/publish.yml`, `.claude/pypi-release-process.md`, `CHANGELOG.md`, and a protected `main`; versions must be PEP 440, tag is `v$1`, changelog entry heading must be `## [$1]` |
| `issue-resolve`, `release-prep`, `worktree-clean` | Git worktrees placed under the target repo's `.worktrees/` directory; `worktree-clean` judges merge-safety by patch content (`git diff --quiet origin/main...HEAD`, `git cherry`), not by commit SHAs, because of squash merges |

`release-prep` is project-specific (Codeasier PyPI projects); per README,
project-specific commands should recommend project-level install rather than
global install.

## Change-together checklist

- **Add or rename a command**: update three places together — the command file
  itself (filename = command name), the command table in
  [README.md](README.md), and the listing in
  [`.claude/commands/codeasier/help.md`](.claude/commands/codeasier/help.md).
- **Add a mode to `session-review`**: update the routing rules and usage line
  in `.claude/commands/codeasier/session-review.md` **and** add the matching
  `_refs/session-review/<mode>.sop`; update README and `help.md` descriptions.
- **New router command**: create `_refs/<command>/` for its SOPs and reference
  them via `<command-codeasier-root>/_refs/<command>/...` so `install.sh`
  rewrites the path; `.sop` files must use that same placeholder if they
  cross-reference pack files.
- **New extra environment for `env-setup`** (beyond node/go/rust/java/ruby/php):
  update detection steps, generated `permissions.allow` entries, and the lists
  in README and `help.md`.
- **Change the placeholder token**: it appears in `session-review.md`,
  `gc-gh-compare.md`, and the sed replacement in `scripts/install.sh` — all
  must change together.

## Build, test, and verification boundaries

- There is no build, no test target, and no CI in this repository. Do not
  invent commands to "run the tests".
- Verification is manual: install into a scratch directory
  (`./scripts/install.sh /tmp/claude-commands-test`) and confirm the command
  appears (`/codeasier:help`). This mutates only the target directory.
- Do not commit generated or installed copies; the repository ships only the
  sources listed in the repository map above.
