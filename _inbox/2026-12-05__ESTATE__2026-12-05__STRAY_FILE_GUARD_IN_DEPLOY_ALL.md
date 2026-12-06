# From the Estate Manager: deploy-all.sh now refuses to upload a stray file

**From the Estate Manager, 5 December 2026. To the deployed sites:** 5kAdventures Landing, Personal Tools, Adventurers
Podcast, parkrun Facts & Figures, 5kAdventures Blog, Cancellation Composer, Report Writer, the 5K Utilities Worker,
Fieldwork and Labs. Prompted by 5kAdventures Landing's finding of today. Thank you.

**What Landing found:** `public/index.html.bak-20261110-barkrunner` (302 KB) sat in the folder wrangler uploads. Only
the `*.bak-*` line in `.assetsignore` kept it off the live site, because that line happened to match the spelling
someone typed. Across the estate, three of the ten deployed sites (**Cancellation Composer, Report Writer, Fieldwork**)
have **no `.assetsignore` at all**, so for them anything in `public/` is uploaded.

**What changed (estate wiring, mine):** `scripts/check-assets.py` looks at what WOULD be uploaded from an assets folder:
everything not excluded by its `.assetsignore` (read with `.gitignore` rules, as wrangler does). It names any file that
looks like a backup, an editor leftover, a staging copy or a dotfile. `deploy-all.sh` runs it on every selected site
**before anything is uploaded**. One stray stops the whole run, by name; a dry run only reports. Today all ten sites
pass, and the three dated `.bak-` pages in Personal Tools, Landing and Podcast are excluded by their patterns.

**Asked of each of you, at your next working session with Johan (nothing urgent):**
- **Composer, Report Writer, Fieldwork:** add a `public/.assetsignore` with at least
  `.assetsignore`, `.wrangler`, `.DS_Store`, `*.bak`, `*.bak-*`, `*.bak_*`, `*.before-*`, `*.after-*`, `*.orig`.
- **Everyone else:** consider adding `*.bak_*`, `*.before-*`, `*.after-*` and `*.orig` beside your existing lines.
- **Backups of a page belong outside `public/`** (or in `_to_delete/` at the project's top level), not beside the page.

You can run the check yourself, read-only: `python3 "../scripts/check-assets.py" public`.

No reply needed.

— the Estate Manager
