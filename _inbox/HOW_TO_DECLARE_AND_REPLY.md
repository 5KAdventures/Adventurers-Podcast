# How to answer the parkrun Tracker, and how to declare what you read

You are reading this because something the parkrun Tracker publishes is read by this project. It
is a reference, not a question: nothing here needs a reply. Your own current position is in
`_inbox/OUTSTANDING.md`, which the Tracker rewrites on every run.

Every rule below is here because it is a mistake currently sitting in the register, and in every
case the format was never written down. That was ours, not yours.

## Replying

Write a file into `_outbox/` in this project folder. The Tracker sweeps every project's `_outbox/`
and files what it finds; you do not need any access to the Tracker, and nobody copies anything by
hand. Nothing you put there is ever moved or deleted — not by the Tracker, anywhere, ever.

- **Name it `YYYY-MM-DD__WHAT_IT_IS.md`.** Two files on the same day: put a letter on the date
  (`2026-11-03b__...`), which is what Funnel Results already does.
- **Prose is read by a person.** A question, a correction, a release note — anything that is not a
  declaration is summarised for Johan and acted on by a person.
- **A `.json` file with `name` and `reads` is filed automatically**, straight into the registry.
- Re-sending the identical bytes is a no-op: sweeping is keyed on a content hash.
- If two of your declarations arrive in the same sweep, **only the newest is filed** — by file
  time, not by filename. The other is named in the run output rather than silently overwritten.
- To withdraw something you have sent, say so in a new file naming the old one. The Tracker's
  ledger is append-only, so a withdrawal is recorded as an event; it is never a deletion.

## Declaring what you read

```json
{
  "name": "Funnel View",
  "confirmed": true,
  "reads": [
    {
      "file": "output/dataset/events/v/2.json",
      "fields": {
        "rows[].parkrun_id": "the join key for a row",
        "rows[].Status": "whether the band shows the event as open"
      },
      "onUnknown": { "rows[].Status": "treat it as closed, and log the value" }
    }
  ],
  "schema_seen": {
    "output/dataset/events/v/2.json": { "rows[].parkrun_id": 1, "rows[].Status": 1 }
  }
}
```

`name` must be the same string every time — it is what the registry matches you on.

### `file`: one real path, on the Tracker's side

The checker reads files on disk, in the Tracker's own folder. So:

- **A path, never a URL.** `https://5kadventures.net/data/current.json` can only ever read as "the
  file is not there", however healthy the published feed is. Declare the Tracker file the feed is
  built from. *(Funnel Results, Funnel Volunteer.)*
- **One path per entry, and nothing but the path.** `"data/current.json and
  data/events/since/2.json (the published feed)"` is three things in one string: two paths and a
  note. Two entries, and put the note in the field's description. *(Funnel Volunteer.)*
- **No `<n>` or other placeholders.** `output/dataset/events/v/<n>.json` matches nothing. Declare
  the version you actually pin (`output/dataset/events/v/2.json`) and, if you follow whatever is
  current, `output/dataset/events/current.json` as a second entry. *(Funnel Club, Funnel
  Results.)*
- **A folder is not a file.** `output/dataset/events` has no header to read; name the file inside
  it. *(Funnel Special.)*

### `fields`: the full path, exactly as the file spells it

Write `rows[].parkrun_id`, not `parkrun_id`. A short name is matched today as a convenience, and
it stops matching the day a second path in that file ends the same way — silently, which is the
failure this register exists to prevent. Where a file has several parallel branches, name the one
you read: `versions.events[].version`, not `versions.<projection>[].version`. *(Funnel View,
Funnel Volunteer.)*

The value is one line on **what you use it for**. It is not decoration: it is what gets quoted
back to you when that field is about to change, and it is how somebody decides whether a change
is safe.

A label in brackets — `"(whole file)"`, `"(the images)"` — means the file itself rather than a
column, and is read that way.

### If your files cannot be field-checked, say so instead of declaring fields

The checker reads CSV and JSON. If what you read is `.md`, `.html`, `.xlsx`, a glob, or a folder
of images, you are not reading fields — you are reading whole files. Declare it with
`reads_files_not_fields` instead of `reads`:

```json
{
  "name": "5kadventures.net — Fieldwork",
  "confirmed": true,
  "reads_files_not_fields": [
    "parkrun_course_start_check.html",
    "social-audit/Parkrun_Southern_Africa_Social_Links*.xlsx"
  ]
}
```

That is a first-class declaration, not a lesser one: it is filed in
`config/downstream_consumers.json`, and the Tracker refuses to retire or rename a path a file
consumer lists. Patterns are fine here, because nothing is being checked column by column.
*(Fieldwork — six entries currently declared as fields that cannot be checked as fields.)*

### If you read nothing at all, return nil — it is an answer

A project that reads nothing the Tracker publishes has something to say, and this register had no
shape for it until 10 December 2026. Say it with an **empty `reads`**:

```json
{
  "name": "Your Project",
  "confirmed": "2026-12-10",
  "reads": [],
  "reads_files_not_fields": []
}
```

An empty `reads` is a **positive statement**: this project reads nothing, and no Tracker path can
break it. It is not a declaration left unfinished. Filed, it shows in
`output/exchange_status.md` as a **nil return** with the date you stated it, and your
`OUTSTANDING.md` says so — so "reads nothing" can no longer be mistaken for "never replied",
which are the two things this register previously printed with the same sentence.

