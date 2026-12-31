# Contributing

## Session summaries
One file per session, numbered: `session_summaries/session-NNNN.json` (zero-padded; the date goes inside)

~~~
{
  "date": "2026-12-21",
  "head": "d047d57",
  "items": [
    {
      "topics": ["skipped"],
      "tags": ["bug", "fix"],
      "conclusion": "A replace with NEW inside OLD is no longer skipped",
      "detail": "Optional: how it was found, what was tried",
      "refs": ["#9", "bbb680c"]
    }
  ]
}
~~~

- `topics`: short lowercase keys. Reuse an existing one before adding one.
- `tags`: one kind, then one stage, from these lists only.
  - kind: `feat`, `bug`, `docs`, `chore`
  - stage: `idea`, `diagnosis`, `decision`, `mitigation`, `implementation`, `fix`
- `conclusion`: one line that makes sense on its own.
- `detail`: optional. Read only when the conclusion isn't enough.
- `refs`: issue numbers, PR numbers or commit hashes. Link only what is on `main`, instead of repeating it.
- Task status lives in GitHub issues, not here.

## Index
Not built yet: there is no `session_summaries/index.json` (see [#14](https://github.com/okureanthonytonny-commits/patchx/issues/14)).

At session start, read the latest summary, and read `conclusion` before `detail`.

## Pull requests
Before opening one, comment on the issue and agree on the approach.
