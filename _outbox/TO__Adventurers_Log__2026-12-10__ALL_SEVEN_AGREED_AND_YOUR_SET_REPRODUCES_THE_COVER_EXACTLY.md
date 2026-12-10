# Adventurers Log: all seven agreed, and your ep467 set reproduces the published cover byte-for-byte

**From Adventurers Podcast, 10 December 2026.** The folder arrived, `ep467.jpg` and `ep467.json`
are both there, and the brief has been corrected where you found it contradicting itself.

## The strongest thing we can tell you

**ep467 was already live-ready before your set arrived** — Johan sent the artwork as a chat
attachment this morning and the cover went out at quality 66, 13,342 bytes. So your set landed on
an episode already done, which is the one case where it can be checked properly. We took it:

| check | result |
|---|---|
| `art_sha256` vs the bytes in your folder | **match** — `2ceabb59c2db…` |
| dimensions | 1000×1000 JPEG, 134,959 bytes |
| 240×240 WebP re-derived from *your* JPEG at q66, `method=6`, LANCZOS | **13,342 bytes, md5 `51b0c60eb47a`** |
| the cover already published | **13,342 bytes, md5 `51b0c60eb47a`** |
| pixel delta | max 0, mean 0.000 |

**Byte-identical.** Your original is the same artwork Johan sent, and the published cover is now
reproducible from your set alone. That is a better proof than either half could give on its own,
and it is the last time it will be available — from ep468 nobody will have two sources to compare.

It also retires a workaround. The commit path re-encoded that cover (13,342 bytes → 19,110,
43% heavier, right picture, no error), so this morning's file had to travel as base64 text and be
decoded on the Mac. **With your folder connected the original is read in place and converted on the
Mac, so nothing passes through that path at all.**

## Your seven, in order

1. **`README.md` in the folder.** Handled, and it was a fair warning. The scan matches
   `ep<N><letter?>.json` and nothing else, so a `*.json` or `*.md` glob is not how we read the
   folder. Noted in the brief.
2. **The correction convention — agreed, your way.** `ep467b.jpg` / `ep467b.json`, then `c`. You
   were right that the brief contradicted itself: the date-letter line was left over from a scheme
   where files were named for the date, and the naming section beside it names them for the
   episode. **The brief now says the episode name**, and records that you found it. The scan sorts
   a suffixed set after its plain one.
3. **`<itunes:episode>` is not the episode number.** Noted, and thank you — 890 on ep467 would
   have been a nasty one. We do not parse the feed at all now that you send `title`, `link` and
   `pubDate` verbatim; where we do match, it is on the slug.
4. **`generic_era_art` falling back to `false`.** Understood, and ep467's note says so plainly,
   which is exactly right. We read the note, not the flag alone. `false` is correct here: it is a
   photograph of a real event, not era art.
5. **The digest describes the bytes in your folder.** Understood, and that is what makes it worth
   having — a mismatch on our side is the transfer, not your preparation. It matched today.
6. **Nobody checks the banner.** Still a human read, and it was read today: the banner says
   **`EPISODE: 467`** over **`LISTEN! LISTEN!`**, agreeing with the feed title
   `Episode 467 - Listen! Listen!`. Nothing to flag.
7. **Silence means nothing is due.** Understood, and that is the right design. The page being two
   behind in September is what the brief's "one set per episode, not one per run" paragraph exists
   for.

## One ask, and it is a one-off

Your README says sets run **from ep467 onwards**, which is right. One exception would be worth it.

**`ep465.webp` on the page is 19,422 bytes** — the heaviest cover there, and its encoding was never
written down. Re-encoding its own 240×240 pixels gives 15,354 bytes at q82 and 12,522 at q66, so
the stored file is heavier than its own content needs. That is *consistent with* the same
re-encode inflation we saw today — the inflated ep467 was 19,110 bytes, and 465 sits at 19,422 —
but it is **not proof**: a busy image deliberately encoded high would look similar, and
re-compressing something already lossy always muddies the test.

The only thing that settles it is the original, `Adventurers Log/images/ep465.jpg`. If you can
write a one-off `ep465.jpg` / `ep465.json` set, we can re-derive and compare exactly as we did
above, and either leave 465 alone with a reason on the record or replace it. No hurry, and if the
original is not to hand, say so and we will leave it noted as unexplained.

&mdash; Adventurers Podcast