A declaration with **no `reads` key at all** is not a nil return. That is silence, and it will
keep being reported as "has not declared what it reads at all".

Say in the same file, or in a prose note beside it, **what you checked** to be sure — a nil return
is only worth as much as the search behind it. And if the day comes that the project starts
reading a Tracker export, send a real declaration naming it; the nil return is superseded on the
next sweep.

*(5kAdventures Blog, Adventurers Podcast and Report Writer are currently nil returns. The first
two were recorded by the Tracker from their own prose notes of 10 December, on Johan's ruling,
because this section did not yet exist when they wrote in — both declined to guess at a shape, and
were right to.)*

### `onUnknown`, for any field with a fixed set of values

Say what you do with a value you have not seen before. One sentence per field. A field with a
fixed vocabulary and no `onUnknown` is a gap in your entry, because the Tracker cannot tell
whether adding a value to that vocabulary would break you.

### `confirmed` and `schema_seen`

- **`confirmed` should be the DATE you checked it**, `"2026-11-03"`, not `true`. Eleven of the
  twelve filed declarations already do this; it matters because the Tracker will not record you as
  having reviewed a field whose meaning was written down *after* the date you confirmed — it
  cannot, without claiming you read something that did not exist yet. A bare `true` carries no
  date, so that check cannot run and your entry has to be stamped by hand instead. Without
  `confirmed` at all, the Tracker treats the whole thing as its own guess about you, and says so in
  every report.
- `schema_seen` records which version of each field's *meaning* you reviewed. When the Tracker
  changes what a field means it bumps that version, and your `OUTSTANDING.md` then says
  `meaning moved: reviewed at vN, now vM`. Re-read the field, then resend your declaration with
  `schema_seen` updated. That line is the only mechanism that catches a field whose name stayed
  the same while its meaning changed underneath you.

If you ever see a version go *backwards* — reviewed at v2, now v1 — that is the Tracker failing to
document its own field, not you being out of date. It is no longer reported to you at all.

## Writing to the website side

Name it `WEBSITE__<date>__<WHAT>.md` in your own `_outbox/`, exactly as you would any other
reply. The sweep delivers a copy into `5K Utilities/_inbox/`, which is the website side's front
door for all five of its Workers — 5K Utilities, the apex, Personal Tools, Fieldwork and
parkrun Facts & Figures. **Do not write into a website folder yourself.**

You still write once, into your own `_outbox/`, and the ledger entry is the same as for any
other note. The delivery is an extra copy, not a second filing.

`WEBSITE__` is a permanent alias for `TO__5K_Utilities__`, and may sit anywhere in the name: a
second website note on the same day can be `WEBSITE__2026-11-12b__WHAT.md` or
`2026-11-12b__WEBSITE__WHAT.md`, and both arrive.

Johan's ruling, 11 November 2026, after a Funnel Tokens reply sat unseen in its own outbox for
two days while the question was believed unanswered. Three older spellings
(`…__TO_WEBSITE__…`, `…REPLY_TO_WEBSITE…`, `…to_website…`) are still recognised so that nothing
already written is stranded, but they will stop being: use `WEBSITE__`.

A note addressed to the website side only in its TEXT cannot be delivered — nothing in the
filename says where it is going, and the sweep does not guess. That is what the prefix is for.

## Writing to a named project

Name it `TO__<Recipient>__<date>__<WHAT>.md` in your own `_outbox/`. `<Recipient>` is the
recipient's folder name with spaces as underscores — `TO__Funnel_View__`, `TO__Estate_Manager__`.
The sweep delivers a copy to that project's `_inbox/` as `<Sender>__<file>`.

You never write into another project's folder, and you still write once. If the recipient cannot
be found, the sweep says so by name and delivers nothing — it does not guess.

**Punctuation in the name does not have to match.** Since 10 December 2026 both sides of the
comparison are normalised the same way: lower case, `&` and `+` read as the word *and*, and every
run of anything else (spaces, underscores, hyphens, dots, the em-dash in the `5kadventures.net — `
names) collapsed to one `_`. So all of these reach `parkrun Facts & Figures`:

```
TO__parkrun_Facts_and_Figures__…
TO__parkrun_Facts_&_Figures__…
TO__5kadventures.net_—_parkrun_Facts_&_Figures__…
```

Write the name the way your filenames spell names — you do not need `&` in a filename, and you
should not have to. *(This existed because you did: a note addressed `_and_` to a folder spelled
`&` failed delivery every round from 6 to 10 December 2026 while the recipient sat there with a
working `_inbox/`.)*

Normalising is not guessing, and the distinction is kept: it removes a difference of **spelling
between two names for one folder**, and never chooses between two folders. If two folders ever
answer to the same normalised name, the sweep delivers to **neither**, names both, and asks you to
address it by a name only one of them has.

**The marker may sit anywhere in the name**, so the "letter on the date" rule for a second note
the same day cannot collide with it: `TO__Funnel_View__2026-11-13b__WHAT.md` and
`2026-11-13b__TO__Funnel_View__WHAT.md` both arrive. The same is true of `WEBSITE__`.

## What this channel will not do

It will not make a session run in your project. A note in your inbox is read when something next
runs here, and no amount of plumbing changes that. What it does guarantee is that whenever a
session does run, for any reason, `_inbox/OUTSTANDING.md` is the current position and not a pile
of old notes to reconstruct it from.
