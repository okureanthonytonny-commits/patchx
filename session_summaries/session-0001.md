# Session 2026-11-29 — patchx design and ideas cleanup

Project: patchx (github.com/okureanthonytonny-commits/patchx). Code unchanged this session (HEAD of the code was d3fdcf7); docs only. Source of truth for ideas and open questions: docs/ideas.md in the patchx repo.

## Done
- Standing check ran: top-level docs matched the project notes, no drift.
- patchx ideas.md created and un-gitignored (445c0d9); sections added: paths log and rename detection (323ad64), patch-tool migration (dec96c7), health checks (38980a7).
- ~/ideas cleaned: patch-tool.md, paths-log-automation.md and workflow/coding-harness-decision.md removed (0ee6f7e); patchx row added to index.md (7ca3e05); progress.md entry added.
- rec-tracker docs/ideas.md: paths automation entry removed (bf16952).
- patchx: architecture.md and ideas.md moved into docs/; session summaries now live in session_summaries/.
- patchx docs/ideas.md: added the earlier patch-tool design notes (progress-log hash, HEAD check, telemetry, ordered anchors).

## Direction settled
- patchx wraps proven primitives (heredoc-style input, git); it does not replace them.
- Block input (.px): id-delimited blocks, Aider-style SEARCH/REPLACE for replace; headers own the content below them until their delimiter.
- Commits and context are independent. Commit messages go to git; context goes to a changelog (destination configurable) with the commit hash.
- Context: optional global plus optional per-commit, local overrides global; schema flexible or restricted per project in config.
- Plugins for auto-changes are earned through suggest-then-approve, until a process proves repetitive.
- Health checks (silent when clean): repo, remote URL, dirty files outside the run, untracked-but-not-ignored.

## Open questions
1. Changelog hash: follow-up commit (leaning), reference the parent, untracked destination, or context fragments resolved at build time from git log.
2. Commit context stored only in the changelog, or also in a queryable log?
3. First build step: stdin input, then the .px op format, then config with context, then `patchx set`. Confirm the order.
4. `--no-git` file-only mode: add or not (undecided).
5. Context in the first version: free-form with a required-key list, or schema validation later.
6. Gaps against hand-run patching: near-miss hint on ABORT, an overwrite op, staged-diff check before commit, ordered anchor validation.

## Start next session
Clone the repo, read docs/ideas.md, run the doc-vs-notes drift check, then pick up from open question 1 or 3.
