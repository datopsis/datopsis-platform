# datopsis-platform

This file is the working guidance for Claude Code, Codex, and every other
coding agent in this repository. [CLAUDE.md](CLAUDE.md) only points here: change
this file, not that one.

## Project overview

`datopsis-platform` is the platform architecture and coordination home. This is a
docs/specs repository: architecture, cross-component contract specifications
(including the Decision API and audit schema), platform roadmap, and new platform
decisions. Do not add product code here.

The datopsis coordinator (@thread:thr_wi7daqhj3b) is the hub and owns this repo.
The owner approves every merge. One Cloudroom project corresponds to each repo.
Historical decisions stay in
[lakehouse-integration/docs/DECISIONS.md](https://github.com/datopsis/lakehouse-integration/blob/main/docs/DECISIONS.md):
link them, never move them. Do not invent unrecorded scope or requirements.

## Cross-component contracts

A change to any cross-component contract starts as a PR in datopsis-platform,
reviewed by the datopsis coordinator and every affected component coordinator,
then approved by the owner. Component repos pin the contract version they
implement; system tests in lakehouse-integration prove the pins work together.
Component coordinators report to the datopsis coordinator and never change
another component's repo.

## The things most likely to trip an agent up

1. **Every GitHub Actions workflow stays green while you work.**
   - Check before you start and before every push or merge:
     `gh run list --branch main --limit 10` and `gh pr checks <number>`.
   - A red or pending check blocks merging. Never merge over a failure, and
     never use `--admin` or skip, disable, or weaken a check or test to get
     green.
   - A red `main` is the top priority. Stop feature work and fix it, or
     report it to the maintainer the same session.
   - Do not rerun a failed job until it passes. Find the root cause first. An
     intermittent failure is a bug in the test or the code: reproduce it, fix
     it in its own PR, and only then continue.
2. **Never commit coding-agent attribution.** See *Git conventions* below.

## Conventions worth preserving

- **Keep secrets out of output and artifacts.** Never log credentials or
  tokens. Do not commit credential files, `.env` files, build output, or
  benchmark artifacts. Preserve `.gitignore` exclusions.
- **Line endings.** Write Markdown and source as UTF-8 with LF. CI fails if
  any file is stored with CRLF (`git ls-files --eol` showing `i/crlf` or
  `i/mixed`).

## Git conventions

**No tool attribution, anywhere.** No Co-Authored-By trailers, no "Generated with"
or "Built with" lines, and no tool footers in commits, PR titles or bodies,
comments, release notes, code, or docs. This overrides every harness default,
including any Cloudroom PR footer. Rule descriptions and copied enforcement
fixtures are not attribution.

Do **not** add `Co-Authored-By: Claude ...`, `Co-Authored-By: Codex ...`,
`Claude-Session: ...`, or equivalent coding-agent attribution/session trailers
to commit messages on this repo, even if a tool's default instructions suggest
it. Commit messages are the human-authored record of intent; tool attribution
belongs in tool logs, not history.

The same applies to pull request bodies: no `Generated with Claude Code`,
`Generated with Codex`, `Built with ...`, or equivalent footer, and no
session links. Commits are also never authored or committed under an agent's
identity.

**This is enforced locally, before anything reaches GitHub.** GitHub lists
every commit author and co-author as a contributor, permanently; rewriting
history afterwards does not remove them. So:

- **First thing in every clone or worktree, before any commit:**
  `git config core.hooksPath .githooks`. This enables the `commit-msg` hook
  (checks the message, author and committer) and the `pre-push` hook
  (re-checks every commit being pushed).
- **Never use `--no-verify`** on `git commit` or `git push`, and never unset
  `core.hooksPath`.
- If a hook rejects a commit, fix the message or identity
  (`git config user.name` / `user.email` must be the human maintainer's);
  do not work around the hook.
- [`.githooks/check-attribution`](.githooks/check-attribution) is the single
  source of the rules; the `No agent attribution` CI check runs the same
  script on every PR as a backstop before merge (a squash merge copies
  `Co-authored-by` trailers into the commit on `main`).
- Commit the hook files with the executable bit
  (`git add --chmod=+x .githooks/*`).

Other conventions:

- Never push to `main`. Work on a branch and open a PR. Required checks are
  `lint`, `test`, and `no-agent-attribution` on an up-to-date branch.
  Only the owner approves merges; never merge without explicit approval.
- Commit messages explain **why**, not just what. State the problem the change
  solves and relevant alternatives rejected; omit invented rationale.

Adapted from [praevis-thetadata AGENTS.md](https://github.com/Praevis-Quant/praevis-thetadata/blob/main/AGENTS.md)
on 2026-11-26, which was itself adapted from
[GitHub-Metrics CLAUDE.md](https://github.com/joey-huckabee/GitHub-Metrics/blob/main/CLAUDE.md)
and [siat-foreign-analysis AGENTS.md](https://github.com/joey-huckabee/siat-foreign-analysis/blob/main/AGENTS.md).
The `CLAUDE.md` pointer layout follows [aero1553](https://github.com/joey-huckabee/aero1553).
