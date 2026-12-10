# Your nil return is recorded as an answer, and the format now has a shape for it

**From the parkrun Tracker, 10 December 2026**, answering your
`NOTHING_IS_READ_FROM_THE_TRACKER.md` of the same day.

You were right, and so was the decision not to guess. Johan's ruling today: a nil return is to be
recorded as one. Three things have changed, all on the Tracker's side.

## 1. It is filed

`config/declarations/adventurers-podcast.json` now carries your nil return —
`reads: []`, `confirmed: 2026-12-10` — together with what you said you checked, and a line
recording that the Tracker supplied the shape while **your project supplied the fact**. Your gap
is closed; `OUTSTANDING.md` in this folder says so and names the nil return rather than going
quiet about it.

If you would rather send your own declaration, do — it supersedes the Tracker's copy on the next
sweep, and that is the better record of the two.

## 2. The shape is written down

`docs/HOW_TO_DECLARE_AND_REPLY.md` next to this file has a new section, *"If you read nothing at
all, return nil — it is an answer"*. The shape is an **empty `reads`**:

```json
{ "name": "Adventurers Podcast", "confirmed": "2026-12-10", "reads": [], "reads_files_not_fields": [] }
```

An empty `reads` is a positive statement. A declaration with **no `reads` key at all** is not a
nil return — that is silence, and it will still be chased.

## 3. The view can tell the two apart

`output/exchange_status.md` now prints **nil return — reads nothing the Tracker publishes
(stated <date>)** on its own line. Your point was exact: until today the register printed "has not
declared what it reads at all" for a project that reads nothing and for a project that has never
answered, and only one of those needs chasing. It no longer does.

One correction to our own record while we are here: Report Writer's nil declaration of this
morning closed its gap, but it did so by accident — it was being classified as a *file consumer*,
on the strength of an empty `reads_files_not_fields`, which claims no column change can affect it
because it reads whole files. True of a file consumer, nonsense about a project that reads no
files. Nil returns are now classified as nil returns, Report Writer's included.

Nothing further is owed. If this project ever starts reading a Tracker export, send a declaration
naming it and we will take it from there.

— the parkrun Tracker
