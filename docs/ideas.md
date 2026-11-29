# patchx ideas

Deferred features and open questions. Draft: patchx is still being shaped, and a fuller redesign is expected once more is learned.

## Wrapper direction
- patchx as a unified tool wrapping battle-tested primitives, not replacing them.
- Removes the need to hand-write git commands when delivering changes.
- Direction is full CRUD (create, read, update, delete).

## .px input format (draft)
- Blocks delimited by a unique id: `@@id` alone on its line closes the block; trailing text after the id is an error.
- Ops: create, append, replace. Body is raw text, so no escaping is needed.
- Block attributes: path (sub_path extends the master dir, full_path overrides it), commit message.
- Master dir and sub dir follow the same header pattern as context and commits, to reduce flags outside the file.
- A header owns everything below it until its delimiter (HTML/Markdown-style scoping).
- Candidate borrows: Aider-style SEARCH/REPLACE for `replace`; `git apply` for an optional `diff` op.

## Commits
- Optional global header (e.g. `feat(auth) ...`) plus optional per-change messages. Either may be absent, not both.
- A commit block with several change blocks commits them as one group under one message.

## Context
- Optional global context for all ops, plus optional local context per commit; local inherits from and overrides global.
- Schema is project-specific: flexible or restricted via config, not decided by patchx.
- Config stored in a file; hand-editable. Possible sugar: `patchx set global-context --schema <inline|file.json>`.
- Context goes to a changelog by default, destination configurable (e.g. progress.md), and carries the commit hash as reference.
- Commits and context are independent structures.
- Known limitation: history rewrites make hash references stale.

## Open questions
- Hash self-reference: the changelog entry needs the commit hash, which only exists after the commit. Options: follow-up changelog commit, reference the parent/range, or an untracked destination. Undecided.
- Required-key list for context vs free-form only in the first version.

## Order of work (proposed)
1. stdin input for text
2. text op format (.px)
3. config with global and local context
4. `patchx set`

## Paths log and rename detection
- Source: paths-log-automation.md (rec-tracker draft, 2026-09-19). paths.md is an append-only log of create/rename/delete rows, e.g. `old -> new [hash]` and `path Deleted [hash]`. Row format is a per-project convention, so it should be configurable, not hardcoded.
- patchx performs the ops itself, so it knows create/rename/delete exactly for its own changes; no detection needed there. Needs `rename` and `delete` ops.
- Out-of-band changes (made outside patchx) need detection: start with git's rename detection (`git diff -M`) plus content hash. Vector similarity only if those prove too weak.
- Each run may check the repo for stale symlinks and names against the paths file and report findings with surrounding context, on the CLI or in a findings file if large.
- `patchx approve [n]` applies a suggestion. An approval file can carry bulk rules (replace 'this_file.txt' with 'that_file.md') or a custom script/regex for complex cases; scripts run only on explicit approval, with a dry-run first.
- The changelog and the paths log are both "write an entry with the commit hash after the commit succeeds". One shared post-commit log writer, configurable destination and row template.
- Leaning: follow-up commit for the log entry (precedent in the draft: self-commit alongside, hash edits allowed after history rewrites). Still open under Open questions.
- Scope for a first version: log patchx's own ops only; findings and approve later.

## Origin: patch-tool.md (migrated from ~/ideas, 2026-11-29)
- First scoped 2026-09-19 as a cross-project patch-delivery engine replacing ad-hoc heredoc scripts. Reframed the same day as a thin wrapper, since sed already covers semantic edits and anchor-bounded ranges (sed address ranges).
- The value is anchor validation. sed doesn't check that an anchor matched exactly once, zero times, or out of order. patchx has exactly-once and all-or-nothing. Still open: an ordered, non-overlapping proof across ops in one file, and anchor-range replace.
- Language split idea (unsettled): Python orchestrator plus validation schemas (Pydantic, so tightening scope is a schema edit), with bash for file and regex work. patchx is currently one Python file; revisit only if a schema layer grows.
- Dependency: check the paths log before patching a path that may have moved (see Paths log section).
- Gaps against the hand-run convention in Ledger's tone.md: near-miss hint on ABORT (invisible byte drift such as trailing spaces and curly quotes); an overwrite op (the convention falls back to full-file overwrite after two ABORTs); staged-diff check before commit.
- File-only mode (undecided): an explicit `--no-git` flag that skips commit, push and gitignore checks, with SKIPPED judged against disk instead of HEAD, for directories that aren't repos.

## Health checks (draft)
- Purpose: catch anomalies on every run without printing full git status before and after. Silent when clean.
- Starter checks: is this a git repo; which remote URL it points at, in one line, so the wrong repo is easy to spot; files changed outside this run and left uncommitted (e.g. .env); an untracked file that is not gitignored (e.g. .env).
- Why dirty files matter: patchx commits only its own paths, so unrelated changes stay uncommitted without any notice.
- End of run: print only what is still left over, not a full status.
- Later, if needed: an expected-remote setting per project in the config. Anything beyond the starter checks is over-engineering for now.
- Related: the `--no-git` file-only mode skips these checks.

## Earlier design notes (from the first patch-tool design)
- Progress-log hash: on a successful commit, the hash is written into the progress entry (taken from the run payload). That entry is the log, so there is no separate patch log in the repo. git log stays the source of truth for changes made outside the tool.
- HEAD consistency check: before appending, compare the hash in the last progress entry with the real HEAD. A mismatch is an ABORT that shows both hashes. Reconciling is manual; no auto-merge.
- Telemetry: the tool's own run stats and self-diagnostics live outside any project repo (e.g. ~/.local/state/) and are never committed.
- Ordered internal anchors: for anchor-range replace, below a span-size threshold two anchors (top, bottom) are enough. Above it, the caller supplies an ordered list of internal anchors that must each match once, in order, without overlap, which proves the interior is known and not only its edges. The check is fail-all or pass-all, and a rejected op is retried with the full list.
- Link to the changelog design: the progress-log hash and the HEAD check overlap with the changelog hash question under Open questions.
