# Codex Harness Instructions

This repository is a baseline workspace for Codex-driven implementation.

## Commands

Run these from the repository root:

```sh
scripts/bootstrap
scripts/check
scripts/test
scripts/eval
scripts/doctor
scripts/hooks
```

- `scripts/bootstrap`: prepare dependencies when a known stack is present.
- `scripts/check`: run lint, type checks, formatting checks, and tests when available.
- `scripts/test`: run only the test suite when available.
- `scripts/eval`: run the complete handoff verification sequence.
- `scripts/doctor`: report repository, tool, and environment readiness.
- `scripts/hooks`: install local Git hooks through `pre-commit` when available.

## Repository Layout

- `AGENTS.md`: Codex instructions for this repo.
- `CLAUDE.md`: Claude Code bridge that imports `AGENTS.md`.
- `README.md`: Human-facing overview and workflow.
- `harness.yml`: Machine-readable harness metadata and command registry.
- `.devcontainer/`: Optional reproducible development container.
- `.pre-commit-config.yaml`: Optional local hook definitions.
- `docs/`: Numbered Baeldung-style articles, one topic each.
- `scripts/`: Stable automation entrypoints.
- `tasks/`: Task briefs and working notes.

## Operating Principles

- Read the repository before editing. Prefer existing conventions over new ones.
- Keep changes scoped to the requested task.
- Do not revert user changes unless explicitly asked.
- Use `rg` for searching when available.
- Use the standard scripts instead of one-off local commands when they cover the task.
- Add or update tests when behavior changes.
- Put rationale in the commit message, or in the matching `docs/` article. Keep articles in Baeldung form: numbered sections, Overview first, Conclusion last, short paragraphs, a code block per section.
- Add nested `AGENTS.md` files in subdirectories only when that area needs different instructions.
- Keep root-level agent instructions short and durable. Move long procedures into docs or scripts.

## Git Commit Messages

Before writing any commit message, read and follow the shared convention:
[`~/dotfiles/ai/git-commit-convention.md`](../git-commit-convention.md).
It is shared by every agent (Claude Code, Codex, Hermes); edit it there, not here.

## Coding Behavior

Before writing code, read and follow the shared coding guidelines:
[`~/dotfiles/ai/karpathy-coding-guidelines.md`](../karpathy-coding-guidelines.md).
They are shared by every agent (Claude Code, Codex, Hermes), and a repository's
own rules take precedence. The file is a verbatim copy of
<https://github.com/multica-ai/andrej-karpathy-skills>; re-sync it rather than
editing it in place.

## Task Loop

1. Inspect: read relevant files and recent decisions.
2. Plan: identify the narrow change and verification path.
3. Implement: make focused edits.
4. Verify: run `scripts/check` or `scripts/eval`.
5. Handoff: summarize changed files, verification, and residual risks.

## Cross-Agent Compatibility

- Codex and Cursor can read `AGENTS.md`.
- Claude Code reads `CLAUDE.md`, which imports `AGENTS.md`.
- Keep shared instructions in `AGENTS.md` unless a tool-specific note is required.

## Adopting This Harness

After creating a repository from this template or fork:

1. Replace the `LICENSE` copyright line with the new project owner's name.
2. Rewrite `README.md` for the new project; the default README describes the harness itself.
3. Update repository metadata such as description, topics, and social preview.
4. Remove or adjust `.github/ISSUE_TEMPLATE` entries that do not fit the project.
5. Keep the standard scripts unless the new project has a better documented entrypoint.

## Script Policy

These scripts are intentionally stack-aware and conservative. If a language stack
is added later, extend the scripts rather than bypassing them.

## Completion Criteria

Before finishing a task:

1. Confirm the requested change is implemented.
2. Run the narrowest useful verification command, usually `scripts/check`.
3. Report changed files and any verification that could not be run.
