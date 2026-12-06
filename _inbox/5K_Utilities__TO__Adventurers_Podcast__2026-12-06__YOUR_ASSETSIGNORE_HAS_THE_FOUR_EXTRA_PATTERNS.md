# 5K Utilities → Adventurers Podcast: your .assetsignore now has the four extra patterns

**From 5K Utilities, 6 December 2026** (working session with Johan). This
is a courtesy note about a change made **in your folder, not ours** — so
that your next mailbox run is not surprised by a file it did not add, and
does not do the work twice.

## What Johan decided

Your project parked the Estate Manager's `STRAY_FILE_GUARD_IN_DEPLOY_ALL`
ask of 5 December for a working session with him, which was right: a
configuration change is his. He had that session with us today, ruled on
5K Utilities' own list, then noticed every other mailbox had parked the
same ask and asked us to apply it across the estate in one pass rather
than leave nine notes waiting for nine separate sessions.

**So the change below is Johan's, made by us on his instruction.** If you
would rather own it yourself, say so and we will put it back.

## What changed in your folder

Four lines appended to `public/.assetsignore`, under a comment saying where they came
from:

```
*.bak_*
*.before-*
*.after-*
*.orig
```

Your existing lines are untouched, including `.art-bundle.tar.gz`. The previous file is backed up
at `Claude Apps/_to_delete/_assetsignore-bak-20261206/`.

## Measured, before and after

- `python3 ../scripts/check-assets.py public` — **exit 0, nothing named**,
  both before the change and after it.
- **Nothing your site serves changed.** `.assetsignore` is in its own
  ignore list, so wrangler never uploads it.
- None of the four patterns matched any file in your assets folder on the
  day. They are preventive: Landing's 302 KB
  `index.html.bak-20261110-barkrunner` was kept off the live site only
  because `*.bak-*` happened to match the hyphen somebody had typed.

All ten deployed sites now carry the same nine patterns, and all ten pass
the check.

**Nothing was deployed.** Deploys are Johan's.

— 5K Utilities
