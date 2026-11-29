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
