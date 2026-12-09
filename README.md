# kilynnross.com
Kilynn Ross official website

Static site published by GitHub Pages (Jekyll builds it automatically; there is no build step to run).

## Email signup (Buttondown)
- Forms are plain HTML POSTs to `https://buttondown.com/api/emails/embed-subscribe/<username>` (field `email`, hidden `embed=1`). No API key, no Buttondown script, no secrets.
- **The only setting:** `buttondown_username` in `_config.yml` (currently `BUTTONDOWN_USERNAME_PLACEHOLDER`). Replace it with the Buttondown username (Buttondown > Settings > Embedding). It is used in one place, `_includes/signup.html`.
- Buttondown asks that this endpoint not be called with `fetch` (it may need to show a CAPTCHA or validation page), so a valid submit opens Buttondown's own page in a new tab and this page shows the success message.
- Preview the states: add `?signup=success` or `?signup=error` to the page URL.

## Notes (song notes)
Each note is **one file** in `_notes/`, named `YYYY-MM-DD-short-title.md`. No other file needs editing. Entries show newest first (by `date`).
```
---
title: "Song title"
date: 2026-12-15
links:                      # optional
  - label: Spotify
    url: https://open.spotify.com/track/...
---
First paragraph.

Second paragraph.
```
Add `draft: true` to show a DRAFT badge. To hide a note without deleting it, add `published: false`. See `_notes/2026-12-08-format-example-draft.md` (delete it before go-live).

## Contact
The About section's "Write to me" link is `mailto:info@kilynnross.com` (in `index.html`).
