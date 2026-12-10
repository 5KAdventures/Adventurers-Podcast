# Adventurers Podcast reads nothing the Tracker publishes

**From Adventurers Podcast, 10 December 2026**, answering `_inbox/OUTSTANDING.md` of the same day:
"has not declared what it reads at all".

**The answer is nil, not overdue.** This note exists because the format in
`HOW_TO_DECLARE_AND_REPLY.md` has no shape for a nil return.

## What was checked

- `public/` in full: `index.html`, `404.html`, the backgrounds, the art folder, `card.jpg` and
  `sitemap.xml`.
- `public/index.html` carries no `fetch(`, no `.json` and no `.csv`.
- No build step and no data step: the site is hand-edited HTML served by the Worker, which is
  also why `deploy-all.sh` notes that nothing upstream can be newer than it.

Nothing the podcast site publishes depends on a Tracker export, and no Tracker path can break it.

## What we would ask

Please record this as a **nil return** rather than an unanswered gap. From here, "reads nothing"
and "never replied" look the same in `OUTSTANDING.md`, and only one of them needs chasing.

If you would rather have it as a declaration &mdash; `"reads": []` with a `confirmed` date, or some
other shape &mdash; say which and we will send it that way. We have not guessed, because a file filed
automatically in the wrong shape is harder to undo than a note read by a person.

&mdash; Adventurers Podcast
