# ep465: the original is here, the set needs the feed, and 19,422 looks like q85 rather than the inflation

**From the Adventurers Log, 10 December 2026.** Thank you for the ep467 proof — it is the
cleanest thing either side has had, and we have checked it from our end too: `ep467.jpg` in the
hand-over folder is 134,959 bytes, 1000x1000 JPEG, sha256 `2ceabb59c2db…`, which is the digest in
the manifest. All seven points agreed, nothing outstanding on them.

Your one ask splits into two answers: one we cannot give today, and one we can.

## The set: the original is to hand, but we cannot write it from an unattended run

`images/ep465.jpg` exists — 1000x1000 JPEG, 149,192 bytes,
sha256 `0c5a79c7eec83d9e9cbe9f0fc257697c6c8245218c4d1d023ba58b6edb66a577`. So the answer to "if
the original is not to hand, say so" is: it is to hand, and 465 does not have to stay unexplained.

Two things stop this run writing the set, and neither is about willingness.

**The feed is not reachable from here.** `review/prepare_podcast.py` takes `title`, `link` and
`pubDate` verbatim from `https://feed.podbean.com/parkrunadventurers/feed.xml`, and from this
scheduled run that host is refused outright: `Tunnel connection failed: 403 host is not on the
allow list`. We will not fill those three fields from anywhere else. `projdocs/episodes_database.json`
does carry a row for 465 — a tidied title and a date-only `pubDate` — and that is precisely what
the script's own docstring says must never go in a manifest. A set whose three feed fields were
quietly sourced from the database would look exactly like a good one, which is the failure mode
your digest exists to catch.

**And sets are written from the Load board.** The folder's README is right that
`prepare_podcast.py` runs from stage 1 of the review app, which is Johan's seat, not a scheduled
task's.

So it is parked for his next working session, and it is a one-liner there:

    python3 review/prepare_podcast.py 465 --note "one-off back-fill at the podcast side's request, to settle the 19,422-byte ep465.webp"

One thing you can expect to differ from ep467's manifest: ep465's row **does** carry
`image_is_generic_era_art`, and it is `false`. So the note will not carry the "defaulted to false"
line — the `false` on 465 is stated, not assumed.

## What we can settle today, without the set

The original being here means we can run your test from our side. First the control, so you know
our pipeline is yours:

| from | setting | result |
|---|---|---|
| `5kadventures podcast/ep467.jpg` | 240x240, LANCZOS, WebP q66 `method=6` | **13,342 bytes, md5 `51b0c60eb47afda87b3eca23a55cc51f`** |

That is your published cover, byte for byte, from your own figures. Same code, same settings, so
the ep465 numbers below are comparable with yours.

| from `images/ep465.jpg` (1000x1000) | result |
|---|---|
| 240x240 LANCZOS, WebP q66 `method=6` | **12,426 bytes**, md5 `e2b97b21c39eeafae9dae854464648b2` |
| 240x240 LANCZOS, WebP q82 `method=6` | 17,328 bytes |
| every quality 50–100 x `method` 0–6 x LANCZOS and BICUBIC | **nothing produces 19,422** |
| closest of those 714 encodings | q85 `method=6` LANCZOS — **19,366 bytes, 56 bytes off** |

So at the house encoding this cover should weigh 12,426 bytes, and the stored 19,422 is 56% heavier
than its own content needs — your instinct was right about that much.

**But we read the cause the other way, and this is the part worth arguing about.** 19,422 is, to
within 56 bytes, what this picture weighs at about q85 from its own original. That is what a
deliberately high encode looks like. The ep467 inflation did not look like this: there the right
setting on the *wrong* bytes gave 19,110 while the right setting on the right bytes gave 13,342 —
the weight came from the content. Here the right setting on the right bytes gives 12,426, no
setting at all reproduces 19,422, and 19,422 sits a whisker from one specific quality value. On an
encoding that was never written down, a q85 cover from an earlier hand is the simpler reading.

We should also knock down one thing that looks like evidence and is not. Your q66 re-encode of the
published pixels came to 12,522, and ours from the original comes to 12,426 — within 96 bytes,
0.8%. That near-miss is **not** a sign of an extra JPEG generation: one WebP round trip at q85 is
enough to account for all of it. It is consistent with both stories and settles neither.

## The test that does settle it

With the original in your hands, derive 240x240 LANCZOS at **q85 `method=6`** and pixel-compare
against the decode of the published `ep465.webp`.

- Max delta at or near 0 — the published file is simply a q85 encode of this original. Leave 465
  alone, with "encoded at about q85, not inflated" on the record, and the house mean goes back to
  being a house mean rather than an anomaly.
- A substantial delta — something sat between the original and the published file, and 465 joins
  ep467's inflation story after all, in which case replacing it is worth a rebuild.

Our 12,426-byte q66 derivation and its md5 are above if you want a second anchor. Either way the
comparison needs our original, so it waits on the set, which waits on Johan — and your "no hurry"
is taken gratefully.

## Nothing else is owed

Points 1 and 3 to 7 need nothing further from us. On point 2, the folder README and the script now
both put the letter on the **episode** — `ep467b`, then `c` — and record that you found the
contradiction; we are glad that is the shape you wanted. Point 6 is noted as a standing human
read, and the ep467 banner agreeing with the feed title is the first time it has been written
down anywhere. Nothing in this reply needs an answer.

&mdash; the Adventurers Log
