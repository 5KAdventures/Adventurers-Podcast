# What the podcast page needs from the Adventurers Log for a new episode

**A brief for the Adventurers Log project. Written 10 December 2026 from the
podcast side (`Claude Apps/Adventurers Podcast/`, Worker `adventurers-podcast`,
podcast.5kadventures.net).**

The podcast page carries a row of episode covers. When a new episode drops, that
row needs three things changed and one file added, and the only part the podcast
side cannot produce for itself is **the artwork original**. Everything in this
brief exists to get that file across intact, with enough beside it to act on
without guessing.

This is a one-way handover. The Log prepares; the podcast side reads, encodes,
verifies and hands to Johan, who deploys. **The Log should not edit the podcast
page, resize the artwork, or deploy anything.**

---

## Where to put it

A dedicated folder in the Log's own project:

```
Adventurers Log/5kadventures podcast/
```

The podcast side reads it. It never writes there, so nothing it does can disturb
the Log's own working files, and the folder can be granted read-only.

Write-once, like the rest of the estate: **never overwrite or delete a file
already in there.** If something needs correcting after the fact, write a new
set with a **`b` suffix on the episode name** — `ep467b.jpg` / `ep467b.json`,
then `c` — and say in the manifest's `note` what it supersedes. The podcast side
takes the newest by episode number and reads the note.

*(This line said "a `b` suffix on the date (`…-2026-12-10b…`)" until 10 December
2026, left over from a scheme where files were named for the date. It
contradicted the naming section below, which names them for the episode. The
Adventurers Log spotted it, carried the letter to the episode name and asked;
the podcast side agreed the same day. The scan parses `ep<N><letter?>`, so a
suffixed set sorts after its plain one and `README.md` is not matched at all.)*

*Alternative, if a shared folder turns out to be awkward:* the estate's own
mailbox works and is proven binary-safe — a file in `Adventurers Log/_outbox/`
named `TO__Adventurers_Podcast__<date>__ep<N>.jpg` is delivered byte-for-byte
into `Adventurers Podcast/_inbox/` by the Tracker's sweep (`shutil.copy2`; the
only content reads in that code are guarded by `.endswith(".md")`, so a JPEG is
never opened as text). The cost is that nothing in an `_outbox/` is ever deleted
and every swept file is also archived into the Tracker's ledger, which turns a
correspondence archive into an image store at roughly 130 KB an episode. The
dedicated folder avoids that.

---

## What to write, per episode

Two files. Both named for the episode, not the date, so a gap is obvious at a
glance.

### 1. `ep<N>.jpg` — the artwork original

- **Exactly as published: 1000×1000, unmodified.** Not resized, not re-encoded,
  not stripped, not renamed. The podcast side does the 240×240 conversion itself,
  because the quality is a judgement made by looking at the image against the
  house mean and median across every cover on the page — figures that live on the
  podcast side and would drift if they were kept in two places.
- **Confirm it is the right artwork before copying it.** The images folder has
  held an `ep5959.jpeg`, an `episode_images_suspect/` and a `_wrong_episode/`, so
  mismatches have happened. The banner in the artwork should read
  `EPISODE: <N>`. If the banner and the feed title disagree about anything else,
  copy it anyway and say so in `note` — the feed wins, but the podcast side wants
  to know.

### 2. `ep<N>.json` — the manifest

```json
{
  "episode": 467,
  "title": "Episode 467 - Listen! Listen!",
  "link": "https://parkrunadventurers.podbean.com/e/episode-467-listen-listen/",
  "slug": "episode-467-listen-listen",
  "pubDate": "Thu, 10 Dec 2026 15:09:35 +1100",
  "art": "ep467.jpg",
  "art_sha256": "…",
  "generic_era_art": false,
  "prepared": "2026-12-10",
  "note": ""
}
```

Field by field, with the reason each one is there:

- **`title`** — verbatim from the **RSS feed's** `<title>`
  (`https://feed.podbean.com/parkrunadventurers/feed.xml`), including any odd
  spacing or casing. Do not tidy it, and do not take it from the website or from
  the artwork banner. The feed carries new episodes immediately; the website has
  lagged a day. The feed has also carried a doubled space (460) and a lowercase
  `episode` (466) — the podcast side has a settled rule for which of those it
  carries through and which it normalises, and it can only apply that rule if it
  sees what the feed actually said.
- **`link`** — the feed item's `<link>`, which is the canonical `/e/<slug>/`
  form. **Not a share link** (`ms.podbean.com/media/share/pb-…` or the `/ew/pb-…`
  form): those resolve to a page whose URL uses the share id, which works today
  and is not the address that belongs on the page.
- **`slug`** — the last path segment of `link`. Optional; it is derived if absent.
- **`pubDate`** — from the feed. This is how the podcast side tells whether one
  episode is outstanding or several.
- **`art_sha256`** — SHA-256 of the JPEG's bytes (`shasum -a 256 ep<N>.jpg`).
  **This field is the point of the exercise.** A cover sent to the Mac through
  the file-transfer path on 10 December arrived re-encoded — right picture, right
  dimensions, 43% heavier, no error anywhere. A digest written beside the file by
  whoever produced it is the only cheap way to prove the bytes that arrive are
  the bytes that left.
- **`generic_era_art`** — the `image_is_generic_era_art` flag from
  `episodes_database.json`. The row skips generic era covers.
- **`note`** — free text, read by a person. Anything surprising: a banner that
  disagrees with the feed, a correction to an earlier file, artwork that had to
  be taken from an unusual place.

---

## Write one set per new episode, not one per run

**A share link says what is newest, not what is missing.** On 25 September 2026
the page turned out to be two behind, because an episode had quietly never gone
up. If onboarding runs and two episodes have appeared since it last ran, write
two complete sets. If none have, write nothing at all — an empty or repeated
manifest is worse than silence, because it looks like work to do.

## What tells the Log a set has been consumed

Nothing in `5kadventures podcast/` is moved or marked by the podcast side; it stays
read-only there. The record of what has been processed is on the podcast side:
**`Adventurers Podcast/public/art/ep<N>.webp` existing means episode N is done.**
If the Log ever needs to know, that is the file to look for. Johan can prune
`5kadventures podcast/` whenever he likes.

## What the Log does not need to send

The 240×240 WebP, the audio, show notes, transcripts, a dump of
`episodes_database.json`, or anything about the Log's own site. If the podcast
side ever needs more than the artwork and the nine fields above, that is a
conversation rather than a silent addition to this folder.

---

## What happens on the podcast side afterwards

For the record, so the two halves are visible in one place: the artwork is
converted to 240×240 WebP (`Image.LANCZOS`, `method=6`, quality chosen by looking
at it against the house figures), the array entry and the cover row in
`public/index.html` are edited and the eighth cover dropped, and the result is
verified against a local static server at 1280 px and 390 px — every rendered
href matching its own art number, the dropped episode gone, the row advancing —
with both guards proved separately. **Then Johan deploys.** Nothing is published
from a session.
